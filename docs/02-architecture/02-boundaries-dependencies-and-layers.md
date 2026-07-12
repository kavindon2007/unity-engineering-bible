# 02 - Boundaries, Dependencies, And Layers

Boundaries are the most important part of architecture. A boundary says: this system owns this responsibility, and other systems must interact through a controlled contract.

## Dependency Direction

Dependencies should usually point inward toward stable rules and outward toward replaceable details.

Recommended direction:

```text
Presentation -> Application -> Domain
Unity Adapters -> Application -> Domain
Infrastructure -> Application/Domain contracts
```

Avoid:

```text
Domain -> UI
Domain -> Scene objects
Domain -> AudioSource
Domain -> Addressables
Domain -> Save file path
```

The domain can define what happened. Presentation decides how it looks or sounds.

## Practical Unity Layers

### Domain

Plain C# where possible.

Examples:

- `InventoryModel`.
- `QuestState`.
- `DamageCalculator`.
- `DialogueConditionEvaluator`.
- `EvidenceRecord`.

Domain code should be easy to test without loading a Unity scene.

### Application

Coordinates use cases.

Examples:

- `InventoryService`.
- `QuestService`.
- `DialogueService`.
- `SaveCoordinator`.
- `SceneFlowService`.

Application services can depend on interfaces for storage, events, and time.

### Unity Adapters

Bridge Unity objects to application logic.

Examples:

- `PlayerInputAdapter`.
- `InteractableView`.
- `DialogueTrigger`.
- `SceneInstaller`.
- `ScriptableObjectQuestDatabase`.

Adapters are allowed to know about Unity lifecycle. They should keep that knowledge from spreading.

### Presentation

Displays and performs feedback.

Examples:

- `HUDPresenter`.
- `DialoguePanel`.
- `CameraShakeController`.
- `AudioEventListener`.
- `QuestToastView`.

Presentation observes state and events. It should not own core rules.

### Infrastructure

External or low-level mechanics.

Examples:

- JSON save repository.
- Addressables loading.
- Steam achievements.
- Analytics.
- Cloud save.
- Network transport.

Infrastructure should be replaceable behind interfaces.

## Direct Calls Versus Events

Use direct calls when:

- The caller owns the callee.
- A command has one clear target.
- The relationship is stable.
- The result is needed immediately.

Use events when:

- Multiple systems react.
- The sender should not know the listeners.
- The reaction is presentation or side-effect oriented.
- The event represents a fact that happened.

Example:

```text
PlayerInteractor -> IInteractable.Interact()
EvidenceService -> EvidenceDiscovered event
HUD, Audio, Journal, Tutorial listen independently
```

## Assembly Definitions

Use Unity assembly definitions when the codebase grows. They help enforce dependency boundaries and reduce recompilation cost.

Example assembly layout:

```text
Game.Domain
Game.Application
Game.UnityAdapters
Game.Presentation
Game.Infrastructure
Game.Tests
```

Rules:

- `Game.Domain` references no Unity presentation assemblies.
- `Game.Application` references `Game.Domain`.
- `Game.Presentation` references application contracts.
- `Game.Infrastructure` implements application contracts.
- Tests reference the assemblies they validate.

Do not add assembly definitions on day one just to look professional. Add them when boundaries matter or compile times become painful.

## Boundary Review Questions

Ask:

- Can this system be removed without rewriting unrelated systems?
- Does this system know more than it should?
- Is this dependency stable or accidental?
- Can I test the rule without a scene?
- Does UI control gameplay or display gameplay?
- Does save logic understand state models or crawl scene hierarchy?
- Is there a circular dependency hidden behind a singleton?

Architecture is dependency management with consequences.

