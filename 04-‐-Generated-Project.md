# Quick Start
Get your game project up and running in just a few steps!

## Step 1: Generate the Project
Open your terminal and run:
```
gbgen -n MyGame
```
This command creates a new directory called MyGame with the basic project structure and necessary files.

## Step 2: Build the Project
Navigate to the project directory and build the project using CMake:
```
cd MyGame
cmake -B build
cmake --build build/
```
This compiles the project and generates the executable.
## Step 3: Run the Game
Execute your game with:
```
./build/src/MyGame
```
Your game window should now appear, ready for development!

# Project Structure Overview

Here's a quick look at the generated project structure:
```
MyGame/
├── config/
│   └── config.h.in
├── include/
│   ├── config.h
│   ├── MainScene.h
│   ├── MyGame.h
│   └── be/
│       └── [Basic Engine headers]
├── src/
│   ├── main.cpp
│   ├── MainScene.cpp
│   ├── MyGame.cpp
│   └── be/
│       └── [Basic Engine sources]
└── CMakeLists.txt
```
- `config/`: Contains config.h.in, a template for configuration settings like window title and dimensions.
- `include/`: Holds header files, including config.h (generated from config.h.in), your game classes, and Basic Engine headers.
- `src/`: Contains source files for your game and the Basic Engine.
- `CMakeLists.txt`: Build configuration file for compiling the project.

Customizing Your Game
# Updating Configuration

Modify `config/config.h.in` to change game settings:

```cpp
#pragma once

#define MAJOR_VERSION @MyGame_VERSION_MAJOR@
#define MINOR_VERSION @MyGame_VERSION_MINOR@

#define SCREEN_TITLE "MyGame"
#define SCREEN_WIDTH 800
#define SCREEN_HEIGHT 600
#define FRAME_CAP 60
```

After editing, rebuild the project (`cmake --build build/`) to apply changes.

# Adding Game Logic
Your main game class `MyGame` inherits from `be::Game`:
```cpp
// MyGame.h

#pragma once
#include "be/Game.h"

class MyGame final : public be::Game<MyGame> {
public:
    MyGame() = default;
    ~MyGame() = default;
private:
    friend class be::Game<MyGame>;

    void initialize();
    void shutdown();
};
```
Implement game-specific initialization in `MyGame::initialize()`:
```cpp
// MyGame.cpp

#include "MyGame.h"
#include "MainScene.h"
#include "be/SceneManager.h"

void MyGame::initialize() {
    be::SceneManager::getInstance().pushScene<MainScene>();
}

void MyGame::shutdown() {
    // Cleanup code here
}
```
# Working with Scenes

`MainScene` is where you'll write your game logic:
```cpp
// MainScene.cpp

#include "MainScene.h"

void MainScene::initialize() {
    // Initialization code
}

void MainScene::update() {
    // Game logic and input handling
}

void MainScene::render(SDL_Renderer* renderer) {
    // Rendering code
}

void MainScene::shutdown() {
    // Cleanup code
}
```

# Handling Input
Use `KeyManager` to handle keyboard input:
```cpp
// In your update() method
auto& keys = be::KeyManager::getInstance();
if (keys.isKeyPressed(SDLK_ESCAPE)) {
    be::SceneManager::getInstance().popScene();
}
```

# Managing Scenes
Use SceneManager to control scene flow:

- Push a Scene:
```cpp
be::SceneManager::getInstance().pushScene<NewScene>();
```

- Pop a Scene:
```cpp
be::SceneManager::getInstance().popScene();
```

- Swap Scenes:
```
be::SceneManager::getInstance().swap<NewScene>();
```

# Next Steps
- Experiment: Modify `MainScene` to add game objects and logic.
- Explore: Check out the __Basic Engine__ headers in `include/be/` for more features.
- Learn: Dive into SDL documentation for advanced rendering and input handling.

Happy coding!