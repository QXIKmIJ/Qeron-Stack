---
name: domain-modeling
description: Clarify project terminology, domain boundaries, relationships, and durable architecture decisions. Use when the user asks to model a complex project domain or maintain its glossary/ADRs.
metadata:
  adapted_from: "mattpocock/skills@5da0a4333732cf4228a9a8cdb3559d0032ae96ef"
---

# Domain Modeling

## Scope

Use for a requested domain-modeling or architecture task, not as a reason to interrupt routine coding or invent a glossary for every repository. Existing project instructions, code, glossary, and ADRs take precedence over this template.

## Procedure

1. Inspect available project instructions and existing domain documents first. Treat summaries as provisional and compare them with primary files when available.
2. Separate observed code behavior from user-stated intent and proposed terminology. Surface contradictions without silently choosing which source is correct.
3. Identify ambiguous or overloaded terms only when their meaning affects behavior, ownership, or a decision. Propose a canonical term and concise definition; list alternatives to avoid only when that prevents real confusion.
4. Map relevant entities, responsibilities, boundaries, and interactions. Use concrete edge cases to test the model. Do not invent business rules and present them as established facts.
5. Draft glossary entries in `references/GLOSSARY-FORMAT.md` style. Draft an ADR only for a hard-to-reverse, non-obvious decision made among real alternatives, using `references/ADR-FORMAT.md`.
6. Do not write, overwrite, move, or delete project files unless the user explicitly asks for that action and the required file tool is available. Otherwise return copyable drafts and a handoff for the local agent.

## Output

- Observed domain concepts and boundaries.
- Proposed terms and relationships, labelled as proposals until accepted.
- Edge cases or contradictions that need resolution.
- Draft glossary/ADR text only where it adds value.
- What was not verified because files or runtime access were unavailable.
