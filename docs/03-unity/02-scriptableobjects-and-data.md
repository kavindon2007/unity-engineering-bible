# 02 - ScriptableObjects And Data

ScriptableObjects are one of Unity's strongest architecture tools. They let teams move stable authored data out of scene objects and into reusable project assets.

## What Belongs In ScriptableObjects

Good candidates:

- Item definitions.
- Weapon stats.
- Enemy archetypes.
- Quest definitions.
- Dialogue nodes.
- Evidence definitions.
- Audio event definitions.
- Ability data.
- Level metadata.
- Camera profiles.
- Difficulty curves.

These are authored facts. They usually do not change during play, or if they do, those changes should not mutate the source asset.

## Definition Versus Instance

Separate definition data from runtime instance data.

Example:

```text
ItemDefinition
  id
  displayNameKey
  icon
  maxStack
  tags

InventoryItemStack
  itemId
  quantity
  durability
```

The definition is a ScriptableObject. The stack is runtime/save data.

Do not save a direct asset reference as your only identity. Save a stable ID such as `item.keycard.basement` and resolve it through a database.

## ScriptableObject Databases

For larger projects, create databases:

```text
ItemDatabase
QuestDatabase
DialogueDatabase
EvidenceDatabase
AudioEventDatabase
```

Each database maps stable IDs to definitions. Add validation to catch duplicates.

## Avoid Runtime Mutation Traps

ScriptableObjects are assets. If you mutate them during play, behavior can become confusing, especially in the Editor.

Avoid:

```csharp
playerStats.CurrentHealth -= damage;
```

where `playerStats` is an asset intended to define base stats.

Prefer:

```csharp
var runtimeStats = new CharacterRuntimeStats(playerDefinition.BaseStats);
runtimeStats.CurrentHealth -= damage;
```

Use ScriptableObjects as definitions, not accidental save files.

## Events As ScriptableObjects

Some Unity architectures use ScriptableObject event channels. They can be useful when designers need to wire events in the Inspector.

Use them for:

- Designer-authored event links.
- Cross-scene event references.
- UI/audio reactions.

Be careful with:

- Hidden listener registration.
- Event order assumptions.
- Memory leaks from missed unsubscribe.
- Debugging difficulty.

For code-heavy systems, a typed C# event bus may be clearer.

## Data Review Checklist

For every data asset, answer:

- Is this definition data or runtime state?
- Does it need a stable ID?
- Is it referenced by save data?
- Can designers edit it safely?
- Can invalid references be detected?
- Does changing it affect old saves?
- Is the asset addressable or always loaded?
- Is there a test or validation rule for duplicate IDs?

Data architecture is game architecture.

