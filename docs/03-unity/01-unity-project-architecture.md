# 01 - Unity Project Architecture

A Unity project has two architectures:

1. The code architecture.
2. The asset and scene architecture.

Most teams discuss the first and accidentally ignore the second. In Unity, assets are part of architecture. Prefabs, ScriptableObjects, scenes, Addressables groups, animation controllers, UI documents, materials, and editor tools all shape how the project behaves.

## Recommended Top-Level Structure

```text
Assets/
  _Project/
    Art/
    Audio/
    Code/
    Content/
    Editor/
    Prefabs/
    Scenes/
    Settings/
    UI/
```

The `_Project` prefix keeps custom game assets separate from imported packages.

Inside `Code`:

```text
Code/
  Core/
  Domain/
  Application/
  Gameplay/
  Presentation/
  Infrastructure/
  UnityAdapters/
  Shared/
  Tests/
```

For a smaller project:

```text
Code/
  Core/
  Gameplay/
  UI/
  Audio/
  Data/
  Utilities/
```

Use the smallest structure that still keeps ownership clear.

## Scenes

Use scenes intentionally.

Common model:

```text
Boot.unity
MainMenu.unity
Persistent.unity
Level_01.unity
Level_02.unity
```

`Boot` initializes services and loads the first flow. `Persistent` can hold objects that survive scene transitions, but avoid turning it into a hidden dumping ground. Level scenes should mostly contain authored content, not global architecture.

## Prefabs

Prefabs should be complete, validated units.

Rules:

- Required references should be assigned before runtime.
- Missing references should be caught through validation.
- Prefabs should not find global systems by scene search during gameplay.
- Variants should be used for content differences, not major logic forks.
- Shared data should live in ScriptableObjects, not duplicated fields.

## ScriptableObjects

Use ScriptableObjects for:

- Static tuning data.
- Item definitions.
- Enemy definitions.
- Dialogue graphs.
- Quest definitions.
- Audio event definitions.
- Camera profiles.
- Ability definitions.
- Level metadata.

Avoid using ScriptableObjects as mutable global state unless the team understands Unity asset persistence and play mode behavior. Runtime state usually belongs in runtime models or services.

## Addressables

Use Addressables when the project needs:

- Async loading.
- Content bundles.
- DLC or remote content.
- Memory control.
- Large asset libraries.

Do not use Addressables just because they are professional. They add build pipeline complexity. When needed, wrap loading behind an interface so gameplay systems do not depend directly on address strings.

## Naming

Use predictable names:

```text
Player.prefab
Enemy_Guard.prefab
Item_Keycard.asset
Quest_FindTheWitness.asset
Dialogue_Mira_Intro.asset
SFX_Door_Open.asset
Scene_Mansion_Interior.unity
```

Names are tooling. A clean project can be searched.

## Validation

Build editor validation early:

- Required field checks.
- Duplicate ID checks.
- Missing localization keys.
- Invalid quest references.
- Broken dialogue links.
- Missing addressable labels.
- Save key collisions.

The best time to catch content errors is before pressing Play.

