# The Senior Unity Engineering Bible

Version: 0.1 draft  
Status: Local handbook scaffold  
Audience: Unity developers, technical artists who script, gameplay programmers, AI coding agents, and small teams that want professional structure without enterprise theater.

## Purpose

This repository is a practical engineering handbook for building Unity games with maintainable C# architecture. It is not a beginner "make a player move" tutorial. It is a working reference for how to think about systems, boundaries, code quality, team workflow, performance, and AI-assisted implementation.

The final goal is twofold:

1. Build a reusable Markdown handbook that can live in GitHub.
2. Distill the handbook into a strong master AI system prompt for coding agents.

## How To Use This Repo

Read the handbook in order the first time. After that, use it as a reference:

- Start with `docs/00-start-here` to understand the project.
- Use `docs/01-foundations` before making large technical decisions.
- Use `docs/02-architecture` when planning systems.
- Use `docs/03-unity` when organizing actual Unity project files.
- Use `docs/04-patterns` when choosing communication and object-lifetime strategies.
- Use `docs/05-gameplay` when implementing game features.
- Use `docs/06-performance` before and during optimization work.
- Use `docs/07-production` for team workflow and testing.
- Use `docs/09-ai-system-prompt/99-master-ai-system-prompt.md` as the prompt for an AI coding agent.

## Handbook Map

```text
unity-engineering-bible/
  README.md
  docs/
    00-start-here/
      00-preface.md
      01-roadmap.md
      02-reference-spine.md
    01-foundations/
      01-engineering-philosophy.md
      02-requirements-and-system-thinking.md
    02-architecture/
      01-software-architecture.md
      02-boundaries-dependencies-and-layers.md
      03-architecture-decision-making.md
    03-unity/
      01-unity-project-architecture.md
      02-scriptableobjects-and-data.md
      03-scene-bootstrap-and-lifetime.md
    04-patterns/
      01-pattern-catalog.md
      02-event-driven-architecture.md
      03-dependency-injection.md
    05-gameplay/
      01-gameplay-system-blueprint.md
      02-detective-noir-example-architecture.md
    06-performance/
      01-performance-engineering.md
    07-production/
      01-team-production-standards.md
    08-leadership/
      01-code-review-and-technical-leadership.md
    09-ai-system-prompt/
      99-master-ai-system-prompt.md
  checklists/
    architecture-review-checklist.md
  templates/
    adr-template.md
    feature-design-template.md
  examples/
    unity-folder-tree.md
  diagrams/
    system-boundaries.mmd
```

## Guiding Principle

Good game architecture is not about making code look impressive. It is about keeping the game changeable after the first exciting prototype becomes a real production with bugs, content, designers, deadlines, save data, platform issues, and performance constraints.

The goal is not maximum abstraction. The goal is useful structure: systems with clear responsibilities, dependencies that point in sane directions, data that can be tuned without code edits, and gameplay that can grow without everything knowing about everything else.

## Current Draft Scope

This is the first local draft. It gives you a complete repository shape and a strong foundation for further expansion. Future versions can deepen each chapter with more code samples, Unity package-specific examples, diagrams, and production case studies.

