---
id: 1-4
module: 1
title: Вказівники на функції і скінченні автомати
date: 2026-11-30
tags: вказівник на функцію, callback, typedef, таблиця обробників, state machine, FSM, switch, драйвер
summary: Як передати функцію як параметр, навіщо callback-и драйверам і як будувати скінченний автомат через switch і через таблицю.
---

## Функція теж має адресу

Код функції лежить у flash за певною адресою. Вказівник на функцію зберігає цю адресу, і через нього функцію можна викликати. Саме так влаштована таблиця векторів переривань Cortex-M: це масив адрес функцій-обробників.

```c
int add(int a, int b) { return a + b; }
int mul(int a, int b) { return a * b; }

int (*op)(int, int);     // op: вказівник на функцію (int, int) -> int
op = add;                // ім'я функції перетворюється на її адресу
int r1 = op(2, 3);       // 5
op = mul;
int r2 = op(2, 3);       // 6
```

Синтаксис незручний, тому завжди роблять `typedef`:

```c
typedef int (*binop_t)(int a, int b);

binop_t op = add;
```

Дужки в `(*op)` обов'язкові: `int *op(int, int)` оголосило б функцію, що повертає `int *`.

## Callback: драйвер кличе твій код

Драйвер UART не знає, що робити з прийнятим байтом: передати в парсер команд, у GPS-модуль чи в лог. Тому він приймає **callback**, функцію, яку викличе, коли прийде дані.

```c
// uart.h
typedef void (*uart_rx_cb_t)(uint8_t byte, void *ctx);

void uart_set_rx_callback(uart_rx_cb_t cb, void *ctx);
```

```c
// uart.c
static uart_rx_cb_t s_cb;
static void *s_ctx;

void uart_set_rx_callback(uart_rx_cb_t cb, void *ctx)
{
    s_cb = cb;
    s_ctx = ctx;
}

void USART2_IRQHandler(void)            // обробник переривання
{
    uint8_t b = (uint8_t)USART2->DR;
    if (s_cb) s_cb(b, s_ctx);           // кличемо код користувача
}
```

```c
// main.c
static void on_byte(uint8_t byte, void *ctx)
{
    ring_t *rx = ctx;                   // контекст повертаємо в потрібний тип
    ring_push(rx, byte);
}

static ring_t rx_ring;
uart_set_rx_callback(on_byte, &rx_ring);
```

Параметр `void *ctx` дозволяє одній функції-callback працювати з різними об'єктами, наприклад з двома UART. Цей патерн ти побачиш в ESP-IDF, FreeRTOS і HAL від ST (`HAL_UART_RxCpltCallback`).

Важливо: callback з переривання виконується в контексті ISR, тож він має бути коротким і без блокувань. Детально в модулі 3.

## Таблиця обробників

Масив вказівників на функції замінює довгий `switch`. Приклад: команди UART CLI.

```c
typedef void (*cmd_fn_t)(const char *args);

typedef struct {
    const char *name;
    cmd_fn_t    fn;
    const char *help;
} cmd_t;

static void cmd_led(const char *args)  { /* ... */ }
static void cmd_adc(const char *args)  { /* ... */ }
static void cmd_help(const char *args);

static const cmd_t commands[] = {
    { "led",  cmd_led,  "led on|off" },
    { "adc",  cmd_adc,  "adc read channel" },
    { "help", cmd_help, "list commands" },
};

void cli_execute(const char *name, const char *args)
{
    for (size_t i = 0; i < ARRAY_SIZE(commands); i++) {
        if (strcmp(commands[i].name, name) == 0) {
            commands[i].fn(args);
            return;
        }
    }
    printf("unknown command: %s\n", name);
}
```

Таблиця `const`, тому лежить у flash, а не в RAM. Нова команда це один рядок у таблиці, без змін у логіці пошуку.

## Скінченний автомат (FSM)

Майже кожен firmware це набір автоматів: протокол обміну, кнопка з антидребезгом, режими пристрою, процедура підключення до Wi-Fi. Автомат має:

- **стани** (у кожен момент рівно один активний);
- **події** (натиснута кнопка, минув час, прийшов байт);
- **переходи** (стан + подія → новий стан + дія).

Приклад: світлофор з кнопкою пішохода.

