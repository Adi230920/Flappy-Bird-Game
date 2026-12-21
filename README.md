# Flappy Bird Game

A desktop Flappy Bird-style game built with Java Swing. The player keeps a bird airborne by pressing **Space**, avoiding randomly positioned pipe pairs while the score increases.

## Features

- 360 x 640 pixel game window
- Java 2D/Swing rendering
- Animated bird movement driven by gravity
- Randomly generated top and bottom pipes
- Pipe-and-bird collision detection
- Score display
- Game-over state
- Space-key restart after a collision

## How to Play

1. Press **Space** to make the bird flap upward.
2. Fly through the gaps between the pipes.
3. Avoid touching the pipes or leaving the bottom of the screen.
4. Each completed pipe pair adds 1 point.
5. Press **Space** after a collision to restart.

The bird also cannot move above the top of the window.

## Project Structure

| File | Purpose |
| --- | --- |
| `App.java` | Creates the Swing window and starts the game. |
| `FlappyBird.java` | Implements the game panel, assets, physics, pipes, scoring, collision detection, and keyboard input. |
| `flappybirdbg.png` | Background image. |
| `flappybird.png` | Bird sprite. |
| `toppipe.png` | Top-pipe sprite. |
| `bottompipe.png` | Bottom-pipe sprite. |

The repository also contains `App` and `Game logic and components`, which are extensionless copies of the Java source files. Use `App.java` and `FlappyBird.java` to build and run the project.

## Requirements

- Java Development Kit (JDK) 8 or newer
- A graphical desktop environment

No external libraries or dependency manager are required.

## Run Locally

Clone the repository and enter the project directory:

```bash
git clone https://github.com/Adi230920/Flappy-Bird-Game.git
cd Flappy-Bird-Game
```

Compile the Java source files:

```bash
javac App.java FlappyBird.java
```

Start the game:

```bash
java App
```

## Implementation Overview

`App` creates a fixed-size, non-resizable `JFrame`, adds a `FlappyBird` panel, and makes the panel receive keyboard focus.

`FlappyBird` extends `JPanel` and:

- Loads all PNG assets relative to the class resource path.
- Uses `javax.swing.Timer` to run the game loop at approximately 60 frames per second.
- Uses a separate two-second timer to place a new pipe pair.
- Applies gravity and vertical velocity to the bird.
- Moves pipes leftward and detects collisions with `Rectangle`-style boundary comparisons.
- Awards 0.5 score for each pipe once the bird passes it, resulting in 1 point per pipe pair.
- Stops the timers on game over and resets the game state when the player presses Space.

## Controls

| Key | Action |
| --- | --- |
| `Space` | Flap upward |
| `Space` after collision | Restart the game |

## License

No license has been added to this repository. All rights remain with the repository owner unless a license is explicitly provided.
