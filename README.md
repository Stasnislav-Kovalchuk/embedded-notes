# Бібліотека Embedded

Особиста база знань, яку я поповнюю, поки вчуся на Junior Embedded / IoT інженера: C для мікроконтролерів, STM32, ESP-IDF, FreeRTOS, UART/SPI/I2C/CAN, MQTT.

*My personal Embedded/IoT knowledge base: lesson notes, cheat sheets and interview Q&A, growing as I learn.*

**Сайт:** https://stasnislav-kovalchuk.github.io/embedded-notes/

## Що всередині

- 8 модулів навчального плану: теорія, практика, питання зі співбесід
- Конспекти уроків з прикладами коду і вправами
- Шпаргалки, глосарій, повнотекстовий пошук
- Інтерактивний тренажер бітових операцій

## Структура

```
index.html          сторінка (весь рендер на JS, без збірки)
data/library.json   модулі, статус навчання, питання і відповіді, глосарій
lessons/*.md        уроки: front matter + Markdown
cheats/*.md         шпаргалки
```

## Як додати урок

1. Створити `lessons/<модуль>-<номер>-<назва>.md` з front matter (`id`, `module`, `title`, `date`, `tags`, `summary`).
2. Додати шлях у масив `lessons` у `data/library.json`, оновити `now` і `updated`.
3. Закомітити: GitHub Pages оновить сайт сам.

Відповіді у вправах ховаються в `<details><summary>Відповідь</summary> … </details>`, тренажер бітів вставляється через `<div data-widget="bits"></div>`.
