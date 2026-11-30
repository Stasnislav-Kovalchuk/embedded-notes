---
id: 1-7
module: 1
title: Препроцесор, модулі і збірка
date: 2026-11-30
tags: препроцесор, макроси, include guards, header, модуль, компіляція, лінкер, об'єктний файл, .map, Makefile, static inline
summary: Пастки макросів, як правильно розбити програму на модулі з header-файлами, що робить кожен етап збірки, як читати .map і як написати Makefile для багатофайлового проєкту.
---

## Чотири етапи збірки

```text
main.c ──препроцесор──> main.i ──компілятор──> main.s ──асемблер──> main.o ┐
uart.c ──────────────────────────────────────────────────────────> uart.o ┼─лінкер─> firmware.elf ─objcopy─> firmware.bin
ring.c ──────────────────────────────────────────────────────────> ring.o ┘
```

| Етап | Що робить | Як подивитися |
|---|---|---|
| Препроцесор | вставляє `#include`, розкриває макроси, виконує `#if` | `gcc -E main.c` |
| Компілятор | C → асемблер для цільового процесора | `gcc -S main.c` |
| Асемблер | асемблер → машинний код в об'єктному файлі | `gcc -c main.c` → `main.o` |
| Лінкер | збирає `.o` в один образ, розставляє адреси за linker script | `gcc *.o -o app -Wl,-Map=app.map` |

Кожен `.c` компілюється **окремо** і нічого не знає про інші файли. Тому потрібні header-файли з оголошеннями, а лінкер потім з'єднує виклики з реальними функціями. Помилки `undefined reference` і `multiple definition` це помилки лінкера, а не компілятора.

## Макроси та їх пастки

Препроцесор робить **текстову** заміну, не розуміючи C.

### Пастка 1: дужки

```c
#define SQ(x) x * x
SQ(a + 1)      // розкриється в a + 1 * a + 1, а не (a+1)²

#define SQ(x) ((x) * (x))   // правильно: дужки навколо кожного аргументу і всього виразу
```

### Пастка 2: подвійне обчислення

```c
#define MAX(a, b) ((a) > (b) ? (a) : (b))
MAX(i++, j)    // i може збільшитися двічі
MAX(read_adc(), limit)  // АЦП читається двічі
```

Рішення: `static inline` функція замість макроса.

```c
static inline uint32_t max_u32(uint32_t a, uint32_t b) { return a > b ? a : b; }
```

Вона така ж швидка (компілятор вбудує код), але має перевірку типів і обчислює аргументи рівно один раз.

### Пастка 3: макрос з кількох операторів

```c
#define LED_TOGGLE() GPIOA->ODR ^= LED; delay(100)

if (x) LED_TOGGLE();   // delay виконується завжди!

#define LED_TOGGLE() do { GPIOA->ODR ^= LED; delay(100); } while (0)   // правильно
```

`do { ... } while (0)` робить з кількох операторів один, і крапка з комою після виклику коректна.

### Коли макроси доречні

- константи, які потрібні препроцесору або в `#if`: `#define UART_BAUD 115200U`;
- адреси регістрів і бітові маски;
- умовна компіляція і конфігурація збірки;
- `ARRAY_SIZE`, `BIT(n)`, обгортки з `__FILE__`/`__LINE__` для логів і `assert`.

Для типізованих констант часто кращі `enum` або `static const`.

## Умовна компіляція

```c
#define DEBUG 1

#if DEBUG
  #define LOG(...) printf(__VA_ARGS__)
#else
  #define LOG(...) ((void)0)
#endif

#if defined(STM32F411xE)
  #include "stm32f4xx.h"
#elif defined(ESP_PLATFORM)
  #include "esp_system.h"
#else
  #error "Unsupported platform"
#endif
```

Значення можна передати з командного рядка: `gcc -DDEBUG=0 ...`. Так одна кодова база збирається для різних плат і для тестів на ПК.

## Модуль = `.h` + `.c`

Професійний firmware складається з модулів з чітким інтерфейсом.

