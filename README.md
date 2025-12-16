# Infinite Robot Runner

**Infinite Robot Runner** is a dynamic 2D side-scrolling platformer developed in Python using `pygame`. In this game, you control a robot that must navigate an infinitely generating world, jumping over gaps, dodging patrolling enemies, and collecting coins to achieve the highest score.

## Features

*   **Infinite Procedural Generation**: The world generates endlessly as you progress, ensuring a unique experience every run.
*   **Physics-Based Movement**: Custom gravity and jumping mechanics for precise platforming.
*   **Dynamic Enemies**: AI-controlled enemies that patrol platforms.
*   **Scoring System**: Earn points by surviving and collecting gold coins (+100 points).
*   **Visual Effects**: Custom robot sprites, particle effects, and parallax scrolling.
*   **Game Over & Restart**: Quick restart functionality.

## Prerequisites

*   Python 3.x
*   `pygame` library

## Installation

1.  **Clone or Download** the project repository.
2.  **Install Pygame**:
    Open your terminal or command prompt and run:
    ```bash
    pip install pygame
    ```

## How to Play

1.  **Run the Game**:
    Navigate to the project directory in your terminal and execute:
    ```bash
    python game.py
    ```

2.  **Controls**:
    *   **Arrow Keys** or **WASD**:
        *   `Left` / `A`: Move Left
        *   `Right` / `D`: Move Right
        *   `Up` / `W`: Jump
    *   **R**: Restart the game (only on the Game Over screen)

## Project Structure

*   `game.py`: The main entry point containing the game loop and all core logic.
    *   `Player`: Manages the robot's movement and collisions.
    *   `Level`: Handles procedural generation of platforms, enemies, and coins.
    *   `Enemy`: Patrols platforms to hinder the player.
*   `style.css`, `index.html`, `game.js`: Components for a web-based prototype/version of the game.
*   `REPORT.md`: Development history and technical details.

## Credits

Developed as a project exploring procedural generation and game physics.
*   **Phase 1**: Initial Prolog prototype.
*   **Phase 2**: Web-based version using Prolog backend.
*   **Phase 3**: Final native Python/Pygame version for optimal performance.
