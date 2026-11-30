---
id: 1-8
module: 1
title: Проєкт модуля: бібліотека ring buffer з тестами
date: 2026-11-30
tags: ring buffer, кільцевий буфер, FIFO, unit-тести, Unity, API, README, проєкт, ISR
summary: Пишемо першу деталь портфоліо: модуль кільцевого буфера з чистим API, unit-тестами і README англійською. Цей самий код потім працюватиме з UART на STM32.
---

## Що будуємо і навіщо

**Кільцевий буфер** (ring buffer, circular buffer) це FIFO-черга на масиві фіксованого розміру. Він є майже в кожному firmware:

- ISR приймає байти з UART і кладе в буфер, основний цикл їх забирає;
- черга подій від кнопок, логів, пакетів;
- DMA пише семпли ADC по колу.

На співбесіді його дуже часто просять написати з нуля. А в портфоліо модуль з тестами і нормальним README показує, що ти пишеш код як інженер, а не як студент.

Результат проєкту: репозиторій (або папка `m1/ring/` в `embedded-practice`), у якому `make test` збирає і проганяє тести.

## Вимоги

1. Буфер не виділяє пам'ять сам: сховище передає користувач (статичний масив).
2. `push` у повний буфер повертає `false` і нічого не перезаписує. (Варіант з перезаписом найстаріших даних зробиш як додаткове завдання.)
3. `pop` з порожнього повертає `false`.
4. Безпечний для схеми «один писач в ISR, один читач у main» без вимкнення переривань (single producer, single consumer).
5. Усі функції перевіряють `NULL`.
6. Покриття тестами: порожній, повний, переповнення, обгортання індексів через кінець масиву.

## Як працює

```text
size = 8, вміщує 7 байт

індекс:   0   1   2   3   4   5   6   7
        [   |   | A | B | C |   |   |   ]
                  ↑           ↑
                 tail        head
           (звідси читаємо) (сюди пишемо)
```

- `head` вказує, куди писати наступний байт; `tail`, звідки читати.
- Порожній: `head == tail`.
- Повний: `next(head) == tail`. Одна комірка завжди порожня, щоб відрізнити «повний» від «порожнього» без окремого лічильника.
- Індекси рухаються по колу: після останнього йде 0.

Чому без лічильника `count`: його змінювали б і писач (ISR), і читач (main), а це race condition. Коли `head` змінює тільки писач, а `tail` тільки читач, кожна змінна має одного власника, і для одного ядра достатньо `volatile`.

## API

```c
// ring.h
#ifndef RING_H
#define RING_H

#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

typedef struct {
    uint8_t         *buf;
    size_t           size;   /* розмір сховища; вміщує size - 1 байт */
    volatile size_t  head;   /* пише тільки producer */
    volatile size_t  tail;   /* пише тільки consumer */
} ring_t;

/* storage має жити весь час роботи буфера; size >= 2 */
bool   ring_init(ring_t *r, uint8_t *storage, size_t size);
bool   ring_push(ring_t *r, uint8_t byte);
bool   ring_pop(ring_t *r, uint8_t *out);
bool   ring_peek(const ring_t *r, uint8_t *out);
size_t ring_count(const ring_t *r);
size_t ring_free(const ring_t *r);
bool   ring_is_empty(const ring_t *r);
bool   ring_is_full(const ring_t *r);
void   ring_clear(ring_t *r);

#endif /* RING_H */
```

## Реалізація (основні функції)

Спробуй спершу написати сам за описом вище. Потім звір з еталоном.

<details><summary>Еталонна реалізація ring.c</summary>

