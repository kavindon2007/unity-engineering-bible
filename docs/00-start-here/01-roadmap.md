# 01 - Roadmap

This handbook is built as a sequence of separate Markdown chapters so it can grow like a real technical book.

## Phase 1 - Foundations

The first phase defines the engineering mindset:

- How senior engineers analyze requirements.
- How to decompose a game into systems.
- How to identify responsibilities, dependencies, and risk.
- How to avoid overengineering while still planning for growth.

Deliverables:

- Engineering philosophy.
- Requirement analysis method.
- System discovery checklist.
- Early architecture review checklist.

## Phase 2 - Architecture

The second phase defines the software structure:

- Clean Architecture ideas adapted to Unity.
- SOLID principles in gameplay code.
- Boundaries between domain, presentation, infrastructure, and Unity adapters.
- Assembly definitions and dependency direction.
- Architecture decision records.

Deliverables:

- Layering guide.
- Dependency rules.
- ADR template.
- System design template.

## Phase 3 - Unity Architecture

The third phase translates architecture into actual Unity project structure:

- Folder hierarchy.
- Scene loading and bootstrap flow.
- Services and managers.
- ScriptableObjects.
- Prefabs.
- Addressables.
- Input.
- UI.
- Save data.
- Editor tooling.

Deliverables:

- Recommended folder tree.
- Bootstrap pattern.
- Data authoring pattern.
- Scene lifetime model.

## Phase 4 - Patterns

The fourth phase teaches practical patterns used in professional game code:

- State.
- Strategy.
- Factory.
- Command.
- Observer.
- Event queue.
- Object pool.
- Component.
- Service locator.
- Dependency injection.
- Finite state machines.
- Behavior trees.
- Blackboard data.

Deliverables:

- Pattern catalog.
- "Use / avoid / tradeoff" notes.
- Unity examples.

## Phase 5 - Gameplay Systems

The fifth phase applies the architecture to real game systems:

- Player.
- AI.
- Interaction.
- Combat.
- Dialogue.
- Inventory.
- Quests.
- Evidence.
- Journal.
- UI.
- Camera.
- Audio.
- Save/load.

Deliverables:

- Gameplay system blueprint.
- Example architecture for a detective/noir game.
- Event list.
- Save model.

## Phase 6 - Performance And Production

The sixth phase prepares the project for real development:

- Profiling.
- Memory and garbage collection.
- Object pooling.
- Reducing per-frame work.
- Build pipeline.
- Testing.
- Git workflow.
- Code review.
- Technical leadership.

Deliverables:

- Performance checklist.
- Team workflow guide.
- Review checklist.
- Release-readiness checklist.

## Phase 7 - Master AI System Prompt

The final phase compresses the handbook into a reusable prompt for AI coding agents.

The prompt tells an agent how to:

- Analyze requirements before coding.
- Design systems and boundaries.
- Reject weak architecture.
- Write maintainable Unity C#.
- Produce diagrams and file structure.
- Implement incrementally.
- Review its own work.

The prompt is stored in:

```text
docs/09-ai-system-prompt/99-master-ai-system-prompt.md
```

