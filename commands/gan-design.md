---
description: Run a generator/evaluator design loop for frontend or visual work with bounded iterations and scoring.
---

Parse the following from $ARGUMENTS:
1. `brief` — the user's description of the design to create
2. `--max-iterations N` — (optional, default 10) maximum design-evaluate cycles
3. `--pass-threshold N` — (optional, default 7.5) weighted score to pass (higher default for design)

## GAN-Style Design Harness

A two-agent loop (Generator + Evaluator) focused on frontend design quality. No planner — the brief IS the spec.

This is the same mode Anthropic used for their frontend design experiments, where they saw creative breakthroughs like the 3D Dutch art museum with CSS perspective and doorway navigation.

### Owner Preferences

The owner's own rules. Where they differ from the rest of this file, they win. The project's rules and the user's latest message win over both.

- **Set up first.** For screens on the web or in an Electron app, check the project root for `LIQUID_GLASS.md` before the loop starts. If it is missing, create the empty app when there is none, then run the `design-liquid-glass-setup` skill. Ask first if the project has another approved design. If setup is declined, does not apply or is not installed, add that and the reason to `gan-harness/spec.md` after the brief or the planner has written it.
- **Then design.** Load the `design-liquid-glass-atelier` skill and write its design contract, the chosen tokens and the paths of the component cards into `gan-harness/spec.md`. Do this after the brief or the planner has written that file, so that it is not overwritten. The Generator and Evaluator cannot start skills, so they work from it.
- **Working controls matter more than striking looks.** Every control on the screen works. Creative choices stay inside the design contract.
- **Commits:** the loop commits only when the user asked for commits. Otherwise the Generator lists the changed files in `gan-harness/generator-state.md`.
- **Passing:** the score must reach the threshold and the feedback must list no blocking failure. Blocking failures are a wrong or missing result, a control that is hidden or cannot be reached, text that cannot be read, lost focus or state, Reduce Motion ignored, and a broken fallback.

Exceptions and the full list of design rules: `frontend-design-direction` skill, section Owner Preferences.

### Setup
1. Create `gan-harness/` directory
2. Write the brief directly as `gan-harness/spec.md`
3. Write a design-focused `gan-harness/eval-rubric.md` with extra weight on Design Quality and Originality

### Design-Specific Eval Rubric
```markdown
### Design Quality (weight: 0.35)
### Originality (weight: 0.30)
### Craft (weight: 0.25)
### Functionality (weight: 0.10)
```

Note: Originality weight is higher (0.30 vs 0.20) to push for creative breakthroughs. Functionality weight is lower since design mode focuses on visual quality.

### Loop
Same as `/project:gan-build` Phase 2, but:
- Skip the planner
- Use the design-focused rubric
- Generator prompt emphasizes visual quality over feature completeness
- Evaluator prompt emphasizes "would this win a design award?" over "do all features work?"

### Key Difference from gan-build
The Generator is told: "Your PRIMARY goal is visual excellence. Every control you show must work. Push for creative leaps inside the design contract in spec.md — composition, purposeful motion, material."