```c
// ring.h — публічний інтерфейс: ЩО вміє модуль
#ifndef RING_H
#define RING_H

#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

typedef struct {
    uint8_t *buf;
    size_t   size;
    size_t   head;
    size_t   tail;
} ring_t;

void   ring_init(ring_t *r, uint8_t *storage, size_t size);
bool   ring_push(ring_t *r, uint8_t byte);
bool   ring_pop(ring_t *r, uint8_t *out);
size_t ring_count(const ring_t *r);

#endif /* RING_H */
```

```c
// ring.c — реалізація: ЯК модуль це робить
#include "ring.h"

static size_t next(const ring_t *r, size_t i)   // внутрішня, не в header
{
    return (i + 1U == r->size) ? 0U : i + 1U;
}

void ring_init(ring_t *r, uint8_t *storage, size_t size) { /* ... */ }
```

Правила хорошого модуля:

1. **Include guard** (`#ifndef RING_H ... #endif`) у кожному header, щоб подвійне підключення не ламало збірку. Альтернатива `#pragma once`, яку підтримують усі сучасні компілятори.
2. **Header самодостатній**: підключає все, що йому потрібно (`stdint.h`, `stddef.h`), і компілюється сам по собі.
3. **У header тільки оголошення**: типи, прототипи, `extern`. Жодних визначень змінних.
4. **Усе внутрішнє `static`** у `.c`.
5. **Перший include у `ring.c` це `ring.h`**: так перевіряється, що header самодостатній.
6. **Префікс імен** модуля (`ring_`), бо в C немає namespace.

## Що робить лінкер і що таке `.map`

Лінкер:

1. збирає секції `.text`, `.data`, `.bss` з усіх `.o`;
2. розміщує їх за адресами з linker script (на МК: flash з `0x08000000`, RAM з `0x20000000`);
3. підставляє реальні адреси у виклики функцій між файлами;
4. викидає невикористані функції, якщо зібрано з `-ffunction-sections -fdata-sections` і злінковано з `-Wl,--gc-sections`.

Файл `.map` це звіт лінкера: де лежить кожна функція і змінна і скільки вона займає.

```bash
gcc -O2 main.c ring.c -o app -Wl,-Map=app.map
grep -A2 "ring_push" app.map
```

Коли прошивка не влазить у flash або RAM, ти відкриваєш `.map` і шукаєш, хто з'їв місце. Типова знахідка: `printf` з підтримкою `float` тягне 20+ КБ.

## Makefile для багатофайлового проєкту

```makefile
CC      := gcc
CFLAGS  := -std=c11 -Wall -Wextra -Werror -O2 -g -MMD -MP
LDFLAGS := -Wl,-Map=$(BUILD)/app.map

BUILD   := build
SRCS    := main.c ring.c crc8.c
OBJS    := $(SRCS:%.c=$(BUILD)/%.o)
DEPS    := $(OBJS:.o=.d)
TARGET  := $(BUILD)/app

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CC) $(OBJS) $(LDFLAGS) -o $@

$(BUILD)/%.o: %.c | $(BUILD)
	$(CC) $(CFLAGS) -c $< -o $@

$(BUILD):
	mkdir -p $@

run: $(TARGET)
	./$(TARGET)

clean:
	rm -rf $(BUILD)

-include $(DEPS)

.PHONY: all run clean
```

Що тут важливо:

- кожен `.c` компілюється в свій `.o`; при зміні одного файлу перезбирається тільки він;
- `-MMD -MP` генерують `.d` файли з залежностями від header-ів, тож зміна `ring.h` перезбере всі файли, що його підключають;
- `$@` це ціль, `$<` перша залежність;
- усе зібране лягає в `build/`, яку ти додаєш у `.gitignore`.

Для STM32 зміниться тільки `CC := arm-none-eabi-gcc`, прапорці процесора (`-mcpu=cortex-m4 -mthumb`) і linker script. ESP-IDF і більшість сучасних проєктів використовують CMake, його розберемо в модулі 7.

## Коротко

- Збірка: препроцесор → компілятор → асемблер → лінкер. Кожен `.c` компілюється окремо.
- Макроси: дужки навколо аргументів і виразу, `do { } while (0)`, не передавати вирази з побічними ефектами. Часто краще `static inline`.
- Модуль: самодостатній header з guard і тільки оголошеннями, реалізація в `.c`, внутрішнє `static`.
- `.map` показує, хто скільки займає у flash і RAM.
- Makefile з окремими `.o` і автоматичними залежностями.

