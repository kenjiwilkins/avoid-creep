# Avoid Creep

A 2D survival game built with Godot Engine where players must dodge enemies to survive as long as possible.

## Overview

**Avoid Creep** is a simple but engaging arcade-style game where the player controls a character that must avoid various types of enemies (creeps) spawning from the edges of the screen. The objective is to survive for as long as possible while your score increases over time.

## Gameplay

- **Objective**: Avoid colliding with enemies and survive as long as possible
- **Controls**: Use arrow keys to move the player character
  - ↑ Arrow Key: Move up
  - ↓ Arrow Key: Move down  
  - ← Arrow Key: Move left
  - → Arrow Key: Move right
  - Enter: Start game
- **Scoring**: Score increases automatically over time while surviving
- **Game Over**: Game ends when the player collides with any enemy

## Features

- **Multiple Enemy Types**: Flying, swimming, and walking enemy variants with different animations
- **Animated Player Character**: Player has walking and jumping animations with directional sprites
- **Background Music**: Looping forest theme music during gameplay
- **Sound Effects**: Game over sound effect
- **HUD Interface**: Displays current score and game messages
- **Responsive Controls**: Smooth character movement with normalized velocity

## Technical Details

### Built With
- **Godot Engine 4.4** (Forward Plus renderer)
- **GDScript** for game logic
- **Resolution**: 480x720 pixels with canvas item stretching

### Game Components

#### Player (`player.gd`)
- Speed: 400 pixels/second
- Area2D-based collision detection
- Animated sprite with walk and up animations
- Bounded movement within screen limits

#### Enemies (`mob.gd`)
- RigidBody2D-based physics
- Random enemy type selection (flying, swimming, walking)
- Automatic cleanup when leaving screen
- Speed range: 150-250 pixels/second

#### Game Manager (`main.gd`)
- Spawns enemies at random intervals and positions
- Manages score progression
- Handles game state (start, game over, restart)
- Controls timers for enemy spawning and scoring

#### HUD (`hud.gd`)
- Displays real-time score
- Shows game messages ("Get Ready", "Game Over")
- Start button for game restart
- Game over sequence management

### Assets

#### Graphics
- Player sprites (grey character with walk/up animations)
- Enemy sprites (flying, swimming, walking variants)
- Custom game icon

#### Audio
- Background music: "House In a Forest Loop.ogg"
- Game over sound effect: "gameover.wav"

#### Fonts
- Xolonium-Regular.ttf for UI text

## How to Run

1. Install [Godot Engine 4.4+](https://godotengine.org/download)
2. Open the project by importing `project.godot`
3. Press F5 or click "Play" to run the game
4. Use Enter to start and arrow keys to control the player

## Game Flow

1. **Start Screen**: Press Enter to begin
2. **Preparation**: "Get Ready" message appears with countdown
3. **Gameplay**: Avoid enemies while score increases
4. **Game Over**: Collision ends the game, showing final score
5. **Restart**: Click "Start" button to play again

## Development Notes

This appears to be a tutorial project following the classic "Dodge the Creeps" game pattern, commonly used to learn Godot Engine fundamentals including:
- Scene management
- Node communication via signals
- 2D physics and collision detection
- Animation systems
- Audio management
- UI/HUD implementation