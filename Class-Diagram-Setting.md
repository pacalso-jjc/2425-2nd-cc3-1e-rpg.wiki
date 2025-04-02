# Class Diagram - Setting

## Overview
The **Setting** class is responsible for managing game settings, including user preferences like volume, difficulty level, and resolution settings.

## Attributes:
- **difficulty** (String): Represents the game difficulty level (e.g., "Easy", "Normal", "Hard").
- **volume** (String): Represents the audio volume of the game (e.g., "Low", "Medium", "High").
- **resolution** (String): Represents the screen resolution (e.g., "1920x1080", "1280x720").

## Methods:
- **applySettings()**: Applies the selected settings to the game.
- **resetSettings()**: Resets the settings to their default values.

## UML Diagram

```mermaid
classDiagram
    class Setting {
        +String difficulty
        +String volume
        +String resolution
        +void applySettings()
        +void resetSettings()
    }