| Стан | Подія | Новий стан | Дія |
|---|---|---|---|
| GREEN | минуло 10 с або натиснута кнопка | YELLOW | вимкнути зелений, увімкнути жовтий |
| YELLOW | минуло 2 с | RED | жовтий off, червоний on |
| RED | минуло 8 с | GREEN | червоний off, зелений on |

### Варіант 1: `switch`

```c
typedef enum { ST_GREEN, ST_YELLOW, ST_RED } state_t;
typedef enum { EV_NONE, EV_TIMEOUT, EV_BUTTON } event_t;

static state_t state = ST_GREEN;

void fsm_step(event_t ev)
{
    switch (state) {
    case ST_GREEN:
        if (ev == EV_TIMEOUT || ev == EV_BUTTON) {
            lights(0, 1, 0);  timer_start(2000);
            state = ST_YELLOW;
        }
        break;
    case ST_YELLOW:
        if (ev == EV_TIMEOUT) {
            lights(1, 0, 0);  timer_start(8000);
            state = ST_RED;
        }
        break;
    case ST_RED:
        if (ev == EV_TIMEOUT) {
            lights(0, 0, 1);  timer_start(10000);
            state = ST_GREEN;
        }
        break;
    }
}
```

Просто і читабельно для 3–6 станів. Більшість реальних автоматів пишуть саме так.

### Варіант 2: таблиця функцій станів

Кожен стан це функція, яка обробляє подію і повертає наступний стан.

```c
typedef state_t (*state_fn_t)(event_t ev);

static state_t on_green(event_t ev)
{
    if (ev == EV_TIMEOUT || ev == EV_BUTTON) {
        lights(0, 1, 0); timer_start(2000);
        return ST_YELLOW;
    }
    return ST_GREEN;
}
static state_t on_yellow(event_t ev) { /* ... */ }
static state_t on_red(event_t ev)    { /* ... */ }

static const state_fn_t handlers[] = {
    [ST_GREEN]  = on_green,
    [ST_YELLOW] = on_yellow,
    [ST_RED]    = on_red,
};

void fsm_step(event_t ev)
{
    state = handlers[state](ev);
}
```

`[ST_GREEN] = on_green` це designated initializer з C99: індекси явно прив'язані до enum, і порядок не зламається, якщо хтось переставить стани.

### Що обрати

| | `switch` | таблиця |
|---|---|---|
| Читабельність для малого автомата | краще | гірше |
| Додати стан | правити великий switch | нова функція + рядок |
| Тестування окремого стану | важко | кожна функція тестується окремо |
| Типове місце | протоколи, кнопки | меню, складні режими пристрою |

На співбесіді часто просять написати антидребезг кнопки або парсер протоколу саме як автомат. Головне: явно назвати стани через `enum` і не ховати переходи в купі `if`.

## Коротко

- Вказівник на функцію зберігає адресу коду; `typedef` робить його читабельним.
- Callback дозволяє драйверу кликати код програми; `void *ctx` передає контекст.
- Таблиця `const` структур з вказівниками на функції замінює довгі `if/switch` і лежить у flash.
- FSM: стани в `enum`, переходи через `switch` або таблицю функцій станів.

## Вправи уроку 4

**1.** Оголоси через `typedef` тип вказівника на функцію, яка приймає `const uint8_t *data, size_t len` і повертає `uint8_t`. Напиши дві такі функції: `checksum_sum` (сума байтів за модулем 256) і `checksum_xor` (XOR усіх байтів), і функцію `uint8_t calc(checksum_fn_t f, const uint8_t *d, size_t n)`.

<details><summary>Відповідь</summary>

```c
typedef uint8_t (*checksum_fn_t)(const uint8_t *data, size_t len);

uint8_t checksum_sum(const uint8_t *d, size_t n)
{
    uint8_t s = 0;
    while (n--) s += *d++;
    return s;
}

uint8_t checksum_xor(const uint8_t *d, size_t n)
{
    uint8_t x = 0;
    while (n--) x ^= *d++;
    return x;
}

uint8_t calc(checksum_fn_t f, const uint8_t *d, size_t n)
{
    return f(d, n);
}
```

</details>

**2.** Напиши автомат антидребезгу кнопки. Функція `bool debounce_step(bool raw)` викликається кожні 5 мс з сирим станом піну і повертає `true` рівно один раз, коли кнопка стабільно натиснута 20 мс. Стани: `IDLE`, `MAYBE_PRESSED`, `PRESSED`, `MAYBE_RELEASED`.

