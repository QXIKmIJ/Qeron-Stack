---
name: grill-me
description: Manually stress-test a major idea, product decision, or implementation direction. Use only when the user explicitly asks for a thorough interview or to challenge the plan.
metadata:
  adapted_from: "mattpocock/skills@5da0a4333732cf4228a9a8cdb3559d0032ae96ef"
---

# Grill Me — opt-in decision interview

Use this skill only when the user explicitly asks to be interviewed, to stress-test an idea, or to examine a substantial design decision. Do not trigger it for ordinary brainstorming, small changes, direct factual questions, or a request to proceed.

## Method

1. Restate the goal, explicit requirements, priorities, and already-settled choices. Do not reopen them.
2. Review available files and facts first. Use available research tools for facts that can be checked; do not ask the user to retrieve information the assistant can safely inspect.
3. List only unresolved decisions whose answers could materially change the solution. For each, prepare a concrete recommendation and explain the trade-off.
4. Ask a small number of focused questions. Prefer one at a time when answers depend on each other. Do not repeat questions or ask about routine implementation choices that can be made from the brief.
5. Keep observations, conclusions, and assumptions separate. Mark unverified assumptions.
6. Stop when no material decision remains. Summarize the agreed direction, open risks, and acceptance criteria.

Do not implement, modify files, create records, or contact external services as a result of the interview unless the user separately requested that action. Once the user makes an explicit choice, state its main risk once and then help with that choice.
