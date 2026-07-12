# 03 - Dependency Injection

Dependency injection means an object receives the things it needs instead of creating or finding them secretly.

It is not only a framework. It is an architectural habit.

## The Problem

Hidden dependencies make code hard to test and reason about:

```csharp
public class QuestService
{
    public void CompleteQuest(string questId)
    {
        AudioManager.Instance.Play("quest_complete");
        UIManager.Instance.ShowToast("Quest Complete");
        SaveManager.Instance.Save();
    }
}
```

This class looks simple, but it is tied to audio, UI, and saving. It is difficult to test. It also owns too much presentation behavior.

## A Better Shape

```csharp
public class QuestService
{
    private readonly IQuestRepository _repository;
    private readonly IEventPublisher _events;

    public QuestService(IQuestRepository repository, IEventPublisher events)
    {
        _repository = repository;
        _events = events;
    }

    public void CompleteQuest(string questId)
    {
        _repository.MarkComplete(questId);
        _events.Publish(new QuestCompleted(questId));
    }
}
```

Now audio, UI, and saving can react outside the quest rule.

## Injection Styles

### Constructor Injection

Best for plain C# services and domain/application code.

### Serialized Field Injection

Useful for Unity scene and prefab references.

```csharp
[SerializeField] private DialogueDefinition dialogue;
```

Good for authored references. Not ideal for global services.

### Method Injection

Useful when a dependency is needed only for one operation.

### Installer Injection

Useful when a composition root wires scene objects and services.

## Manual DI

Manual DI is often enough:

```csharp
var eventBus = new EventBus();
var questRepository = new QuestRepository(database);
var questService = new QuestService(questRepository, eventBus);
```

This is clear, debuggable, and framework-free.

## Framework DI

Frameworks such as Zenject/Extenject can help large Unity projects. They provide installers, binding rules, scopes, factories, and lifecycle support.

Use a framework when:

- The project has many services.
- Tests need dependency swapping.
- Object graphs are hard to wire manually.
- The team understands the framework.

Avoid a framework when:

- The project is small.
- The team is new to DI.
- The framework becomes more complex than the game.

## Service Locator Versus DI

A service locator asks for dependencies from inside the class. DI gives dependencies from outside.

DI is more explicit. Service locator is sometimes convenient for Unity adapters, but should be constrained.

## Unity-Specific Guidance

- Keep pure rules in plain C# where possible.
- Let MonoBehaviours act as adapters, presenters, or entity components.
- Use installers/composition roots for services.
- Avoid calling global service locators from domain models.
- Prefer serialized references for authored scene/prefab dependencies.
- Prefer constructor injection for testable services.

## DI Review Questions

- Can I see this class's dependencies from its constructor or serialized fields?
- Does this class create things it should only use?
- Can I replace this dependency in a test?
- Does this dependency point in the correct architectural direction?
- Is the DI setup simpler than the problem it solves?

Dependency injection is not about ceremony. It is about honesty.

