```mermaid
---
title: Consumables
---
classDiagram
    note "Associated with the Player Class"
    Player <-- Consumables
    Consumables <|-- FoodItem
   
    Consumables <|-- DrinkingItems
   