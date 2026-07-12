# 01 - Pattern Catalog

Patterns are named solutions to recurring problems. They are useful because they let engineers discuss design quickly. They are dangerous when used as decoration.

Use patterns to reduce complexity, not to signal sophistication.

## State

Use when an object has modes with different behavior.

Good examples:

- Player locomotion: grounded, airborne, climbing, stunned.
- Enemy AI: patrol, investigate, chase, attack, flee.
- Game flow: boot, menu, loading, gameplay, paused, game over.

Avoid when a simple boolean is enough.

## Strategy

Use when an algorithm or behavior needs to be swapped.

Examples:

- Different attack behaviors.
- Different movement behaviors.
- Different scoring rules.
- Different dialogue condition evaluators.

In Unity, strategies can be plain C# classes or ScriptableObjects if designers need to author them.

## Factory

Use when object creation has rules:

- Spawn different enemy prefabs based on difficulty.
- Create inventory item instances from definitions.
- Build ability runtime objects from ScriptableObject definitions.

Avoid factories that simply wrap `new` without adding clarity.

## Command

Use for actions that can be queued, replayed, undone, delayed, or logged.

Examples:

- Input actions.
- Tactical game orders.
- Dialogue choices.
- Editor tooling.
- Turn-based game moves.

Commands are especially useful in games with undo, replay, deterministic simulation, or networking.

## Observer

Use when many systems need to react to a change without the source knowing them.

Examples:

- Health changed.
- Quest completed.
- Item collected.
- Evidence discovered.
- Player died.

Unity has several observer-like tools: C# events, UnityEvents, ScriptableObject event channels, reactive libraries, and custom event buses. Choose the simplest one that fits.

## Event Queue

Use when events should be collected and processed later or in order.

Examples:

- Combat logs.
- Audio requests.
- UI notifications.
- Network messages.
- Turn resolution.

An event queue can prevent deep call chains and make debugging easier.

## Object Pool

Use when objects are created and destroyed frequently.

Examples:

- Projectiles.
- Hit effects.
- Floating damage text.
- Particles.
- Temporary enemies in wave games.

Pooling is not automatically better. It improves performance when allocation and destruction are real problems. It adds lifetime complexity, so profile first or use it where the need is obvious.

## Component

Unity itself is component-based. Use components to compose entities from behavior pieces:

```text
Enemy
  Health
  VisionSensor
  PatrolMovement
  AttackController
  LootDropper
```

Avoid components that secretly depend on a long list of siblings. If components require each other, document and validate that dependency.

## Service Locator

Use carefully.

A service locator can simplify access to global services, but it can also hide dependencies.

Acceptable:

```text
Scene installer registers IAudioService.
UI presenter asks for IAudioService during construction.
```

Risky:

```text
Any script anywhere calls Services.Get<Anything>() whenever convenient.
```

Prefer constructor injection or explicit serialized references when practical.

## Dependency Injection

Use when object graphs become large, tests matter, or services need clean lifetime management.

DI can be manual or framework-based. The point is not the tool. The point is explicit dependencies.

## Dirty Flag

Use when expensive derived data only needs recalculation after changes.

Examples:

- Path cache.
- Quest availability list.
- UI layout state.
- Fog-of-war mesh.

## Spatial Partition

Use when searching many objects by position.

Examples:

- Nearby interactables.
- AI perception.
- Projectile collision broad phase.
- Open-world spawn queries.

Unity physics queries can serve this role for many projects. Custom grids or quadtrees are useful when you outgrow built-in tools.

## Pattern Selection Rule

For any pattern, write one sentence:

```text
We are using [pattern] because [specific pain] would otherwise cause [specific risk].
```

If you cannot write that sentence, do not use the pattern yet.

