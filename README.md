# 🏜️ CycleGame — Dune Text Adventure / Пригодницька текстова гра «Дюна»

---

## 🌐 Language / Мова

- [🇬🇧 English](#english-version)
- [🇺🇦 Українська](#ukrainian-version)

---

<a name="english-version"></a>
# 🇬🇧 English Version

## 📌 Table of Contents
1. [Project Purpose](#1-project-purpose)
2. [Team Composition](#2-team-composition)
3. [File Contents](#3-file-contents)
4. [Modules & Technologies](#4-modules--technologies)
5. [How to Run](#5-how-to-run)
6. [Project Overview](#6-project-overview)
7. [Conclusion](#7-conclusion)

---

## 1. Project Purpose

**CycleGame** is a text-based adventure game built in Python that demonstrates the core concepts of programming for beginners:

- Using **loops** (`while`, `for`) to control game flow
- Working with **conditions** (`if/elif/else`) for branching storylines
- Managing **variables** and **data types** (booleans, integers, strings, lists)
- Applying **randomness** (`random.shuffle`) in gameplay mechanics
- Using **time delays** (`time.sleep`) for interactive real-time effects
- Styling console output with **third-party libraries** (`colorama`)

This project is ideal for a beginner to see how all these concepts work together in a real, playable product.

---

## 2. Team Composition

| Role | Participant | GitHub |
|------|------------|--------|
| Developer | *Nikita Huslystyi* | [NikitaHuslystyi](https://github.com/NikitaHuslystyi) |
---
## 3. File Contents

```
CycleGame/
│
└── CycleGame.py       # Main game file — all logic, story, and mechanics
```

**Navigation through `CycleGame.py`:**
- Lines 1–20 — Imports, `colorama` initialization, color constants
- Lines 21–30 — Game flags (item pickup status) and player characteristics
- Lines 31+ — Main `while` game loop with the full storyline

---

## 4. Modules & Technologies

| Module | Purpose |
|--------|---------|
| `colorama` | Colorizes console text (cyan, blue, magenta, green, red) |
| `random` | Shuffles the revolver chamber for the roulette mechanic |
| `time` | Creates `time.sleep()` delays for energy regeneration and shooting |

**Language:** Python 3.x  
**Environment:** Console / Terminal

---

## 🚀 5. How to Run

### Prerequisites
- Python **3.10+** installed

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/NikitaHuslystyi/CyclesGame.git
   cd CyclesGame
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # macOS / Linux
   .venv\Scripts\activate           # Windows
   ```

3. **Install dependencies**
   ```bash
   pip install colorama
   ```

4. **Run the game**
   ```bash
   python CycleGame.py
   ```

5. **Play!**
   Read the text, make choices by entering numbers (`1` or `2`), and try to reach the winning ending.

> ⚠️ The game runs in a terminal/command prompt. A standard IDE console (e.g., PyCharm) also works fine.

---

## 6. Project Overview

### 📖 Key Story Moments & Mechanics

| Moment | Mechanic Used |
|--------|--------------|
| Drone attack | `if/else` branching |
| Russian roulette | `random.shuffle` + list pop |
| Sandworm escape | Decision with lives penalty |
| Helicopter hijack | `while True` loop with break |
| Energy regeneration (×2) | `time.sleep(1)` + incremental counter |
| Weapon inventory | Boolean flags + weight variable |
| Password cracker | `for` loop 1–1000 |
| Final battle | Nested `while True` + win flag |

### 🖥️ Console Color Scheme

| Color | Used For |
|-------|---------|
| 🔵 Cyan | Story narration |
| 🔵 Blue | Player input prompts |
| 🟣 Magenta | Choices |
| 🟢 Green | Victory messages |
| 🔴 Red | Death / damage |
| 🔴 Bright Red | Character stats |

---

## 7. Conclusion

**What this project taught us:**
- How to structure a program around a main `while` loop
- How to use flags (booleans) to track game state
- How to create branching stories using nested conditions
- How to connect a third-party library and use it practically
- How to simulate real-time mechanics with `time.sleep()`

**How the project can grow further:**
- Add a save/load system using `json` or `pickle`
- Add an inventory display command
- Create a graphical version using `pygame` or `tkinter`
- Add sound effects and background music
- Translate to English for an international audience

---

<a name="ukrainian-version"></a>
# 🇺🇦 Українська версія

## 📌 Зміст
1. [Мета проєкту](#1-мета-проєкту)
2. [Склад команди](#2-склад-команди)
3. [Зміст файлу](#3-зміст-файлу)
4. [Модулі та технології](#4-модулі-та-технології)
5. [Як запустити](#5-як-запустити)
6. [Зміст проєкту](#6-зміст-проєкту)
7. [Висновок](#7-висновок)

---

## 1. Мета проєкту

**CycleGame** — це текстова пригодницька гра на Python, яка демонструє базові концепції програмування для початківців:

- Використання **циклів** (`while`, `for`) для керування ходом гри
- Робота з **умовами** (`if/elif/else`) для розгалуження сюжету
- Керування **змінними** та **типами даних** (булеві, цілі числа, рядки, списки)
- Застосування **випадковості** (`random.shuffle`) у механіках геймплею
- Використання **затримок часу** (`time.sleep`) для інтерактивних ефектів у реальному часі
- Стилізація виводу в консолі за допомогою **сторонніх бібліотек** (`colorama`)

Цей проєкт ідеально підходить початківцю, щоб побачити, як усі ці концепції працюють разом у реальному, ігровому продукті.

---

## 2. Склад команди

| Роль | Учасник | GitHub |
|------|---------|--------|
| Розробник | *Нікіта Гуслистий* | [NikitaHuslystyi](https://github.com/NikitaHuslystyi) |
---

## 3. Зміст файлу

```
CycleGame/
│
└── CycleGame.py       # Головний файл гри — вся логіка, сюжет і механіки
```

**Навігація по `CycleGame.py`:**
- Рядки 1–20 — Імпорти, ініціалізація `colorama`, константи кольорів
- Рядки 21–30 — Прапорці гри (стан підбору предметів) та характеристики гравця
- Рядки 31+ — Головний цикл `while` з повним сюжетом

---

## 4. Модулі та технології

| Модуль | Призначення |
|--------|-------------|
| `colorama` | Розфарбовує текст у консолі (блакитний, синій, пурпурний, зелений, червоний) |
| `random` | Перемішує барабан револьвера для ігрової механіки рулетки |
| `time` | Створює затримки `time.sleep()` для регенерації енергії та стрільби |

**Мова:** Python 3.x  
**Середовище:** Консоль / Термінал

---

## 🚀 5. Як запустити

### Що потрібно
- Встановлений **Python 3.10+**

### Кроки

1. **Клонуйте репозиторій**
   ```bash
   git clone https://github.com/NikitaHuslystyi/CyclesGame.git
   cd CyclesGame
   ```

2. **Створіть віртуальне середовище**
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # macOS / Linux
   .venv\Scripts\activate           # Windows
   ```

3. **Встановіть залежності**
   ```bash
   pip install colorama
   ```

4. **Запустіть гру**
   ```bash
   python CycleGame.py
   ```

5. **Грайте!**
   Читайте текст, робіть вибір, вводячи цифри (`1` або `2`), і намагайтеся досягти переможної кінцівки.

> ⚠️ Гра запускається в терміналі/командному рядку. Стандартна консоль IDE (наприклад, PyCharm) також підходить.
---

## 6. Зміст проєкту

### 📖 Ключові моменти сюжету та механіки

| Момент | Використана механіка |
|--------|---------------------|
| Атака дрона | Розгалуження `if/else` |
| Російська рулетка | `random.shuffle` + pop зі списку |
| Втеча від хробака | Рішення зі штрафом на спроби |
| Захоплення гелікоптера | Цикл `while True` з break |
| Регенерація енергії (×2) | `time.sleep(1)` + лічильник |
| Інвентар зброї | Булеві прапорці + змінна ваги |
| Зломщик паролів | Цикл `for` від 1 до 1000 |
| Фінальна битва | Вкладений `while True` + прапорець перемоги |

### 🖥️ Колірна схема консолі

| Колір | Використовується для |
|-------|---------------------|
| 🔵 Блакитний | Оповідання сюжету |
| 🔵 Синій | Підказки для введення |
| 🟣 Пурпурний | Варіанти вибору |
| 🟢 Зелений | Повідомлення про перемогу |
| 🔴 Червоний | Смерть / пошкодження |
| 🔴 Яскраво-червоний | Характеристики персонажа |

---

## 7. Висновок

**Чому проєкт був корисним та чого навчилися:**
- Як структурувати програму навколо головного циклу `while`
- Як використовувати прапорці (булеві значення) для відстеження стану гри
- Як створювати розгалужені сюжети за допомогою вкладених умов
- Як підключити сторонню бібліотеку та використовувати її практично
- Як симулювати механіки реального часу за допомогою `time.sleep()`

**Як можна розвивати проєкт далі:**
- Додати систему збереження/завантаження за допомогою `json` або `pickle`
- Додати команду відображення інвентарю
- Створити графічну версію з використанням `pygame` або `tkinter`
- Додати звукові ефекти та фонову музику
- Перекласти текст на англійську для міжнародної аудиторії