## Вправи уроку 7

**1.** У що розкриються вирази і які значення вийдуть при `a = 3`?

```c
#define DOUBLE(x) x + x
#define SQR(x) ((x) * (x))
int r1 = 10 * DOUBLE(a);
int r2 = SQR(a++);
```

<details><summary>Відповідь</summary>

`r1`: `10 * a + a` = 33, а не 60. Виправлення: `#define DOUBLE(x) ((x) + (x))`.
`r2`: `((a++) * (a++))`: дві модифікації `a` без точки послідовності, це **UB**. Значення може бути будь-яким. Рішення: `static inline` функція.

</details>

**2.** Чому падає збірка і як виправити?

```c
// util.h
int counter = 0;
int add(int a, int b) { return a + b; }
```

`util.h` підключають `main.c` і `uart.c`.

<details><summary>Відповідь</summary>

Обидва `.c` отримують власне визначення `counter` і `add`, лінкер видає `multiple definition`. Виправлення: у header `extern int counter;` і прототип `int add(int a, int b);`, а визначення в `util.c`. Якщо функція маленька і має бути в header, її роблять `static inline`.

</details>

**3.** Розбий програму з уроку 1-6 (CRC8, `get_be*`, `parse_packet`, `build_packet`) на модулі `crc8.h/.c`, `bytes.h` (inline-функції `get_be16` тощо) і `packet.h/.c`, плюс `main.c` з тестами. Напиши Makefile з прикладу і переконайся, що зміна `crc8.h` перезбирає `crc8.c` і `packet.c`, а зміна `main.c` тільки `main.c`.

<details><summary>Підказка</summary>

`bytes.h` містить тільки `static inline` функції, тому `.c` для нього не потрібен. `packet.h` підключає `stdint.h`, `stddef.h` і оголошує `reading_t`, `pkt_err_t`, `parse_packet`, `build_packet`. `packet.c` підключає `packet.h`, `crc8.h`, `bytes.h`. Запусти `make`, потім `touch crc8.h && make` і подивись, які файли компілюються.

</details>

**4.** Збери проєкт з вправи 3 з `-Wl,-Map=build/app.map` і знайди у `.map` адресу і розмір функції `crc8`. Потім додай у `main.c` один `printf("%f", 1.5)`. Як змінився розмір `text` за `size`?

<details><summary>Відповідь</summary>

На ПК розмір майже не зміниться, бо `printf` береться з динамічної бібліотеки. На МК (newlib-nano) підтримка `float` у `printf` вмикається прапорцем `-u _printf_float` і додає порядку 10–20 КБ flash. Тому у firmware часто виводять ціле в десятих (`235` → `23.5` вручну) замість `%f`. Ти побачиш це сам у модулі 2.

</details>

## Питання для самоперевірки

<details><summary>Що таке include guard і навіщо?</summary>

Конструкція `#ifndef X_H / #define X_H / ... / #endif`, яка не дає вставити вміст header-а двічі в одну одиницю компіляції. Без неї повторне визначення типів дасть помилку компіляції.

</details>

<details><summary>Чим макрос відрізняється від inline-функції?</summary>

Макрос це текстова заміна препроцесором: без перевірки типів, аргументи можуть обчислюватися кілька разів, проблеми з пріоритетом операцій. Inline-функція це справжня функція з типами й одним обчисленням аргументів, яку компілятор може вбудувати в місце виклику.

</details>

<details><summary>Що відбувається на етапі лінкування?</summary>

Лінкер збирає об'єктні файли, об'єднує однакові секції, розміщує їх за адресами з linker script і підставляє адреси символів у місця виклику. Тут виникають помилки `undefined reference` (символ не знайдено) і `multiple definition` (символ визначено двічі).

</details>

<details><summary>Як зменшити розмір прошивки?</summary>

`-Os`, `-ffunction-sections -fdata-sections` + `-Wl,--gc-sections`, newlib-nano, відмова від `printf` з `float`, `const` для таблиць (у flash), аналіз `.map`, LTO (`-flto`).

</details>
