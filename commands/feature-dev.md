---
description: Guided feature development with codebase understanding and architecture focus
---

A structured feature-development workflow that emphasizes understanding existing code before writing new code.

## Owner Preferences

The owner's own rules. Where they differ from the rest of this file, they win. The project's rules and the user's latest message win over both.

When the feature includes a new screen, a new component or a restyle on the web or in an Electron app:

- **Phase 4:** if the project root has no `LIQUID_GLASS.md`, the blueprint starts with the `design-liquid-glass-setup` skill and lists the files and packages it adds. Ask first if the project has another approved design. Then the blueprint holds the design contract from the `design-liquid-glass-atelier` skill. Only write the contract now: setup runs after approval.
- **Phase 5:** run setup first, then build each screen with the atelier skill and its component cards.
- **Phase 6:** look at each changed screen in the running app, in light and dark and at narrow and wide sizes.

A small fix to an existing screen does not need setup. Other exceptions: `frontend-design-direction` skill, section Owner Preferences.

For every feature: before the summary, run the `after-task-check` skill if it is installed. Commit, push or merge only when the user asks.

## Phases

### 1. Discovery

- read the feature request carefully
- identify requirements, constraints, and acceptance criteria
- ask clarifying questions if the request is ambiguous

### 2. Codebase Exploration

- use `code-explorer` to analyze the relevant existing code
- trace execution paths and architecture layers
- understand integration points and conventions

### 3. Clarifying Questions

- present findings from exploration
- ask targeted design and edge-case questions
- wait for user response before proceeding

### 4. Architecture Design

- use `code-architect` to design the feature
- provide the implementation blueprint
- wait for approval before implementing

### 5. Implementation

- implement the feature following the approved design
- prefer TDD where appropriate
- keep commits small and focused

### 6. Quality Review

- use `code-reviewer` to review the implementation
- address critical and important issues
- verify test coverage

### 7. Summary

- summarize what was built
- list follow-up items or limitations
- provide testing instructions
