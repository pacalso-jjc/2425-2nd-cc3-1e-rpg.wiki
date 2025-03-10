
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
        +applyAttack()
        -hasEnoughStamina: boolean
        -attackOutcome: String
        -isCritical: boolean
    }

    class NormalAttack {
        +processCriticalHit()
        +execute()
    }

    class HeavyAttack {
        +processCriticalHit()
        +execute()
    }

    class SkillAttack {
        +execute()
    }

    class Consume {
        +execute()
        +applyEffect()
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
        +processDefense()
        +processSkillDefense()
        -reducedDamageFromSkill: boolean
        -isSuccessful: boolean
        -takesDamage: boolean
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