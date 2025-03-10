
Combat Manager

```mermaid
classDiagram
    class CombatManager {
        +executeAction(action: Actions)
        +handleDeath()
        -isAlive: boolean
        -canRetry: boolean
    }

    class Actions {
        +execute()
    }

    class Attack {
        +execute()
        -hasEnoughStamina: boolean
    }

    class NormalAttack {
        +execute()
    }

    class HeavyAttack {
        +execute()
    }

    class SkillAttack {
        +execute()
    }

    class Consume {
        +execute()
        -hasPotions: boolean
    }

    class HealthPotion {
        +execute()
        -isFullHealth: boolean
    }

    class StaminaPotion {
        +execute()
        -isFullStamina: boolean
    }

    class Defend {
        +execute()
    }

    class Retreat {
        +execute()
    }

    CombatManager --> Actions
    Actions --> Attack
    Actions --> Consume
    Actions --> Defend
    Actions --> Retreat
    Attack --> NormalAttack
    Attack --> HeavyAttack
    Attack --> SkillAttack
    Consume --> HealthPotion
    Consume --> StaminaPotion
```