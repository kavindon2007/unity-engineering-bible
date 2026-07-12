# 03 - Scene Bootstrap And Lifetime

Many Unity projects become messy because object lifetime is unclear. Some objects live in scenes, some survive between scenes, some are created by prefabs, some are loaded asynchronously, and some are hidden singletons.

A professional project defines lifetime deliberately.

## Lifetime Categories

### Application Lifetime

Exists from boot until quit.

Examples:

- Save service.
- Settings service.
- Audio service.
- Scene flow service.
- Localization service.
- Addressable loader.

### Session Lifetime

Exists during a game session or loaded profile.

Examples:

- Current save slot.
- Player progress.
- Quest state.
- Inventory state.
- Runtime world state.

### Scene Lifetime

Exists only while a scene is loaded.

Examples:

- Level interactables.
- Scene cameras.
- Local enemy spawners.
- Level-specific triggers.

### Entity Lifetime

Exists while a spawned entity exists.

Examples:

- Enemy actor.
- Projectile.
- Dropped item.
- Temporary VFX.

## Boot Scene Pattern

A robust boot flow:

```text
Boot scene loads
-> Project configuration is validated
-> Application services are created
-> Save/profile is selected or created
-> Main menu or first gameplay scene is loaded
-> Scene bindings register scene objects
```

Keep `Boot` small. It should initialize the game, not contain game content.

## Installers And Registries

Use an installer or composition root to wire dependencies:

```text
GameInstaller
  creates EventBus
  creates SaveService
  creates SceneFlowService
  creates AudioService
  registers services
```

This can be done manually, with a small service registry, or through a dependency injection framework. The important part is that creation is intentional and visible.

## Avoid Hidden Creation

Avoid every service doing this:

```csharp
public static SomeService Instance
{
    get
    {
        if (_instance == null)
            _instance = new SomeService();
        return _instance;
    }
}
```

Hidden creation makes test setup, shutdown, save loading, and play mode reload behavior harder to reason about.

## Scene Registration

Scene objects can register with services when enabled:

```text
EvidencePickup.OnEnable -> EvidenceRegistry.Register(this)
EvidencePickup.OnDisable -> EvidenceRegistry.Unregister(this)
```

Use this for scene-local objects. Do not use it to hide global dependencies.

## DontDestroyOnLoad

`DontDestroyOnLoad` is useful but dangerous.

Rules:

- Use it for a small number of application-lifetime roots.
- Avoid duplicate roots after returning to boot.
- Ensure teardown works in tests and play mode.
- Do not hide gameplay state inside persistent scene objects without save ownership.

## Lifetime Review Questions

- Who creates this object?
- Who destroys it?
- Is it scene-bound or application-wide?
- Can duplicate instances exist?
- Does it survive save/load?
- Does it need to unsubscribe from events?
- What happens when the scene reloads?

Most Unity bugs are lifetime bugs wearing different costumes.

