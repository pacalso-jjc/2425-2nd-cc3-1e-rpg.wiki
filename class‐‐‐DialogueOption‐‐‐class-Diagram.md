```mermaid
---
title: Animal example
---
classDiagram
    class dialogueOption{
        - optionText: String
        - nextDialogue: Dialogue
        - action: Condition
        - isSelected: Boolean

        + displayOption(): void
        + executedAction(): void
        + checkCondition(): Boolean
    }

```