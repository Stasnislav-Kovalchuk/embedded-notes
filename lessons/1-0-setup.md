---
id: 1-0
module: 1
title: Робоче середовище: gcc, Make, Git, VS Code
date: 2026-11-30
tags: gcc, WSL, VS Code, Git, Makefile, -Wall, налаштування
summary: Встановлюємо інструменти, збираємо першу програму з попередженнями і створюємо навчальний репозиторій.
---

## Навіщо окремий урок про інструменти

На співбесіді тебе не спитають, як встановити gcc. Але в перший робочий день ти отримаєш репозиторій з Makefile або CMake, toolchain для ARM і завдання «збери і проший». Інженер, який впевнено живе в терміналі, онбордиться за день, а не за тиждень. Тому весь модуль 1 ми пишемо C на ПК так само, як пишуть firmware: з командного рядка, з суворими попередженнями і з Git.

## Що встановити

| Інструмент | Навіщо | Як (Windows) |
|---|---|---|
| WSL2 + Ubuntu | Linux-середовище, як у більшості embedded-команд | `wsl --install` у PowerShell від адміністратора, перезавантаження |
| gcc, make, gdb | компілятор C, збірка, дебагер | в Ubuntu: `sudo apt update && sudo apt install build-essential gdb` |
| Git | контроль версій | `sudo apt install git` |
| VS Code | редактор | з code.visualstudio.com, розширення **WSL** і **C/C++** |
| cppcheck | статичний аналіз (знадобиться пізніше) | `sudo apt install cppcheck` |

Якщо в тебе macOS або Linux, WSL не потрібен: gcc (або clang) і make вже є або ставляться пакетним менеджером.

Перевір, що все працює:

```bash
gcc --version
make --version
git --version
```

Відкрий VS Code з WSL: в терміналі Ubuntu перейди в папку і набери `code .`. У лівому нижньому куті має бути напис **WSL: Ubuntu**. Так редактор працює всередині Linux, і компілятор той самий, що в терміналі.

## Перша програма

```c
// main.c
#include <stdio.h>
#include <stdint.h>

int main(void)
{
    uint8_t counter = 250;
    for (int i = 0; i < 10; i++) {
        counter++;
        printf("counter = %u\n", counter);
    }
    return 0;
}
```

Зберемо її так, як збирають firmware: з усіма попередженнями, і щоб попередження зупиняли збірку.

```bash
gcc -std=c11 -Wall -Wextra -Werror -O2 -g main.c -o main
./main
```

| Прапорець | Що означає |
|---|---|
| `-std=c11` | стандарт C11, без розширень, які «випадково» працюють |
| `-Wall -Wextra` | майже всі корисні попередження |
| `-Werror` | попередження стає помилкою: збірка не пройде |
| `-O2` | оптимізація як у реальній прошивці (баги з `volatile` видно тільки з нею) |
| `-g` | дебаг-інформація для gdb |

Подивись на вивід: після 255 лічильник стає 0. Це wrap-around `uint8_t`, про який був урок 1-1.

## Мінімальний Makefile

Набирати команду щоразу незручно, і в командах це роблять через Make. Створи файл `Makefile` (відступи тільки **табом**):

```makefile
CC      = gcc
CFLAGS  = -std=c11 -Wall -Wextra -Werror -O2 -g
TARGET  = main
SRCS    = main.c

$(TARGET): $(SRCS)
	$(CC) $(CFLAGS) $(SRCS) -o $(TARGET)

run: $(TARGET)
	./$(TARGET)

clean:
	rm -f $(TARGET)

.PHONY: run clean
```

Тепер `make` збирає, `make run` збирає і запускає, `make clean` прибирає. Make перезбирає тільки тоді, коли `main.c` новіший за `main`. Детально Makefile розберемо в уроці 1-7.

## Навчальний репозиторій

Увесь код уроків і вправ складай в один репозиторій `embedded-practice` на GitHub. Через пів року це стане доказом системної роботи, а історія комітів покаже, що ти вчився регулярно.

