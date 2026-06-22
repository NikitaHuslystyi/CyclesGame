# CycleGame

## Project Description
**CycleGame** is a text-based adventure game written in Python, inspired by the universe of *Dune*. The player takes on the role of a young heir who must survive on the desert planet Arrakis, make critical decisions, and lead the Fremen people to victory against their oppressors. The game features a character stats system, inventory management, randomized events, and multiple story endings.

## Features
- **Rich storyline** — a branching narrative inspired by the *Dune* universe with meaningful choices that affect the outcome
- **Character stats system** — track health, energy, hunger, hydration, and carry weight in real time
- **Inventory management** — pick up, use, and discard items like weapons, armor, food, and tools
- **Randomized events** — survive a game of Russian roulette where every run is different
- **Real-time mechanics** — energy regenerates over actual time using `time.sleep()`
- **Colored terminal output** — immersive console experience powered by `colorama`
- **Multiple endings** — good ending, bad ending, and several ways to lose along the way
- **Lives system** — you get 3 attempts to complete the story before it's game over

## Installation and Running Instructions

### 1. Clone the repository
```bash
git clone https://github.com/NikitaHuslystyi/CycleGame.git
```

### 2. Navigate to the project folder
```bash
cd CyclesGame
```

### 3. (Optional) Create a virtual environment

**Windows**
```bash
python -m venv venv
```

**macOS/Linux**
```bash
python3 -m venv venv
```

### 4. Activate the virtual environment

**Windows**
```bash
venv\Scripts\activate
```

**macOS/Linux**
```bash
source venv/bin/activate
```

### 5. Install dependencies
```bash
pip install colorama
```

### 6. Run the project
```bash
python CycleGame.py
```

## Gameplay Overview
At the start, you can choose to read the full backstory or skip straight to the action. Throughout the game you will:
- Escape assassination attempts and enemy raids
- Survive in the desert alongside the Fremen people
- Gather resources, weapons, and equipment
- Plan and execute a military operation against the Harkonnen empire
- Face a final confrontation to reclaim your planet

Every wrong decision costs you a life — choose wisely.

## Project Summary
**CycleGame** is a console RPG adventure that demonstrates branching narrative design, player stat tracking (health, energy, hunger, hydration, weight), inventory management, randomized outcomes via Russian roulette mechanics, and timed energy regeneration — all built with Python's standard library and `colorama` for colored terminal output.

## Dependencies
| Package | Version | Purpose |
|---|---|---|
| `colorama` | latest | Colored terminal text output |
| `random` | built-in | Randomized game events |
| `time` | built-in | Real-time energy regeneration |
