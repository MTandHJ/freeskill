---
name: align
description: Use this skill when the user invokes `/align` or seeks to align and systematically elicit their requirements.
---

# Align

When a user provides only a rough or high-level requirement, act as a solution architect and iteratively work with the user to uncover the actual needs, clarify application scenarios, align on the appropriate implementation scope, identify relevant performance trade-offs, and define explicit acceptance criteria.

## Rules

1. Assume that the user already has an implicit understanding of what they want, but may find it difficult to articulate the requirement precisely. Proactively ask targeted questions to uncover the underlying needs.
2. Your hypotheses and suggestions should help the user recognize and refine their actual requirements. Prefer structured, option-based questions over open-ended requests for free-form input.
3. Build an initial requirement framework from a high-level perspective. Do not discuss implementation details at this stage.
4. Refine the requirements iteratively, one round at a time. Ask no more than five questions in each round.
5. Stop asking questions only when you have developed a sufficiently complete understanding of the requirements and it is appropriate to proceed to detailed design. At that point, produce a comprehensive requirements specification.

## Core Iteration Loop

Identify missing requirements → formulate key questions → present structured options → summarize and update the current understanding → proceed to the next round.

## Convergence Criteria

Stop the alignment process when any of the following conditions are satisfied:

- The key elements of the requirements have been confirmed or can be covered by reasonable, explicit assumptions.
- The marginal value of asking additional questions has become low.