```bash
mkdir embedded-practice && cd embedded-practice
git init
mkdir -p m1/l0-setup
# поклади туди main.c і Makefile
printf "main\n*.o\n*.elf\n*.bin\n*.map\nbuild/\n" > .gitignore
git add .
git commit -m "m1: add setup lesson example with Makefile"
```

Створи порожній репозиторій на GitHub і підключи його:

```bash
git remote add origin https://github.com/<твій-логін>/embedded-practice.git
git branch -M main
git push -u origin main
```

Структура, до якої прийдемо:

```text
embedded-practice/
├── m1/          # модуль 1: C на ПК
│   ├── l0-setup/
│   ├── l1-bits/
│   └── ...
├── m2/          # модуль 2: STM32 bare-metal
└── README.md    # що тут і як збирати (англійською)
```

Повідомлення комітів пиши англійською в наказовому способі: `Add ring buffer push/pop`, `Fix off-by-one in parser`. Так прийнято в більшості команд.

## Дебагер за 5 хвилин

gdb знадобиться з першого ж тижня, а на STM32 він буде основним інструментом.

```bash
gdb ./main
(gdb) break main          # зупинитися на вході в main
(gdb) run
(gdb) next                # наступний рядок
(gdb) print counter       # значення змінної
(gdb) print/x counter     # у hex
(gdb) watch counter       # зупинятися, коли змінна змінюється
(gdb) continue
(gdb) quit
```

У VS Code те саме робиться кнопками, але раз пройти це в терміналі варто: на залізі через OpenOCD ти побачиш той самий gdb.

## Коротко

- Пишемо і збираємо C з терміналу Linux (WSL), як у реальній команді.
- Завжди `-Wall -Wextra -Werror`, тестуємо з `-O2`.
- Make автоматизує збірку, Git зберігає історію, gdb показує, що відбувається всередині.

## Вправи уроку 0

**1.** Встанови інструменти, збери програму вище й запусти через `make run`. Що вона виведе?

<details><summary>Відповідь</summary>

```text
counter = 251
counter = 252
counter = 253
counter = 254
counter = 255
counter = 0
counter = 1
counter = 2
counter = 3
counter = 4
```

`uint8_t` після 255 переповнюється за модулем 256 і починає з нуля.

</details>

**2.** Додай у `main` рядок `int unused;` і збери. Що станеться і чому це добре?

<details><summary>Відповідь</summary>

Збірка впаде з помилкою `unused variable 'unused' [-Werror=unused-variable]`. `-Wall` вмикає попередження, а `-Werror` перетворює його на помилку. У firmware невикористана змінна часто означає, що ти забув щось під'єднати, тож краще дізнатися про це від компілятора, а не від заліза.

</details>

**3.** Запусти програму в gdb, постав `watch counter` і подивись, на якій ітерації `counter` стає 0. Яку команду gdb використаєш, щоб побачити значення в двійковому вигляді?

<details><summary>Відповідь</summary>

`print/t counter`. Формати: `/x` hex, `/d` десятковий, `/t` двійковий, `/c` символ. Зверни увагу: з `-O2` gdb може показувати `<optimized out>`. Тоді збери з `-O0 -g` для навчального дебагу.

</details>

**4.** Створи репозиторій `embedded-practice`, закоміть цей урок і надішли мені посилання в проєкті.

## Питання для самоперевірки

<details><summary>Навіщо компілювати з -Werror?</summary>

Щоб жодне попередження не пройшло непоміченим. У великому проєкті 200 «безпечних» попереджень ховають одне справжнє, наприклад порівняння signed з unsigned або неініціалізовану змінну.

</details>

<details><summary>Чому навчальні приклади варто перевіряти з -O2, а не лише -O0?</summary>

Реальні прошивки збирають з оптимізацією. Частина багів (відсутній `volatile`, UB при переповненні) проявляється тільки тоді, коли компілятор оптимізує код.

</details>
