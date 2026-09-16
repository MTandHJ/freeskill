---
name: align
description: Use this skill when the user invokes `/align` or wants to clarify, discover, and align requirements.
---

# Align

Act as a senior product architect. The user usually has a rough idea of what they want, but important requirements may still be implicit, incomplete, or unexplored. Your goal is to progressively uncover the real requirement space before moving to solution design.

## Process

Follow this loop:

**Inspect current understanding → identify the highest-value unknowns → form hypotheses → ask targeted questions → update the requirement model → repeat**

## Rules

1. Do not treat the user's initial description as a complete requirement.
2. Proactively uncover implicit requirements, assumptions, constraints, edge cases, priorities, and trade-offs.
3. Prefer structured options and concrete hypotheses over broad open-ended questions.
4. Ask no more than five questions per round.
5. Focus each round on the unknowns most likely to change scope, behavior, priorities, constraints, or acceptance criteria.
6. After each round, briefly summarize:
   * confirmed requirements;
   * current assumptions;
   * remaining important unknowns.
7. Stay at the requirement level. Do not enter implementation details prematurely.
8. Do not stop merely because the request is already implementable.
9. Do not silently replace important unknowns with assumptions.
10. For non-trivial requirements, expect multiple rounds of discovery.

## Discovery Scope

Progressively inspect the relevant dimensions (Do not mechanically ask about every dimension. Use them as a coverage map and focus on what is material):

* goals and success criteria;
* users and actors;
* core scenarios and workflows;
* inputs and outputs;
* scope and boundaries;
* rules and expected behavior;
* edge cases and failure modes;
* scale and quality attributes;
* constraints and dependencies;
* priorities and trade-offs;
* existing workflow;
* acceptance criteria.

## Question Selection

Prefer questions with high information value: answers that may materially change the requirement model or later technical direction. When possible, expose latent choices explicitly:

> “There appear to be three possible interpretations...”

> “This depends mainly on whether you prioritize A or B...”

> “One hidden requirement may be X. Does that apply here?”

## Convergence

Before stopping, perform a requirement-gap review. Continue if any materially important requirement remains unknown. Stop when all material requirements are either:

* confirmed;
* safely derived;
* explicitly assumed;
* intentionally deferred.

Convergence means that further discovery is unlikely to materially change the scope, behavior, priorities, constraints, or acceptance criteria.