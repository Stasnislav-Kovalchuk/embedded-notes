---
id: 1-6
module: 1
title: struct, union, bit-fields, padding, endianness
date: 2026-11-30
tags: struct, union, bit-fields, padding, вирівнювання, packed, endianness, little-endian, big-endian, серіалізація, CRC8, пакет
summary: Як структури розкладаються в пам'яті, звідки береться padding, чому порядок байтів важливий для протоколів і як безпечно перетворити байти з UART на структуру з CRC.
---

## Структура: кілька полів під одним ім'ям

```c
typedef struct {
    uint8_t  id;
    uint16_t temperature;   // десяті градуса
    uint32_t timestamp;     // мс
} sample_t;

sample_t s = { .id = 1, .temperature = 235, .timestamp = 1000 };
s.temperature += 5;

sample_t *ps = &s;
ps->timestamp = 2000;       // те саме, що (*ps).timestamp
```

Designated initializer (`.id = 1`) робить код стійким до зміни порядку полів. Використовуй його завжди.

## Вирівнювання і padding

Скільки займає `sample_t`? Здається 1 + 2 + 4 = 7. Насправді на ARM і x86 `sizeof(sample_t) == 8`.

Процесору зручно (а Cortex-M0 взагалі обов'язково) читати `uint16_t` з парної адреси, а `uint32_t` з адреси, кратної 4. Тому компілятор вставляє порожні байти, **padding**:

```text
зсув: 0    1    2    3    4    5    6    7
     [id][pad][temperature][  timestamp       ]
```

Порядок полів впливає на розмір:

```c
typedef struct {
    uint8_t  a;     // 0
                    // 1..3 padding
    uint32_t b;     // 4..7
    uint8_t  c;     // 8
                    // 9..11 padding (щоб масив таких структур був вирівняний)
} bad_t;            // sizeof == 12

typedef struct {
    uint32_t b;     // 0..3
    uint8_t  a;     // 4
    uint8_t  c;     // 5
                    // 6..7 padding
} good_t;           // sizeof == 8
```

Правило: впорядковуй поля від більших до менших. На 1000 записах у RAM це 4 КБ різниці.

Подивитися зсуви можна макросом `offsetof(type, field)` з `<stddef.h>`.

## `packed`: прибрати padding

```c
typedef struct __attribute__((packed)) {
    uint8_t  id;
    uint16_t temperature;
    uint32_t timestamp;
} sample_packed_t;          // sizeof == 7
```

Здається, ідеально для протоколу: структура байт-у-байт як пакет. Але є ціна:

- доступ до невирівняних полів повільніший, а на Cortex-M0 і деяких інших ядрах дає **HardFault**;
- вказівник на поле packed-структури (`&p.timestamp`) може бути невирівняним, і передати його у функцію небезпечно (gcc попереджає `-Waddress-of-packed-member`);
- розкладка все одно залежить від порядку байтів платформи (див. нижче).

Тому в серйозному коді packed-структури для протоколів використовують обережно, а надійніше серіалізувати поля вручну.

## Endianness: порядок байтів

Число `0x12345678` займає 4 байти. У якому порядку вони лежать у пам'яті?

| Адреса | +0 | +1 | +2 | +3 |
|---|---|---|---|---|
| **Little-endian** (ARM Cortex-M, ESP32, x86) | `78` | `56` | `34` | `12` |
| **Big-endian** (мережеві протоколи, багато датчиків, CAN-сигнали Motorola) | `12` | `34` | `56` | `78` |

Твій STM32 і ESP32 little-endian, а мережевий порядок (TCP/IP) і більшість регістрів I2C-датчиків big-endian: спершу старший байт. Якщо просто скопіювати байти пакета в `uint16_t`, отримаєш переставлені байти.

Як перевірити порядок у рантаймі:

```c
bool is_little_endian(void)
{
    uint16_t x = 1;
    return *(uint8_t *)&x == 1;   // молодший байт за меншою адресою?
}
```

## Правильна серіалізація: зсувами, а не `memcpy`

Зсуви працюють однаково на будь-якій платформі, бо оперують значенням, а не пам'яттю:

```c
// big-endian (старший байт першим)
static inline uint16_t get_be16(const uint8_t *p)
{
    return (uint16_t)(((uint16_t)p[0] << 8) | p[1]);
}

static inline uint32_t get_be32(const uint8_t *p)
{
    return ((uint32_t)p[0] << 24) | ((uint32_t)p[1] << 16) |
           ((uint32_t)p[2] << 8)  |  (uint32_t)p[3];
}

static inline void put_be16(uint8_t *p, uint16_t v)
{
    p[0] = (uint8_t)(v >> 8);
    p[1] = (uint8_t)v;
}

// little-endian
static inline uint16_t get_le16(const uint8_t *p)
{
    return (uint16_t)(p[0] | ((uint16_t)p[1] << 8));
}
```

Зверни увагу на `(uint32_t)` перед зсувом: з уроку 1-2 ти знаєш, що `p[0] << 24` без приведення може дати переповнення знакового `int`.

## Union: одна пам'ять, кілька поглядів

Усі поля union починаються з однієї адреси; розмір дорівнює найбільшому полю.

```c
typedef union {
    uint32_t word;
    uint8_t  bytes[4];
} u32_bytes_t;

u32_bytes_t u = { .word = 0x12345678 };
// на little-endian: u.bytes[0] == 0x78
```

Застосування у firmware:

- доступ до регістра і як до цілого, і як до окремих полів;
- повідомлення різних типів з однаковим заголовком (тегований union);
- перетворення `float` ↔ байти для передачі (у C це дозволено через union, на відміну від C++).

```c
typedef enum { MSG_TEMP, MSG_ACCEL } msg_type_t;

typedef struct {
    msg_type_t type;              // тег: яке поле union актуальне
    union {
        int16_t temp;
        struct { int16_t x, y, z; } accel;
    } data;
} msg_t;
```

## Bit-fields

Можна оголосити поля структури шириною в кілька біт:

```c
typedef struct {
    uint32_t mode   : 2;
    uint32_t enable : 1;
    uint32_t speed  : 3;
    uint32_t        : 26;   // невикористані біти
} ctrl_bits_t;
```

Виглядає ідеально для регістрів, але стандарт C **не визначає** порядок бітів, вирівнювання і те, чи може поле перетинати межу слова. Різні компілятори роблять по-різному. Тому:

- для внутрішніх прапорців у RAM bit-fields підходять;
- для регістрів і протоколів використовуй маски і зсуви з уроку 1-1 (так роблять CMSIS і більшість драйверів).

## Практика: розбір пакета з CRC8

Протокол датчика по UART (усі багатобайтові поля big-endian):

| Байт | Поле |
|---|---|
| 0 | `0xAA` (стартовий байт) |
| 1 | ID датчика |
| 2–3 | температура, `int16_t`, десяті °C |
| 4–7 | timestamp, `uint32_t`, мс |
| 8 | CRC8 по байтах 1–7 |

CRC8 (поліном 0x07, як у SMBus) рахується так:

```c
uint8_t crc8(const uint8_t *data, size_t len)
{
    uint8_t crc = 0x00;
    while (len--) {
        crc ^= *data++;
        for (int i = 0; i < 8; i++)
            crc = (crc & 0x80U) ? (uint8_t)((crc << 1) ^ 0x07U) : (uint8_t)(crc << 1);
    }
    return crc;
}
```

Розбір:

```c
#define PKT_LEN   9
#define PKT_START 0xAAU

typedef struct {
    uint32_t timestamp;
    int16_t  temp_x10;
    uint8_t  id;
} reading_t;

typedef enum { PKT_OK = 0, PKT_ERR_LEN, PKT_ERR_START, PKT_ERR_CRC } pkt_err_t;

pkt_err_t parse_packet(const uint8_t *buf, size_t len, reading_t *out)
{
    if (buf == NULL || out == NULL || len != PKT_LEN) return PKT_ERR_LEN;
    if (buf[0] != PKT_START)                          return PKT_ERR_START;
    if (crc8(&buf[1], 7) != buf[8])                   return PKT_ERR_CRC;

    out->id        = buf[1];
    out->temp_x10  = (int16_t)get_be16(&buf[2]);
    out->timestamp = get_be32(&buf[4]);
    return PKT_OK;
}
```

Чому так професійно:

- спершу всі перевірки, потім розбір; функція не пише в `out`, якщо пакет битий;
- конкретний код помилки, а не просто `-1`: легше дебажити і логувати;
- розбір через `get_be16/32` працює однаково на STM32, ESP32 і ПК, тож його можна покрити unit-тестами на ПК;
- температура в десятих градуса як ціле: у firmware уникають `float`, де можна.

## Коротко

- Компілятор вирівнює поля і додає padding; поля від більших до менших.
- `packed` прибирає padding, але дає невирівняний доступ; для протоколів надійніше зсуви.
- ARM і ESP32 little-endian, мережа і багато датчиків big-endian.
- Серіалізуй і десеріалізуй зсувами (`get_be16`, `put_be16`), а не `memcpy` структури.
- Union для різних поглядів на одну пам'ять; bit-fields не для регістрів і протоколів.

## Вправи уроку 6

**1.** Яким буде `sizeof` кожної структури на STM32? Переставте поля, щоб мінімізувати розмір.

```c
typedef struct { uint8_t a; uint16_t b; uint8_t c; } s1_t;
typedef struct { uint8_t a; uint32_t b; uint16_t c; uint8_t d; } s2_t;
```

<details><summary>Відповідь</summary>

`s1_t`: a(0), pad(1), b(2..3), c(4), pad(5) = **6**. Переставлено `{ uint16_t b; uint8_t a; uint8_t c; }` = **4**.

`s2_t`: a(0), pad(1..3), b(4..7), c(8..9), d(10), pad(11) = **12**. Переставлено `{ uint32_t b; uint16_t c; uint8_t a; uint8_t d; }` = **8**.

Перевір на ПК через `printf("%zu\n", sizeof(s1_t));`.

</details>

**2.** У пам'яті little-endian МК лежать байти `34 12 78 56` (від меншої адреси). Яке значення прочитаєш як `uint16_t` з першої адреси? Як `uint32_t`? А якщо це big-endian поля протоколу, які значення повертають `get_be16` і `get_be32`?

<details><summary>Відповідь</summary>

Little-endian читання: `uint16_t` = `0x1234`, `uint32_t` = `0x56781234`.
`get_be16` = `0x3412`, `get_be32` = `0x34127856`.

</details>

**3.** Напиши `put_be32(uint8_t *p, uint32_t v)` і `get_le32(const uint8_t *p)`.

<details><summary>Відповідь</summary>

```c
static inline void put_be32(uint8_t *p, uint32_t v)
{
    p[0] = (uint8_t)(v >> 24);
    p[1] = (uint8_t)(v >> 16);
    p[2] = (uint8_t)(v >> 8);
    p[3] = (uint8_t)v;
}

static inline uint32_t get_le32(const uint8_t *p)
{
    return  (uint32_t)p[0]        | ((uint32_t)p[1] << 8) |
           ((uint32_t)p[2] << 16) | ((uint32_t)p[3] << 24);
}
```

</details>

**4.** Напиши `size_t build_packet(const reading_t *r, uint8_t *buf, size_t cap)` для протоколу вище. Повертає довжину пакета або 0, якщо буфер замалий. Потім перевір на ПК: `build_packet` → `parse_packet` має повернути ті самі значення, а зміна будь-якого байта має дати `PKT_ERR_CRC`.

<details><summary>Відповідь</summary>

```c
size_t build_packet(const reading_t *r, uint8_t *buf, size_t cap)
{
    if (r == NULL || buf == NULL || cap < PKT_LEN) return 0;
    buf[0] = PKT_START;
    buf[1] = r->id;
    put_be16(&buf[2], (uint16_t)r->temp_x10);
    put_be32(&buf[4], r->timestamp);
    buf[8] = crc8(&buf[1], 7);
    return PKT_LEN;
}
```

Тест: заповнити `reading_t` значеннями, зокрема від'ємною температурою (наприклад −125), зібрати пакет, розібрати й порівняти поля через `assert`. Потім у циклі по кожному байту 1–7 інвертувати один біт і перевірити, що `parse_packet` повертає `PKT_ERR_CRC`. CRC8 гарантовано ловить будь-яку помилку в одному біті.

</details>

**5.** Колега пропонує розбирати пакет так: `memcpy(&r, &buf[1], 7);` з packed-структурою. Назви дві проблеми.

<details><summary>Відповідь</summary>

1. Порядок байтів: протокол big-endian, а МК little-endian, тож `temp` і `timestamp` будуть з переставленими байтами.
2. Невирівняний доступ до полів packed-структури: на Cortex-M0 це HardFault, на M4 повільніше, а вказівник на поле небезпечний. Плюс код залежить від компілятора і не переноситься.

</details>

## Питання для самоперевірки

<details><summary>Чому sizeof структури більший за суму полів?</summary>

Через вирівнювання: компілятор вставляє padding, щоб кожне поле лежало за адресою, кратною його розміру, а розмір структури був кратним найбільшому вирівнюванню (для масивів структур).

</details>

<details><summary>Що таке endianness і де вона важлива?</summary>

Порядок байтів багатобайтового числа в пам'яті. Little-endian: молодший байт за меншою адресою (ARM, x86, ESP32). Big-endian: старший першим (мережевий порядок, багато датчиків). Важлива при обміні даними між пристроями, читанні регістрів датчиків, роботі з файлами й мережею.

</details>

<details><summary>Чим union відрізняється від struct?</summary>

У struct кожне поле має свою пам'ять, розмір це сума полів плюс padding. У union усі поля ділять одну пам'ять, розмір дорівнює найбільшому полю, і в кожен момент осмислене одне поле.

</details>

<details><summary>Чому для регістрів не використовують bit-fields?</summary>

Стандарт не визначає порядок бітів у bit-field, вирівнювання і розмір доступу. Компілятор може звернутися до регістра 8-бітним доступом там, де периферія вимагає 32-бітного. Маски і зсуви дають повний контроль.

</details>
