```mermaid
---
title: Swordsman
---
classDiagram   
    class Swordsman{
        +int swordSkillLevel
        -Weapon equippedWeapon
        +void attack()
        +void block()
        +void counter()
        +void dodge()
    }