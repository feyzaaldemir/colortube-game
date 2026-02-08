# ColorTubeGame (Color Sorting Puzzle Game)

ColorTubeGame is a color sorting puzzle game developed using LibGDX.  
The main goal of the game is to move colored balls between tubes and group the same colors together by following simple but strict rules. The game focuses on logical thinking, planning moves ahead, and understanding constraints.

## Game Logic Overview
- A ball can be moved only if it is on top of a tube
- A move is allowed only when the destination tube is empty or has the same color on top
- Each tube has a fixed capacity
- A level is completed when each tube contains balls of only one color

These rules are enforced programmatically to prevent invalid moves and ensure consistent gameplay.

## Features
- Color sorting puzzle mechanics
- Level-based progression system
- Rule-based move validation
- Smooth ball and tube animations
- Clean and maintainable code structure
- Android and desktop platform support

## Technologies
- Java
- LibGDX
- Gradle

## Project Structure
- `core`: Contains the main game logic, rule validation, and rendering shared across platforms
- `android`: Android-specific launcher and configurations

## How to Run
- Open the project with IntelliJ IDEA or Android Studio
- Let Gradle sync the dependencies
- Run the desktop or Android module

## Notes
This project was developed with a focus on clarity, modularity, and readable game logic rather than visual complexity.

## Play the Game
You can play the game via itch.io:
https://feyzaaldemir.itch.io/colortube
