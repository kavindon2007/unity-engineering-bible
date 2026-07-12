# Architecture Review Checklist

Use this checklist before implementing a medium or large Unity feature.

## Requirement Clarity

- The player-facing behavior is defined.
- The main player verbs are listed.
- Non-goals are listed.
- Edge cases are identified.

## Ownership

- One system owns the core rule.
- Runtime state has a clear owner.
- Authored data has a clear owner.
- Presentation does not own gameplay rules.

## Dependencies

- Dependency direction is intentional.
- No circular dependencies are introduced.
- Domain logic does not depend on UI, audio, or scene objects.
- Infrastructure is behind interfaces where useful.
- Global access is limited and justified.

## Data

- ScriptableObject definitions are separated from runtime state.
- Stable IDs exist for saved or referenced data.
- Duplicate IDs can be detected.
- Invalid content can be validated before runtime.

## Events

- Events describe facts, not vague requests.
- Event payloads are typed.
- Listeners can unsubscribe safely.
- Event order is not assumed unless documented.
- Debug tracing exists for complex event flows.

## Save/Load

- Saved data is identified.
- Save keys are stable.
- Scene state ownership is clear.
- Migration risk is considered.

## Performance

- Per-frame work is justified.
- Hot paths avoid unnecessary allocation.
- Frequent spawn/despawn objects are considered for pooling.
- Target hardware risk is identified.

## Testing

- Pure rules can be unit tested.
- Unity lifecycle behavior has play/edit mode coverage where practical.
- Manual test cases are listed for subjective behavior.

## Final Decision

Accept only if:

- The design is understandable.
- The feature can be changed later.
- The complexity is justified by the risk.
- The team can implement it within the current timeline.