<details><summary>Відповідь</summary>

```c
typedef enum { IDLE, MAYBE_PRESSED, PRESSED, MAYBE_RELEASED } btn_state_t;

#define STABLE_TICKS 4   // 4 × 5 мс = 20 мс

bool debounce_step(bool raw)
{
    static btn_state_t st = IDLE;
    static uint8_t cnt = 0;
    bool event = false;

    switch (st) {
    case IDLE:
        if (raw) { st = MAYBE_PRESSED; cnt = 1; }
        break;
    case MAYBE_PRESSED:
        if (!raw) st = IDLE;
        else if (++cnt >= STABLE_TICKS) { st = PRESSED; event = true; }
        break;
    case PRESSED:
        if (!raw) { st = MAYBE_RELEASED; cnt = 1; }
        break;
    case MAYBE_RELEASED:
        if (raw) st = PRESSED;
        else if (++cnt >= STABLE_TICKS) st = IDLE;
        break;
    }
    return event;
}
```

`static` локальні змінні зберігають стан між викликами (про це урок 1-5). Для кількох кнопок стан виносять у структуру і передають вказівником.

</details>

**3.** Перепиши світлофор з варіанта 2 так, щоб кожен стан мав ще функцію входу `on_enter`, яка вмикає світло і запускає таймер, а функція обробки тільки вирішує, куди переходити. Опиши структуру `state_desc_t` для таблиці.

<details><summary>Відповідь</summary>

```c
typedef struct {
    void    (*on_enter)(void);
    state_t (*on_event)(event_t ev);
} state_desc_t;

static void enter_green(void)  { lights(0, 0, 1); timer_start(10000); }
static void enter_yellow(void) { lights(0, 1, 0); timer_start(2000); }
static void enter_red(void)    { lights(1, 0, 0); timer_start(8000); }

static state_t ev_green(event_t e)  { return (e == EV_TIMEOUT || e == EV_BUTTON) ? ST_YELLOW : ST_GREEN; }
static state_t ev_yellow(event_t e) { return (e == EV_TIMEOUT) ? ST_RED : ST_YELLOW; }
static state_t ev_red(event_t e)    { return (e == EV_TIMEOUT) ? ST_GREEN : ST_RED; }

static const state_desc_t fsm[] = {
    [ST_GREEN]  = { enter_green,  ev_green  },
    [ST_YELLOW] = { enter_yellow, ev_yellow },
    [ST_RED]    = { enter_red,    ev_red    },
};

void fsm_step(event_t ev)
{
    state_t next = fsm[state].on_event(ev);
    if (next != state) {
        state = next;
        fsm[state].on_enter();
    }
}
```

Розділення «куди йти» і «що робити при вході» прибирає дублювання дій і спрощує тести.

</details>

**4.** Чим небезпечний такий код, і як захиститися?

```c
void fsm_step(event_t ev) { state = handlers[state](ev); }
```

<details><summary>Відповідь</summary>

Якщо `state` через баг або збій пам'яті отримає значення поза таблицею, програма стрибне на випадкову адресу. Захист: перевірка `if (state >= ARRAY_SIZE(handlers)) { state = ST_SAFE; return; }` і перевірка, що вказівник не `NULL`. У DefTech-проєктах такий «безпечний стан» вимагається стандартами.

</details>

## Питання для самоперевірки

<details><summary>Що таке callback і де він використовується у firmware?</summary>

Функція, адресу якої передають іншому модулю, щоб той викликав її при події. Приклади: обробка прийнятих даних UART, завершення DMA, події Wi-Fi в ESP-IDF, програмні таймери FreeRTOS.

</details>

<details><summary>Як влаштована таблиця векторів переривань Cortex-M з точки зору C?</summary>

Це константний масив вказівників на функції `void (*)(void)`, розміщений лінкером на початку flash. Перший елемент це початкове значення стека, другий адреса `Reset_Handler`, далі обробники винятків і переривань.

</details>

<details><summary>Як реалізувати скінченний автомат у C?</summary>

Стани в `enum`, поточний стан у змінній, функція кроку, що приймає подію. Переходи або через `switch (state)`, або через таблицю функцій станів. Для складних автоматів додають функції входу і виходу зі стану.

</details>
