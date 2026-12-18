<h1 align="center">🐍 Snake Game</h1>
 
<p align="center">
  A classic Snake game built with Java Swing.
</p>
 
<p align="center">
  <img src="https://img.shields.io/badge/Java-16%2B-ED8B00?logo=openjdk&logoColor=white" alt="Java 16+">
  <img src="https://img.shields.io/badge/UI-Swing%20%2F%20AWT-blue" alt="Swing / AWT">
  <img src="https://img.shields.io/badge/Tested%20on-JDK%2021-success" alt="Tested on JDK 21">
</p>
 
---
 
## Overview
 
A desktop version of the classic Snake game. Steer the snake with the arrow keys, eat apples to grow longer, and avoid the walls and your own body. The project uses only the Java standard library (Swing and AWT), so there is nothing to install apart from a JDK.
 
## Screenshots
 
<p align="center">
  <img src="https://user-images.githubusercontent.com/103518761/178317912-e2f6c846-0c2c-44ce-9d03-671283a7e194.png" alt="Gameplay" width="420">
  <img src="https://user-images.githubusercontent.com/103518761/178317922-15e1f500-6a53-48d5-a2a4-18f8cf056679.png" alt="Game over" width="420">
</p>
 
## Features
 
- 600 × 600 game window on a 25 px grid
- Smooth movement driven by a Swing `Timer` (85 ms per step)
- Snake grows and the score increases each time an apple is eaten
- Collision detection for the walls and the snake's own body
- "Game Over" screen with the final score
- Prevents reversing straight into yourself (for example, pressing Left while moving Right)
 
## Controls
 
| Key | Action |
|---|---|
| ⬆️ Up arrow | Move up |
| ⬇️ Down arrow | Move down |
| ⬅️ Left arrow | Move left |
| ➡️ Right arrow | Move right |
 
## Requirements
 
- JDK 16 or newer (the Eclipse project is configured for Java 16)
- Verified to compile and run on JDK 21
 
Check your version:
 
```bash
java -version
javac -version
```
 
## Getting Started
 
### Run from the command line
 
```bash
# Clone the repository
git clone https://github.com/flameXpriyanshu/snake-game.git
cd snake-game
 
# Compile into a separate output folder
javac -d out src/*.java
 
# Run
java -cp out SnakeGame
```
 
### Run in Eclipse
 
1. **File → Import → Existing Projects into Workspace** and select the project folder.
2. Open `src/SnakeGame.java`.
3. Click **Run**.
 
## Project Structure
 
```
src/
├── SnakeGame.java   # Entry point (main method)
├── GameFrame.java   # Window setup
└── GamePanel.java   # Game loop, drawing, input and collision logic
```
 
## How It Works
 
- `SnakeGame` creates a `GameFrame`, which holds a single `GamePanel`.
- `GamePanel` keeps the snake's body in two coordinate arrays (`x[]` and `y[]`) and moves it one grid cell on every timer tick.
- Each tick checks whether the head reached the apple, and whether it hit a wall or its own body.
- When a collision happens, the timer stops and the Game Over screen is drawn.
 
## Notes
 
- The score and Game Over text use the **Ink Free** font, which is included with Windows. On macOS and Linux, Java falls back to a default font, so the text may look different.
- To play again after Game Over, close the window and start the game again.
 
## Contributing
 
Suggestions and improvements are welcome. Please open an issue to discuss a change before submitting a pull request.
 
## License
 
No license has been added to this repository yet. Add a `LICENSE` file (for example MIT) if you want others to reuse the code.
 
