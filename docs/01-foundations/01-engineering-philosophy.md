# 01 - Engineering Philosophy

Senior Unity engineering starts with restraint.

The beginner mistake is writing everything directly where it is first needed. The advanced mistake is wrapping everything in abstractions before the game has proven it needs them. Professional engineering lives between those two extremes. It builds enough structure to protect the project, but not so much structure that the team starts serving the architecture instead of the game.

## The Purpose Of Architecture

Architecture exists to preserve the ability to change the game.

During early development, every feature seems isolated. Later, everything connects:

- Player input affects animation, audio, camera, combat, UI, tutorial prompts, save data, and analytics.
- Dialogue affects quests, inventory, relationship values, cutscenes, localization, voiceover, and scene flow.
- Save data affects every system with long-lived state.
- UI reads gameplay state but should not own gameplay rules.
- Audio reacts to game events but should not control game events.

Without architecture, these relationships grow through direct references. One script calls another, then another, and soon the project becomes fragile. The game still runs, but every change feels dangerous.

Good architecture makes relationships visible.

## The Senior Engineer's Default Questions

Before writing code, ask:

1. What player-facing behavior are we trying to create?
2. Which system owns the rule?
3. Which systems need to know something happened?
4. Is this data authored by designers, produced at runtime, or persisted in saves?
5. Does this need to run every frame?
6. What can change later?
7. What must never depend on what?
8. Can this be tested without a full scene?
9. What would make this painful in three months?
10. What is the simplest structure that protects us from that pain?

The answer is not always "add more systems." Sometimes the right answer is a single component. Sometimes it is a service, an event, a state machine, a ScriptableObject, or a small domain model that does not inherit from `MonoBehaviour`.

## Gameplay First, Code Second

The code serves the game. A beautiful architecture that slows iteration on combat feel, puzzle tuning, animation timing, or narrative pacing is bad architecture.

Unity projects need two kinds of flexibility:

- Engineering flexibility: the code can change without breaking unrelated systems.
- Creative flexibility: designers and artists can tune content without waiting for code edits.

ScriptableObjects, prefabs, custom inspectors, debug tools, and data-driven workflows matter because they protect creative iteration.

## Prefer Explicit Ownership

Every system should have a clear owner.

Bad ownership:

```text
GameManager handles player health, quest progress, UI state, scene transitions, enemy spawning, audio, and saving.
```

Better ownership:

```text
HealthComponent owns current health.
QuestService owns quest state.
HUDPresenter displays health.
SceneFlowService coordinates scene transitions.
SpawnService handles spawn requests.
AudioService reacts to audio events.
SaveService serializes registered state.
```

The point is not to create many classes for style. The point is to prevent one class from becoming the reason every feature conflicts with every other feature.

## Prefer Composition Over Inheritance

Inheritance can be useful for stable type relationships, but games change too quickly for deep inheritance trees.

Avoid:

```text
Enemy
  MeleeEnemy
    FireMeleeEnemy
      EliteFireMeleeEnemy
```

Prefer:

```text
EnemyActor
  HealthComponent
  MovementComponent
  AttackStrategy
  FactionComponent
  LootDropComponent
  EnemyDefinition
```

Composition lets you build behavior from replaceable pieces. It also works naturally with Unity's component model.

## Build For Debuggability

Professional code is observable. It should be possible to answer:

- What state is this entity in?
- Which event fired?
- Which system consumed it?
- Why did this save value change?
- Why did this AI choose that action?
- Which scene owns this object?
- Which service created this object?

Add debug panels, logs with categories, gizmos, validation methods, and editor tools where they reduce confusion.

## The Rule Of Boring Code

The best production code is often boring. It has clear names, small responsibilities, predictable dependencies, and few surprises.

Avoid cleverness unless it removes real complexity. A junior developer, designer-programmer, or future version of yourself should be able to follow the code under pressure.

## Engineering Values

Use these values to judge every technical decision:

- Clarity over cleverness.
- Cohesion over convenience.
- Explicit dependencies over hidden globals.
- Measured optimization over guesswork.
- Data-driven tuning over hardcoded values.
- Small stable interfaces over large flexible promises.
- Incremental improvement over rewrite fantasies.
- Shipping the game over worshipping architecture.

The goal is not perfect code. The goal is a project that can keep moving without collapsing under its own decisions.

