# 01 - Gameplay System Blueprint

Every gameplay system should be designed with the same professional questions. This keeps architecture consistent across player, AI, inventory, dialogue, combat, quests, puzzles, and save systems.

## System Anatomy

For each system, define:

```text
Purpose
Owner
Public API
Runtime state
Authored data
Saved data
Events emitted
Events consumed
Presentation reactions
Debug tools
Tests
Performance risks
```

## Example: Inventory

Purpose:

```text
Track items the player owns and expose operations for adding, removing, stacking, querying, and saving items.
```

Owner:

```text
InventoryService owns inventory rules.
InventoryModel owns runtime state.
ItemDefinition assets own static item data.
InventoryPresenter owns UI.
```

Events:

```text
ItemAdded
ItemRemoved
ItemQuantityChanged
InventoryFull
```

Do not let UI own inventory state. UI displays inventory state and sends commands such as "use item" or "drop item."

## Example: Dialogue

Purpose:

```text
Run authored conversation graphs with conditions, choices, consequences, localization, and presentation hooks.
```

Owner:

```text
DialogueService owns dialogue progression.
DialogueDefinition assets own authored graph data.
DialoguePresenter owns UI display.
QuestService may provide condition values.
```

Events:

```text
DialogueStarted
DialogueLineShown
DialogueChoiceSelected
DialogueEnded
DialogueConsequenceApplied
```

Dialogue should not directly change every possible system. Consequences should be explicit commands or events handled by the proper owner.

## Example: Quest System

Purpose:

```text
Track player progress through authored goals and react to gameplay facts.
```

Owner:

```text
QuestService owns quest state.
QuestDefinition assets own authored quest data.
QuestPresenter owns journal UI.
```

Events consumed:

```text
EvidenceDiscovered
ItemAdded
DialogueEnded
LocationEntered
EnemyDefeated
```

Events emitted:

```text
QuestStarted
QuestObjectiveCompleted
QuestCompleted
QuestFailed
```

Quest logic should react to facts. It should not poll every system every frame.

## Example: Combat

Purpose:

```text
Resolve attacks, damage, health, death, hit reactions, and combat state.
```

Owner:

```text
CombatService or local combat components own damage rules.
Health owns health state.
Animation/Audio/VFX react to hit and death events.
```

Potential data:

```text
WeaponDefinition
DamageTypeDefinition
StatusEffectDefinition
CharacterStatsDefinition
```

Avoid mixing input, animation, damage calculation, health, camera shake, and UI in one combat script.

## Example: AI

Purpose:

```text
Observe world state, choose behavior, and execute actions.
```

Common structure:

```text
Sensor layer -> world facts
Decision layer -> selected intention
Action layer -> movement/animation/gameplay commands
Presentation layer -> animation/audio/VFX feedback
```

Use finite state machines for simple behavior. Use behavior trees, utility AI, or GOAP only when the behavior complexity deserves them.

## System Design Rule

No gameplay system should need to know every other gameplay system. If it does, it is not a system. It is a dependency knot.

