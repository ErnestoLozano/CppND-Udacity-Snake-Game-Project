# CPPND: Capstone Snake Game Example

This is a forked repo for the Capstone project in the [Udacity C++ Nanodegree Program](https://www.udacity.com/course/c-plus-plus-nanodegree--nd213). The original repo was inspired by [this](https://codereview.stackexchange.com/questions/212296/snake-game-in-c-with-sdl) excellent StackOverflow post and set of responses.

<img src="snake_game.gif"/>

The project pretends to extend the well-known snake game, in its basic version. 

## Game add-ons!

The following additions have been implemented:

* Multiplayer (up to 2 players): Have the chance to play with two snakes simultaneously!
An initial number of players selection window will pop up to let you choose.
One player can move the snake with the arrows, while the other can control it with the asdw keys (qwerty).

<img src="multiplayer.png"/>

* Autonomous snakes: Pay attention to the game! Otherwise, if a player is inactive for 4 seconds or more, the snake will take over the control!
Using the path planning Astar algorithm, the autonomous snakes will challenge your skills!
If after a while, the player decides to resume playing, the control is given back to the player as soon as a key-press takes place!

## Rubric points

### Compiling and Testing

* The submission compiles and runs without errors on the Udacity project workspace.

### Loops, Functions, I/O

* The project demonstrates an understanding of C++ functions and control structures.
* The project accepts user input and processes the input 
  * Number of players selection. See rendered.h/.cpp -> int Renderer::ShowPlayerMenu()

### Object Oriented Programming

* One or more classes are added to the project with appropriate access specifiers for class members.
  * Added Grid and RoutePlanner classes. See grid.h/grid.cpp and grid_route_planner.h/.cpp
* Class constructors utilize member initialization lists.
  * See game.cpp (Lines 6-13).
  * See grid_route_planner.cpp (Lines 6-7).
  * See grid.cpp (Line 12).
  * See renderer.cpp (Lines 5-11).
  * See snake.h (Lines 15-19).
* Classes abstract implementation details from their interfaces.

### Memory Management

* The project makes use of references in function declarations.
  * See snake.h -> SetPlannedPath method.
  * See controller.h -> HandleInput method.
  * See grid_route_planner -> Grid &model member.
* The project uses scope / Resource Acquisition Is Initialization (RAII) where appropriate.
  * No manual delete anywhere
  * Use of containers which handle their own memory (e.g. std::vector, std::deque).
  * No dangling threads.
  * etc.
* The project uses move semantics to move data instead of copying it, where possible.
  * game.cpp -> Line 156 -> [sx, sy, gx, gy, temp = std::move(temp)]() mutable -> std::vector<std::pair<int,int>> {}
* The project uses smart pointers instead of raw pointers.
  * See game.h -> std::vector<std::unique_ptr<Snake>> snakes;

### Concurrency 

Each snake's path planning is pushed into background tasks using std::async and std::future.

* The project uses multithreading.
  * std::async. See Game::SubmitPlan, Game::TryInstallPlan.
* A promise and future is used in the project.
  * Future used explicitly. See Game::SubmitPlan, Game::TryInstallPlan.
  * Promise (not declared as such for async) is wrapped in task return value as a hidden promise.


## Dependencies for Running Locally
* cmake >= 3.7
  * All OSes: [click here for installation instructions](https://cmake.org/install/)
* make >= 4.1 (Linux, Mac), 3.81 (Windows)
  * Linux: make is installed by default on most Linux distros
  * Mac: [install Xcode command line tools to get make](https://developer.apple.com/xcode/features/)
  * Windows: [Click here for installation instructions](http://gnuwin32.sourceforge.net/packages/make.htm)
* SDL2 >= 2.0
  * All installation instructions can be found [here](https://wiki.libsdl.org/Installation)
  >Note that for Linux, an `apt` or `apt-get` installation is preferred to building from source. 
* gcc/g++ >= 5.4
  * Linux: gcc / g++ is installed by default on most Linux distros
  * Mac: same deal as make - [install Xcode command line tools](https://developer.apple.com/xcode/features/)
  * Windows: recommend using [MinGW](http://www.mingw.org/)

## Basic Build Instructions

1. Clone this repo.
2. Make a build directory in the top level directory: `mkdir build && cd build`
3. Compile: `cmake .. && make`
4. Run it: `./SnakeGame`.


## CC Attribution-ShareAlike 4.0 International


Shield: [![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

This work is licensed under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa].

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg
