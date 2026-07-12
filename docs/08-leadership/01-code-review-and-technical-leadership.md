# 01 - Code Review And Technical Leadership

Technical leadership is not about sounding strict. It is about protecting the game and the team.

## Code Review Priorities

Review in this order:

1. Correctness.
2. Player-facing behavior.
3. Architecture and dependencies.
4. Save/load and persistence.
5. Performance risk.
6. Test coverage.
7. Debuggability.
8. Naming and readability.
9. Style.

Do not start with formatting if the architecture is wrong.

## Review Questions

- Does this solve the actual requirement?
- Which system owns the new behavior?
- Did this add hidden dependencies?
- Is UI mutating gameplay state?
- Is gameplay directly controlling presentation?
- Does save/load still work?
- Does this create per-frame work?
- Does this allocate in hot paths?
- Can invalid content break this?
- Is there a simpler design?
- Is the code understandable by another developer?

## Feedback Style

Good review feedback is specific:

```text
The quest service now calls the HUD directly. That creates a gameplay-to-UI dependency. Please emit QuestCompleted and let HUDPresenter react.
```

Weak feedback is vague:

```text
This feels messy.
```

Be kind, but be precise.

## When To Refactor

Refactor when:

- A feature is blocked by old structure.
- A class has multiple unrelated responsibilities.
- A dependency direction is wrong.
- Bugs repeatedly appear in the same area.
- Tests are impossible because logic is trapped in scene objects.
- The team cannot explain how a system works.

Do not refactor because the code is not aesthetically perfect. Refactor to reduce real risk.

## Technical Debt

Debt is not automatically bad. Temporary shortcuts are often correct if they are visible and intentional.

Good debt note:

```text
Temporary direct call from DialogueTrigger to SceneFlowService for demo.
Replace with dialogue consequences before vertical slice.
Owner: gameplay.
Deadline: July milestone.
```

Bad debt:

```text
Nobody knows why this manager controls everything.
```

## Leadership Rule

A technical lead's job is to keep the team moving without letting the project become unchangeable.

That requires judgment: sometimes saying "ship it," sometimes saying "stop and fix the boundary," and often saying "make the simple version first, but leave a clean path forward."

