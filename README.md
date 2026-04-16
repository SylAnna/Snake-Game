# Snake Game

A desktop Snake game built with Python and Pygame. The project includes a start screen, game-over screen, random food placement, background music, sound effects, and classic snake movement using the arrow keys.

## Features

- Classic Snake gameplay
- Keyboard controls with movement restrictions to prevent reversing into the snake body
- Random food spawning
- Snake growth after eating food
- Wall and self-collision detection
- Start screen and game-over screen
- Background music and bite sound effects

## Tech Stack

- Python
- Pygame

## Project Structure

```text
Snake-Game/
|- main.py
|- game_manager.py
|- snake.py
|- food.py
|- snake_enums.py
|- square.py
|- audio/
   |- gulp.wav
   |- music.ogg
```

## How To Run

1. Install Python 3.
2. Install Pygame:

```bash
pip install pygame
```

3. Run the game:

```bash
python main.py
```

## Controls

- `Enter`: start the game or restart after game over
- `Up Arrow`: move up
- `Down Arrow`: move down
- `Left Arrow`: move left
- `Right Arrow`: move right
- Close the game window to exit

## Learning Goals

This project demonstrates:

- object-oriented design in Python
- game loops and state management
- event handling with Pygame
- collision detection
- simple audio integration