```c
#include "ring.h"

static inline size_t ring_next(const ring_t *r, size_t i)
{
    return (i + 1U == r->size) ? 0U : i + 1U;
}

bool ring_init(ring_t *r, uint8_t *storage, size_t size)
{
    if (r == NULL || storage == NULL || size < 2U) return false;
    r->buf  = storage;
    r->size = size;
    r->head = 0U;
    r->tail = 0U;
    return true;
}

bool ring_push(ring_t *r, uint8_t byte)
{
    if (r == NULL) return false;
    size_t head = r->head;
    size_t next = ring_next(r, head);
    if (next == r->tail) return false;        /* повний */
    r->buf[head] = byte;                      /* спершу дані... */
    r->head = next;                           /* ...потім публікуємо індекс */
    return true;
}

bool ring_pop(ring_t *r, uint8_t *out)
{
    if (r == NULL || out == NULL) return false;
    size_t tail = r->tail;
    if (tail == r->head) return false;        /* порожній */
    *out = r->buf[tail];                      /* спершу читаємо... */
    r->tail = ring_next(r, tail);             /* ...потім звільняємо комірку */
    return true;
}

bool ring_peek(const ring_t *r, uint8_t *out)
{
    if (r == NULL || out == NULL || r->tail == r->head) return false;
    *out = r->buf[r->tail];
    return true;
}

size_t ring_count(const ring_t *r)
{
    if (r == NULL) return 0U;
    size_t head = r->head, tail = r->tail;
    return (head >= tail) ? head - tail : r->size - tail + head;
}

size_t ring_free(const ring_t *r)
{
    return (r == NULL) ? 0U : r->size - 1U - ring_count(r);
}

bool ring_is_empty(const ring_t *r) { return ring_count(r) == 0U; }
bool ring_is_full(const ring_t *r)  { return r != NULL && ring_free(r) == 0U; }

void ring_clear(ring_t *r)
{
    if (r != NULL) r->tail = r->head;   /* викликає consumer */
}
```

Порядок «спершу дані, потім індекс» критичний: якщо ISR перерве `main` між цими рядками, читач не побачить байт, який ще не записаний. На багатоядерних системах і з агресивним компілятором між ними ще потрібен бар'єр пам'яті (`__DMB()` на ARM або атомарні операції C11), це розберемо в модулі 5.

</details>

## Тести

Unit-тест перевіряє одну поведінку і дає однозначну відповідь. Почнемо з мінімального фреймворку на `assert`, а потім перейдемо на Unity, який використовують у реальних embedded-проєктах.

```c
// test_ring.c
#include <assert.h>
#include <stdio.h>
#include "ring.h"

static uint8_t storage[4];   /* вміщує 3 байти */
static ring_t r;

static void setup(void) { assert(ring_init(&r, storage, sizeof storage)); }

static void test_new_buffer_is_empty(void)
{
    setup();
    uint8_t b;
    assert(ring_is_empty(&r));
    assert(ring_count(&r) == 0);
    assert(!ring_pop(&r, &b));
}

static void test_fifo_order(void)
{
    setup();
    uint8_t b;
    assert(ring_push(&r, 1) && ring_push(&r, 2) && ring_push(&r, 3));
    assert(ring_pop(&r, &b) && b == 1);
    assert(ring_pop(&r, &b) && b == 2);
    assert(ring_pop(&r, &b) && b == 3);
    assert(ring_is_empty(&r));
}

static void test_push_to_full_fails(void)
{
    setup();
    for (int i = 0; i < 3; i++) assert(ring_push(&r, (uint8_t)i));
    assert(ring_is_full(&r));
    assert(!ring_push(&r, 99));
    uint8_t b;
    assert(ring_pop(&r, &b) && b == 0);   /* старі дані не зіпсовані */
}

static void test_wraps_around(void)
{
    setup();
    uint8_t b;
    for (int round = 0; round < 10; round++) {   /* індекси проходять межу масиву багато разів */
        assert(ring_push(&r, (uint8_t)round));
        assert(ring_push(&r, (uint8_t)(round + 100)));
        assert(ring_count(&r) == 2);
        assert(ring_pop(&r, &b) && b == (uint8_t)round);
        assert(ring_pop(&r, &b) && b == (uint8_t)(round + 100));
    }
}

static void test_null_is_rejected(void)
{
    uint8_t b;
    assert(!ring_init(NULL, storage, 4));
    assert(!ring_init(&r, NULL, 4));
    assert(!ring_init(&r, storage, 1));
    assert(!ring_push(NULL, 1));
    assert(!ring_pop(NULL, &b));
    assert(ring_count(NULL) == 0);
}

int main(void)
{
    test_new_buffer_is_empty();
    test_fifo_order();
    test_push_to_full_fails();
    test_wraps_around();
    test_null_is_rejected();
    puts("All ring tests passed");
    return 0;
}
```

Назви тестів описують поведінку: «новий буфер порожній», «push у повний не вдається». Коли тест падає, з назви одразу зрозуміло, що зламалось.

### Перехід на Unity

