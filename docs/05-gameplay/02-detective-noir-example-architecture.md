# 02 - Detective Noir Example Architecture

This chapter shows how the handbook could apply to a 2D detective/noir Unity game with exploration, dialogue, evidence, puzzles, inventory, and branching accusations.

## Player Verbs

Core verbs:

- Move.
- Inspect.
- Talk.
- Collect.
- Combine.
- Deduce.
- Accuse.
- Record.
- Revisit.

These verbs imply the main systems.

## Major Systems

```text
Input System
Player Movement
Interaction System
Dialogue System
Evidence System
Inventory System
Journal System
Quest/Case System
Puzzle System
Scene Flow System
Save System
Audio System
Camera System
UI Presentation
```

## Evidence Architecture

Evidence is central, so it deserves clear ownership.

```text
EvidenceDefinition
  stableId
  titleKey
  descriptionKey
  icon
  tags
  relatedCharacters
  relatedLocations

EvidenceRecord
  evidenceId
  discovered
  discoveryScene
  discoveryTime
  notes

EvidenceService
  Discover(id)
  HasEvidence(id)
  GetDiscoveredEvidence()
```

Events:

```text
EvidenceDiscovered
EvidenceUpdated
EvidenceLinked
```

The evidence pickup in the scene should not open the journal, play music, update quest progress, and save the game directly. It should tell the EvidenceService that evidence was discovered. Other systems react.

## Dialogue Architecture

Dialogue should support conditions:

```text
Can show line if:
  player has evidence
  quest stage is active
  NPC trust is above threshold
  previous choice was selected
```

Dialogue consequences:

```text
GrantEvidence
StartQuest
SetCaseFlag
AddInventoryItem
ChangeRelationship
TriggerSceneEvent
```

Keep consequences explicit. Avoid arbitrary code references inside dialogue assets unless the team has strong tooling.

## Case/Quest Architecture

For detective games, "quest" can become "case."

```text
CaseDefinition
  caseId
  title
  objectives
  suspect list
  required evidence
  optional evidence
  valid accusation conditions

CaseState
  active
  completedObjectives
  discoveredEvidenceIds
  accusationState
```

The CaseService listens to facts:

```text
EvidenceDiscovered
DialogueChoiceSelected
LocationEntered
PuzzleSolved
```

Then emits:

```text
CaseStarted
ObjectiveCompleted
DeductionUnlocked
CaseSolved
```

## Puzzle Architecture

Puzzle systems should be local where possible.

```text
PuzzleController
  owns puzzle state
  validates solution
  emits PuzzleSolved
```

If a puzzle affects global case progress, the CaseService reacts to `PuzzleSolved`.

## Scene Flow

Recommended scenes:

```text
Boot
MainMenu
Persistent
Mansion_Exterior
Mansion_Hall
Study
Basement
InterrogationRoom
```

Scene-local objects register with interaction and camera systems. Global case, evidence, inventory, and save state remain outside individual scenes.

## Presentation Reactions

When evidence is discovered:

```text
EvidenceService emits EvidenceDiscovered
JournalPresenter adds entry indicator
AudioService plays clue sting
HUDPresenter shows small notification
CaseService checks objectives
SaveService marks dirty
```

This is event-driven design doing real work.

## Anti-Patterns To Avoid

- `DetectiveGameManager` owns everything.
- Dialogue nodes directly reference UI objects in specific scenes.
- Evidence state stored only on scene pickups.
- Quest progress stored only in UI.
- Save system searches by GameObject name.
- NPC scripts directly mutate inventory, journal, audio, and scene loading.

## Minimal Production Architecture

For a small team, this is enough:

```text
Core: EventBus, SaveService, SceneFlowService
Gameplay: EvidenceService, CaseService, InventoryService, DialogueService
Presentation: JournalPresenter, DialoguePresenter, HUDPresenter
UnityAdapters: EvidencePickup, DialogueTrigger, SceneExitTrigger
Data: EvidenceDefinition, DialogueDefinition, CaseDefinition, ItemDefinition
```

That structure is professional without being absurd.

