# 01 - Team Production Standards

Production standards protect the team from avoidable confusion. They do not need to be heavy, but they need to be consistent.

## Git Workflow

For small teams:

```text
main
  stable, playable, reviewed

feature/*
  one feature or fix

bugfix/*
  targeted bug fix
```

Rules:

- Keep `main` playable.
- Commit small coherent changes.
- Write meaningful commit messages.
- Do not mix refactors with feature work unless necessary.
- Review risky changes before merging.

## Branch Naming

Examples:

```text
feature/dialogue-conditions
feature/evidence-journal
bugfix/save-slot-load-order
refactor/inventory-service-boundary
```

## Definition Of Done

A feature is not done when it works once in the editor.

Done means:

- Code compiles.
- Feature works in intended scenes.
- Edge cases are handled.
- Authored data is validated.
- Required UI/audio feedback exists.
- Save/load behavior is defined.
- Tests exist where practical.
- Debug visibility exists for complex state.
- No obvious performance issue was introduced.
- The feature can be explained to another teammate.

## Testing Strategy

Use different test levels:

- Unit tests for pure C# rules.
- Edit mode tests for data validation and services.
- Play mode tests for Unity lifecycle behavior.
- Manual test checklists for feel-heavy features.

Good candidates for automated tests:

- Damage calculation.
- Inventory stacking.
- Quest objective progression.
- Dialogue condition evaluation.
- Save serialization and migration.
- ID uniqueness.

Poor candidates for pure automation:

- Game feel.
- Visual polish.
- Audio timing.
- Subjective pacing.

Those need human review.

## Code Style

Follow consistent C# naming:

- PascalCase for public types, methods, and properties.
- camelCase for local variables and parameters.
- `_camelCase` for private fields if the team chooses that style.
- Clear names over abbreviations.

Unity serialized private fields:

```csharp
[SerializeField] private float moveSpeed = 5f;
```

Keep methods short enough to understand. Split code when a method mixes unrelated responsibilities.

## Documentation

Document decisions, not obvious syntax.

Good comment:

```csharp
// The quest state is updated before the event so listeners always read the new value.
```

Bad comment:

```csharp
// Increment i by one.
```

Use ADRs for major decisions.

## Build Discipline

Before milestones:

- Run tests.
- Build target platform.
- Smoke test start-to-gameplay flow.
- Test save/load.
- Test scene transitions.
- Test resolution/UI scaling.
- Check logs.
- Profile representative scenes.

The editor is not the shipped game.

