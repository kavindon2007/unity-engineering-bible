# 03 - Architecture Decision Making

Architecture is tradeoff management. Every pattern has a cost. Every shortcut has a cost. Senior engineers do not ask, "Is this pattern good?" They ask, "Is this pattern appropriate for this problem, this team, this timeline, and this risk?"

## Decision Framework

For any meaningful decision, evaluate:

- Scope: How much of the project is affected?
- Volatility: How likely is this to change?
- Ownership: Which team member or system owns it?
- Performance: Does it affect frame time, memory, loading, or build size?
- Tooling: Does it help or hurt designers and artists?
- Testing: Can we validate it?
- Migration: What happens if we change our mind later?
- Failure mode: What breaks when it fails?

## The Three Architecture Levels

### Level 1 - Prototype

Use when proving fun.

Accept:

- Simple scripts.
- Direct references.
- Minimal tests.
- Hardcoded temporary values.

Require:

- Clear naming.
- No fake production promises.
- Notes about what must be replaced.

### Level 2 - Production Indie

Use for most serious small-team Unity games.

Require:

- Feature ownership.
- ScriptableObject data.
- Event-driven reactions.
- Save strategy.
- Basic tests for pure rules.
- Debug tools.
- Clear folder structure.

Avoid:

- Overly abstract frameworks.
- Giant generic managers.
- Deep inheritance trees.

### Level 3 - Large Production

Use when many developers, many features, or long-term support are expected.

Require:

- Assembly definitions.
- Dependency injection or installers.
- Strong test coverage for domain and application layers.
- Build automation.
- Content validation.
- Performance budgets.
- Versioned save data.
- Architecture decision records.

## Architecture Decision Records

An ADR is a small document that explains a technical decision.

Use ADRs for:

- Save format.
- Dependency injection framework.
- Networking model.
- Scene loading model.
- Addressables strategy.
- Event bus design.
- Major refactors.

Do not write ADRs for every small class. Use them where future developers will ask, "Why was it done this way?"

See:

```text
templates/adr-template.md
```

## Avoid Pattern Collecting

A project can use many patterns and still be badly architected. Patterns are tools, not trophies.

Do not add:

- Event bus because events sound professional.
- Dependency injection because enterprise code uses it.
- ECS because performance matters someday.
- Factories because `new` feels too simple.
- Interfaces for types that will never have another implementation.

Add a pattern when it solves a visible problem.

## Decision Checklist

Before accepting a design, ask:

- What problem does this solve?
- What complexity does it introduce?
- What future change does it protect?
- What future change does it make harder?
- Can a teammate understand it quickly?
- Can we remove it later?
- Is there a simpler version that gives most of the benefit?

Good architecture is not the most advanced solution. It is the best-fit solution.

