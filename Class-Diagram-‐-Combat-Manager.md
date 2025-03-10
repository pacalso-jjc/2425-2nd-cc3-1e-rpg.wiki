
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

    CombatManager --> CombatAction : executes
    CombatAction <|-- AttackAction : inherits
    CombatAction <|-- ConsumableAction : inherits
    CombatAction <|-- DefendAction : inherits
    CombatAction <|-- RetreatAction : inherits
    AttackAction <|-- NormalAttack : inherits
    AttackAction <|-- HeavyAttack : inherits
    AttackAction <|-- SkillAttack : inherits
    ConsumableAction <|-- HealthPotion : inherits
    ConsumableAction <|-- StaminaPotion : inherits
```