# 02 - Requirements And System Thinking

Professional architecture begins before code. It begins by translating a game idea into systems, responsibilities, data, events, and risks.

## Start With Player Verbs

A game is easier to architect when you identify what the player actually does.

Examples:

- Move.
- Inspect.
- Talk.
- Fight.
- Hide.
- Collect.
- Combine.
- Choose.
- Accuse.
- Craft.
- Build.
- Trade.
- Upgrade.

Each verb implies systems. "Inspect" might require interaction detection, camera focus, UI prompts, evidence records, audio cues, and save data. "Talk" might require dialogue graphs, localization, portraits, voiceover, quest conditions, and relationship state.

Do not start with managers. Start with verbs.

## Discover Systems

For each feature, ask:

```text
What owns the rules?
What owns the data?
What displays the result?
What persists the state?
What reacts to the event?
What must be editable by designers?
What must be fast?
What must be deterministic?
```

Then classify the system:

- Core: game-wide lifecycle, save, scene flow, service registry, event bus.
- Domain: rules of the game world, such as quests, combat, dialogue, inventory.
- Presentation: UI, camera, animation, audio feedback, visual effects.
- Infrastructure: file IO, platform services, addressable loading, analytics, network transport.
- Authoring: ScriptableObjects, editor tools, validation, content pipelines.

This classification helps prevent dependency chaos.

## Define Inputs And Outputs

Every system should be describable as:

```text
Input -> Rule -> Output
```

Example:

```text
Player presses interact
-> InteractionService selects best nearby interactable
-> Interactable receives interaction command
-> EvidenceService records discovered clue
-> UI and Audio react to EvidenceDiscovered event
```

This is better than:

```text
PlayerController calls EvidenceUI, AudioManager, QuestManager, JournalManager, SaveManager, and DialogueManager.
```

The first version has a flow. The second version has a web.

## Separate Facts From Effects

A fact is something true in the game state:

- The player has clue A.
- The door is unlocked.
- NPC Mira is suspicious.
- The current quest stage is 3.

An effect is something presented to the player:

- Play a sound.
- Show a toast.
- Shake the camera.
- Animate the notebook icon.

Systems that own facts should not directly own effects. They should expose state or emit events. Presentation systems can react.

## Identify Volatile Areas

Some parts of a game change often:

- Balance values.
- Dialogue text.
- UI layout.
- Animation timing.
- Encounter composition.
- Quest conditions.
- Level object references.

Put volatile data in designer-friendly assets or config where possible. Keep volatile logic behind small interfaces.

## Identify Stable Rules

Some rules are central and should be protected:

- Save data format.
- Inventory item identity.
- Quest state model.
- Network authority model.
- Combat damage calculation.
- Scene transition contract.

Stable rules deserve tests, documentation, and careful review.

## Requirement Breakdown Template

Use this format before implementing any medium or large feature:

```text
Feature:

Player-facing goal:

Player verbs:

Systems involved:

Owner system:

Runtime data:

Authored data:

Saved data:

Events emitted:

Events consumed:

UI/presentation reactions:

Performance concerns:

Testing strategy:

Risks:

Non-goals:
```

## Stop Conditions

Do not begin implementation until you can answer:

- Which system owns the behavior?
- Which data must be authored?
- Which data must be saved?
- Which systems communicate directly?
- Which systems communicate through events?
- What is intentionally out of scope?

This does not slow development. It prevents wandering.

