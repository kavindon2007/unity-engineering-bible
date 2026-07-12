# 02 - Event-Driven Architecture

Event-driven architecture is one of the most useful tools in Unity, but it must be designed carefully. Events can reduce coupling, or they can create invisible chaos.

## What Events Are For

Events are best for facts:

- Item collected.
- Door unlocked.
- Quest completed.
- Health changed.
- Evidence discovered.
- Scene loaded.
- Player died.

Events should usually describe something that already happened, not ask whether something is allowed.

Use commands for requests:

```text
RequestOpenDoor
RequestStartDialogue
RequestSaveGame
```

Use events for facts:

```text
DoorOpened
DialogueStarted
GameSaved
```

## Good Event Flow

```text
PlayerInteractor
  calls IInteractable.Interact()

EvidencePickup
  calls EvidenceService.Discover(evidenceId)

EvidenceService
  updates evidence state
  emits EvidenceDiscovered

JournalPresenter
  listens and updates notebook UI

AudioService
  listens and plays discovery sound

QuestService
  listens and advances relevant quest condition
```

The pickup does not know about the journal, audio, quest UI, or tutorial. That is the value.

## Event Types

Prefer strongly typed events:

```csharp
public readonly struct EvidenceDiscovered
{
    public EvidenceDiscovered(string evidenceId)
    {
        EvidenceId = evidenceId;
    }

    public string EvidenceId { get; }
}
```

Avoid string-only event names for gameplay-critical logic.

## Event Bus Rules

If you use a central event bus:

- Events must be typed.
- Subscriptions must be removed.
- Event order must not be assumed unless documented.
- Events should be small immutable payloads.
- The bus should support debug tracing in development.
- Do not use the bus to avoid all direct dependencies.

## When Not To Use Events

Avoid events when:

- A return value is required immediately.
- There is one clear owner and one clear target.
- The call is part of a local algorithm.
- Event order is critical and hard to control.
- The event would hide important business rules.

Example:

```text
DamageCalculator should return damage directly.
It should not emit DamageCalculationRequested and hope someone answers.
```

## Debugging Events

Add development tools:

- Event log window.
- Recent event list.
- Listener count.
- Warning for events with no listeners when listeners are expected.
- Warning for duplicate subscriptions.
- Source context for emitted events.

Events are powerful only when visible.

## Common Mistakes

- Making every method an event.
- Using events for commands.
- Creating global event strings.
- Forgetting unsubscribe.
- Letting UI events mutate domain state directly.
- Emitting events before state is actually updated.
- Depending on listener execution order.

## Professional Rule

Events should make system relationships looser, not less understandable.

