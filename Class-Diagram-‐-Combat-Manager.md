
Combat Manager

```mermaid
classDiagram
    class CombatManager {
        +executeAction(action: CombatAction)
    }

    class CombatAction {
        +execute()
    }

    class AttackAction {
        +execute()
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

    class ConsumableAction {
        +execute()
    }

    class HealthPotion {
        +execute()
    }

    class StaminaPotion {
        +execute()
    }

    class DefendAction {
        +execute()
    }

    class RetreatAction {
        +execute()
    }

    CombatManager --> CombatAction
    CombatAction --> AttackAction
    CombatAction --> ConsumableAction
    CombatAction --> DefendAction
    CombatAction --> RetreatAction
    AttackAction --> NormalAttack
    AttackAction --> HeavyAttack
    AttackAction --> SkillAttack
    ConsumableAction --> HealthPotion
    ConsumableAction --> StaminaPotion
```