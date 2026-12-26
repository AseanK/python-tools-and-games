<p align="center">
  <a href="https://github.com/AseanK/python-tools-and-games" target="_blank">
    <img src="../../images/logo.png" width = "2560px" height = "200px">
  </a>
</p>

# Snake Game

## Rules
1. The snake starts at the center of the screen and moves in any direction using the 'w', 's', 'a', 'd' keys to move up, down, left, or right respectively.
2. A food item appears randomly on the screen.
3. The snake grows in length and the score increases each time the snake eats the food item.
4. The game ends when the snake hits the boundary or collides with its own body.
5. The game can be paused and unpaused by pressing the 'p' key.

## Features

### Pause/Unpause
The game can be paused and unpaused using the 'p' key. This lets you take a break without having to stop the game entirely.

### Sound Effects
The game includes sound effects to enhance the playing experience. When the snake eats a food item, an eating sound effect (eat.wav) plays. When the snake dies, a dying sound effect (die.wav) plays.

### Difficulty Levels
The game offers two difficulty levels: Easy and Hard. You can choose the difficulty level by clicking on the respective buttons on the screen. The difficulty level affects the speed of the snake, making the game more challenging on the Hard level.


## How to play
Clone the full repository so the game can use its bundled
[`package_installer.py`](../../utils/package_installer.py). You don't need to
install a package named `utils` from PyPI.

```sh
git clone https://github.com/AseanK/python-tools-and-games.git
cd python-tools-and-games
python Games/snake_game/game.py
```

You can also run `python game.py` from `Games/snake_game`. The game checks for
Pygame on startup and uses the local requirements file to install it if missing.
Keep `eat.wav` and `die.wav` alongside `game.py`.
