# 01 - Software Architecture

Unity architecture is software architecture under game-development pressure. It needs all the normal engineering values: cohesion, separation of concerns, dependency control, naming, testing, and maintainability. It also needs Unity-specific pragmatism: scenes, prefabs, serialization, `MonoBehaviour` lifecycle, play mode iteration, asset workflows, and frame-budget constraints.

## SOLID, Translated For Unity

### Single Responsibility

A class should have one reason to change.

Bad:

```text
PlayerController moves the player, handles health, opens UI, saves data, plays audio, and updates quests.
```

Better:

```text
PlayerMovement handles movement.
Health handles health rules.
PlayerInteractor handles interaction attempts.
HUDPresenter displays state.
SaveService persists state.
AudioService plays reactions.
```

### Open/Closed

Systems should be extendable without editing central logic every time.

Example: an interaction system should not have a giant `switch` for every object type. Prefer an `IInteractable` contract or command object.

### Liskov Substitution

Subclasses should behave like their parent promises. In games, this is often a warning against deep inheritance. If your `FlyingEnemy` breaks assumptions made by `Enemy`, composition may be better.

### Interface Segregation

Prefer small interfaces:

```csharp
public interface IDamageable
{
    void ApplyDamage(DamageRequest request);
}

public interface ISaveParticipant
{
    string SaveKey { get; }
    object CaptureState();
    void RestoreState(object state);
}
```

Avoid "god interfaces" such as `IGameSystem` with twenty methods.

### Dependency Inversion

High-level rules should not depend directly on low-level details.

Example: a quest rule should not know how UI toasts are displayed. It can emit a quest event. UI presentation can subscribe.

## Clean Architecture, Adapted

Classic Clean Architecture separates business rules from frameworks. Unity is the framework. You cannot remove Unity from a Unity game, but you can prevent every rule from being trapped inside scene objects.

Practical layers:

```text
Domain
  Pure game rules and state models.

Application
  Use cases and services that coordinate rules.

Unity Adapters
  MonoBehaviours, ScriptableObjects, scene bindings, input adapters.

Presentation
  UI, audio, animation, camera, VFX.

Infrastructure
  file IO, Addressables, platform SDKs, network transport.
```

Small games may collapse some layers. Large games should protect them.

## Feature-First Organization

Organize by feature when the project grows:

```text
Gameplay/
  Dialogue/
  Inventory/
  Evidence/
  Combat/
  AI/
```

Feature-first organization keeps related code together. A dialogue programmer should not need to hunt through `Managers`, `Data`, `UI`, `Events`, and `Scripts` folders for every change.

Shared foundations can live in:

```text
Core/
Shared/
Infrastructure/
```

## Architecture Smells

Watch for:

- One manager importing every gameplay namespace.
- UI directly mutating gameplay state.
- Save system reaching into random scene objects by name.
- Frequent `FindObjectOfType` or scene searches in gameplay code.
- Singletons used because dependency ownership is unclear.
- Prefabs with required fields that are only discovered at runtime.
- Circular assembly references.
- Data copied into many prefabs instead of referenced from shared assets.
- Every feature requiring changes to `GameManager`.

## The Minimum Professional Standard

For each feature, define:

- Owner.
- Public contract.
- Authored data.
- Runtime state.
- Events.
- Save behavior.
- Test strategy.
- Debug visibility.

If the feature has those, it has a chance to survive production.

