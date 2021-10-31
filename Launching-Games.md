This project makes use of the [AOC-auto-game](https://github.com/FLWL/aoc-auto-game) repo to configure and launch games automatically.
The file `game_launcher.py` contains all classes and functions you will need to do just that.

**Please don't run this file as a script directly. It is meant to be a library.**

Use the links below to navigate to the documentation of a certain class.

## Classes

* Launcher - The main entrypoint of this library
* Game - A class containing all information on the actual process and the running game itself
* GameStats - Contains all statistics on the game
* PlayerStats - Contains statistics on a single player
* GameSettings - Used to pass around map, civs and other settings
* GameStatus - A simple enum used when reading out the current status of a game