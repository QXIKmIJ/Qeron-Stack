---
name: grill-with-docs
description: Manually clarify a substantial feature or architecture decision and prepare draft glossary or ADR text. Use only when the user explicitly asks to work through a design and document it.
metadata:
  adapted_from: "mattpocock/skills@5da0a4333732cf4228a9a8cdb3559d0032ae96ef"
---

# Grill with Docs — opt-in design and documentation

Use only when the user explicitly asks for a detailed design interview or to formalize a substantial project decision. This skill does not automatically authorize writing to a repository.

## Workflow

1. Read the available project instructions and any existing glossary, ADRs, specs, and relevant code before asking questions. Treat project summaries as context, not ground truth.
2. Separate user requirements, priorities, arguments, and explicit choices. Never reopen a settled choice without new evidence or a discovered conflict.
3. Ask only about unresolved choices whose answers could change scope, architecture, acceptance criteria, or risk. Research facts that can be checked instead of asking the user to fetch them.
4. For domain terms, propose a precise canonical term, a short definition, and alternatives to avoid. Clearly mark proposals until the user accepts them.
5. For architecture decisions, compare realistic options and trade-offs; recommend one. Record an ADR only for a durable, non-obvious decision resulting from a real trade-off.
6. After agreement, produce draft glossary/ADR text and a bounded implementation handoff. Do not create or edit project files unless the user explicitly asks and the necessary tool is available.

## Output

- Agreed goal, constraints, and choices.
- Remaining assumptions or questions that materially affect the design.
- Draft glossary entries and/or ADR text, only where useful.
- Acceptance criteria and next steps.

Keep the interview proportional. A small or already-specified request should be handled directly, not forced through this workflow.
