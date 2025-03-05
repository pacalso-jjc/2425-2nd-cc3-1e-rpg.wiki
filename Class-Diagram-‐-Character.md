```mermaid
---
title: Character
---
classDiagram
    note "Characters from NPC to Player"
    Character <|-- NPC o-- Inventory
    Character <|-- Player
    Character <|-- Other Characters
    Character o-- Inventory
    Character : +String name
    Character : +String gender
    Character : +isPlayer()
    Character : +()
    
```