[Unity](https://github.com/ThrowTheSwitch/Unity) це три файли (`unity.c`, `unity.h`, `unity_internals.h`), які кладуть у `test/vendor/unity/`. Тести виглядають так:

```c
#include "unity.h"
#include "ring.h"

static uint8_t storage[4];
static ring_t r;

void setUp(void)    { ring_init(&r, storage, sizeof storage); }
void tearDown(void) { }

void test_fifo_order(void)
{
    uint8_t b;
    TEST_ASSERT_TRUE(ring_push(&r, 1));
    TEST_ASSERT_TRUE(ring_push(&r, 2));
    TEST_ASSERT_TRUE(ring_pop(&r, &b));
    TEST_ASSERT_EQUAL_UINT8(1, b);
}

int main(void)
{
    UNITY_BEGIN();
    RUN_TEST(test_fifo_order);
    return UNITY_END();
}
```

На відміну від `assert`, Unity не зупиняється на першому падінні, показує очікуване і фактичне значення, рахує пройдені й упалі тести. Той самий Unity працює і на STM32, і в ESP-IDF.

## Структура репозиторію

```text
ring-buffer/
├── include/ring.h
├── src/ring.c
├── test/
│   ├── test_ring.c
│   └── vendor/unity/        # unity.c, unity.h, unity_internals.h
├── Makefile                 # make test, make clean
├── .gitignore               # build/
└── README.md
```

Makefile з цілями `test` і `clean`, з `-Iinclude`, усе зібране в `build/`. Візьми за основу Makefile з уроку 1-7.

## README англійською

Ось шаблон, який варто заповнити своїми словами (не копіюй дослівно):

```markdown
# ring-buffer

Lock-free single-producer/single-consumer byte ring buffer in C99 for
microcontrollers. No dynamic allocation; the caller provides the storage.

## Features
- O(1) push/pop, no malloc
- Safe for one ISR producer + one main-loop consumer on a single core
- Unit tested with Unity (N tests)

## Usage
(короткий приклад коду з UART ISR)

## Build and test
    make test

## Design notes
- One slot is kept empty to distinguish full from empty without a shared counter.
- head is written only by the producer, tail only by the consumer.
```

## Здача проєкту

Проєкт зараховується, коли:

- [ ] `make test` з чистого клону збирає і проходить усі тести без попереджень (`-Wall -Wextra -Werror`);
- [ ] є щонайменше 8 тестів, включно з обгортанням індексів і `NULL`;
- [ ] README англійською з прикладом використання;
- [ ] історія комітів змістовна (не один коміт «done»);
- [ ] ти можеш пояснити вголос, чому одна комірка порожня і чому без спільного лічильника.

Надішли мені посилання на репозиторій у проєкті. Я зроблю code review як у реальній команді: коментарі до конкретних рядків і що виправити.

## Додаткові завдання (за бажанням)

1. **Розмір — степінь двійки.** Якщо `size` дорівнює 2ᴺ, `next = (i + 1) & (size - 1)` замість порівняння. Додай перевірку в `ring_init` і порівняй швидкість.
2. **Режим перезапису.** `ring_push_overwrite`, яка при повному буфері відкидає найстаріший байт (корисно для логів). Чому це вже не безпечно для схеми ISR/main без критичної секції?
3. **Пакетні операції.** `size_t ring_write(ring_t *r, const uint8_t *data, size_t len)` і `ring_read`, які копіюють блоками (два `memcpy` з урахуванням межі масиву).
4. **Generic-версія** для елементів будь-якого розміру (`elem_size` у структурі).

## Питання, які поставлять про цей проєкт

<details><summary>Як відрізнити повний буфер від порожнього?</summary>

Три способи: залишати одну комірку порожньою (повний, коли `next(head) == tail`); тримати окремий лічильник елементів; використовувати індекси, що ростуть без обмеження, і брати їх за модулем розміру (`head - tail` дає кількість, працює при розмірі 2ᴺ). Перший і третій не потребують спільної змінної між писачем і читачем.

</details>

<details><summary>Чи потоко-безпечний твій буфер?</summary>

Для одного писача й одного читача на одному ядрі так, бо кожен індекс змінює тільки його власник, а дані записуються до публікації індексу. Для кількох писачів або кількох ядер ні: потрібні м'ютекс, критична секція або атомарні операції з бар'єрами пам'яті.

</details>

<details><summary>Чому розмір буфера часто роблять степенем двійки?</summary>

Тоді обгортання індексу це одна операція `& (size - 1)` замість порівняння або ділення за модулем, а беззнакові індекси можна не обгортати зовсім і брати маску тільки при доступі до масиву.

</details>
