# 01 - Performance Engineering

Performance work starts with measurement. Guessing is how teams waste weeks optimizing code that does not matter while the real bottleneck stays untouched.

## Performance Principles

- Profile before major optimization.
- Avoid unnecessary per-frame work.
- Cache stable references.
- Pool objects with frequent creation/destruction.
- Reduce allocations in hot paths.
- Be careful with logging in builds.
- Load assets intentionally.
- Use appropriate data structures.
- Measure on target hardware.

## Unity Frame Budget

At 60 FPS, a frame has about 16.67 ms. At 30 FPS, about 33.33 ms. That budget includes gameplay code, physics, animation, rendering, UI, audio, garbage collection, and platform overhead.

A feature that is fine in an empty scene may fail in a real level.

## Update Discipline

`Update` is convenient but easy to overuse.

Ask:

- Does this need to run every frame?
- Can it run when state changes?
- Can it run every few frames?
- Can it be event-driven?
- Can a manager update only active subscribers?

For large projects, a custom update manager can reduce thousands of empty or conditional Unity callbacks.

## Allocation Discipline

Garbage collection spikes can cause visible hitches.

Watch for allocations from:

- Repeated string creation.
- LINQ in hot paths.
- Boxing.
- Allocating collections every frame.
- Creating lambdas in repeated code.
- Instantiate/Destroy loops.
- Logging in hot paths.

Do not ban every modern C# feature everywhere. Ban allocations in hot paths where they matter.

## Object Pooling

Use pooling for:

- Bullets.
- Hit VFX.
- Floating text.
- Temporary UI rows.
- Spawn-heavy enemies.

Pool rules:

- Reset state fully when returned.
- Cancel coroutines/timers.
- Unsubscribe events.
- Disable physics or collisions when inactive.
- Avoid stale references.
- Cap pool size when needed.

Pooling solves allocation churn but creates lifetime risk.

## ScriptableObject Performance Benefits

Shared static data in ScriptableObjects can reduce duplicated prefab data. This matters when many instances reference the same values.

Example:

```text
1,000 enemies referencing one EnemyDefinition asset
```

is usually better than:

```text
1,000 enemies each copying the same stats into MonoBehaviour fields
```

## Rendering And Asset Costs

Architecture is not only C#.

Track:

- Sprite atlas usage.
- Texture sizes.
- Material count.
- Overdraw.
- Canvas rebuilds.
- Particle counts.
- Animation complexity.
- Addressable memory lifetime.
- Scene load spikes.

For 2D games, UI canvas rebuilds and sprite overdraw can matter as much as gameplay code.

## Performance Review Checklist

- Have we profiled on target hardware?
- Are there unnecessary `Update` methods?
- Are references cached in hot paths?
- Are frequently spawned objects pooled?
- Are logs stripped or gated in builds?
- Are strings hashed or cached where Unity APIs support IDs?
- Are save operations batched or delayed?
- Are UI rebuilds controlled?
- Are Addressables released correctly?
- Are content budgets defined?

Performance engineering is not panic at the end. It is attention throughout development.

