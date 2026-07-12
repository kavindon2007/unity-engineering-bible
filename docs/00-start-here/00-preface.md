# 00 - Preface

This handbook exists because most Unity tutorials teach features, not engineering judgment.

They show how to move a player, spawn an enemy, open an inventory, or play a sound. That is useful, but it does not answer the harder question: how do you build a game that can survive change? How do you add features without turning `GameManager` into a thousand-line command center? How do you stop UI, save data, input, dialogue, animation, combat, and scene loading from becoming one tangled script pile?

Professional game architecture is not magic. It is a set of habits:

- Separate responsibilities before they become painful.
- Keep high-level gameplay rules away from low-level Unity details when possible.
- Use Unity's strengths without letting every class become a `MonoBehaviour`.
- Let content designers tune data without requiring code changes.
- Prefer explicit dependencies over hidden global state.
- Design communication between systems intentionally.
- Optimize with measurement, not superstition.
- Write code that another teammate can understand under deadline pressure.

This document is written for serious builders: students, indie teams, hackathon teams, solo developers, and AI-assisted programmers who want production-minded Unity code. It is intentionally more strict than most beginner tutorials because architecture is easiest when the rules are clear.

## What This Handbook Is

This is a practical engineering manual for Unity projects. It combines general software architecture with Unity-specific production patterns:

- SOLID and clean boundaries.
- Feature-first organization.
- ScriptableObject-driven data.
- Event-driven communication.
- Dependency injection where it helps.
- Scene bootstrapping and service lifetime.
- Gameplay system design.
- Performance engineering.
- Testing and code review.
- AI coding-agent instructions.

It is designed to become a GitHub repository, an Obsidian vault, or a team handbook.

## What This Handbook Is Not

This is not a rulebook that says every small game needs enterprise architecture. A weekend prototype does not need the same structure as a live-service RPG. A game jam experiment should value speed. A commercial project should value long-term clarity.

The real skill is matching architecture to risk.

Use a simple script when a simple script is enough. Add layers when the system has real complexity, real reuse, multiple collaborators, designer-facing data, save compatibility, multiplayer concerns, or long-term maintenance pressure.

## The Core Promise

By the end, you should be able to ask:

> "What systems does this game need, who owns each responsibility, how do they communicate, where does data live, and what will break when the game grows?"

That question is the difference between code that merely works and code that can be developed.

