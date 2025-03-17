``` mermaid
--- 
title: DialogueOption
---
classDiagram
     class DialogueOption {
          - name: String
          - role: String
          + speak(): void

          - id: int
          - text: String
          - speaker: Character
          - display(): void

          - text: String
          - nextId: int
          - isFinal: bool
          + select(): void
          + display(): void
          }
```