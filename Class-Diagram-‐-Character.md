```mermaid
---
title: Character
---
classDiagram
    note "Characters from NPC to Player"
    Character <|-- NPC
    note for Duck "can fly\ncan swim\ncan dive\ncan help in debugging"
    Character <|-- Player
    Character <|-- Other Characters
    Character : +String name
    Character : +String gender
    Character : +isMammal()
    Character : +mate()
    class Duck{
        +String beakColor
        +swim()
        +quack()
    }
    class Fish{
        -int sizeInFeet
        -canEat()
    }
    class Zebra{
        +bool is_wild
        +run()
    }
```