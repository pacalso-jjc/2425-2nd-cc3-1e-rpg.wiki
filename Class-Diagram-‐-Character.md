```mermaid
---
title: Character
---
classDiagram
    note "Characters from NPC to Player"
    Character <|-- NPC
    Character <|-- Player
    Character <|-- Other Characters
    Character -- Inventory
    Character : +String name
    Character : +String gender
    Character : +isMammal()
    Character : +mate()
    
```