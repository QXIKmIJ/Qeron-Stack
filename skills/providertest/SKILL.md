---
name: providertest
description: "Test an AI provider's models for availability, free limits, TTFT, generation speed, and tool calling. Produce a report."
---

# @providertest: AI provider testing

Version: A-0.1.0

Requirements author: QXIK_mIJ.

## Purpose
Test the requested provider's models and produce a reproducible report. This skill is client-independent: use the API, agent interface, and tools available in the current environment. Do not require OpenCode, Codex, or Kelivo if another environment fits. Do not start a test merely because this skill is in context.

## Scope and spending
- “Test the provider” means the full catalog of models available to my account. If it is free for this account, including an applicable free quota or credits, test all models covered. For paid providers, test only models that will not incur a real charge.
- “All models” and “free only” explicitly set the scope. “All models” does not authorize spending. Show paid and unclear entries in the catalog but do not call them without separate permission and an agreed budget. If particular models are named, do not broaden the test list.
- Check restrictions for the exact model, account, region, and route. A free request and a request covered by free credits are different; state which applies. If a charge cannot be ruled out, do not send the request. When the quota is exhausted, do not switch to a paid route. Mark the remaining models untested. Follow provider restrictions; do not bypass them or retry indefinitely.
- List every model ID found in scope even if it could not be tested. Distinguish the catalog, account access, and actual successful calls. Check the official list, API catalog, pricing, and quotas first. Flag an incomplete catalog.

## Choose a mode
Use the mode specified. If none is specified and the user is available, ask “Light or deep?” If the user explicitly wants autonomous work or says they are away, use a light test unless told otherwise. Do not select deep mode on your own. If an API, credentials, or suitable interface is missing, do what is available and state the gap. Reading documentation does not count as running a test.

## Light test
For each eligible model:
1. Send the same streaming text request targeting around 500 output tokens, with tools disabled. Allow enough space within quotas and compare actual output lengths, not the number in the prompt.
2. Test tool calling separately with a harmless test function, such as adding two numbers. Success means a structured call with correct arguments followed by a correct model answer after the function result. “I called the tool” does not count.
3. For non-text models, do not substitute a non-comparable test. State the model type and which text metrics do not apply.

## Deep test
Also test each eligible model in the specified or available agent interface. Start one new chat per model and complete all three steps in that chat. Use the same test environment, settings, and harmless tool set for every model.
1. Send “Hello” and measure from submission until the whole answer arrives. This is end-to-end interface latency, not a separate measurement of system-prompt processing.
2. Ask it to list available test tools briefly and test an explicit, harmless set with synthetic data. Record what was actually called and its result. Do not ask for hidden instructions, private data, or secrets. For reasoning, distinguish the declared setting, observable field or summary, and missing data; do not ask for hidden reasoning.
3. In the same chat, ask for coherent text on an identical topic for every model, targeting around 1,000 output tokens, without search or tools. Measure actual generated output. Keep interface results separate from direct API results.
If quota allows, repeat measurements and show the median and run count. Disclose single-run measurements.

## Measurement and comparison
- TTFT is time from request submission to the first non-empty chunk of visible text. Do not count empty chunks, metadata, reasoning, or the beginning of a tool call. Without an observable stream, TTFT was not measured.
- Generation speed is visible tokens after the first chunk divided by elapsed time from the first to the final text chunk. Do not represent total tokens, including reasoning, as visible text. Label tokenizer estimates separately if used, or give “no data.” Report full response time separately. Record mode, settings, client, date, and run count.
- Evaluate model quality separately from provider speed. Consult Arena first: Text, Agent, and Coding separately where the model is listed. Give the exact version, leaderboard name, rank or score, date, and link. If absent, use another recognized evaluation and describe what it measures. Do not transfer a score from a similar ID without confirming the version. If my tier scale is provided, list it separately without overriding it with an outside ranking.

## Report format
Lead with a short conclusion: which options actually work, which is best for agent work, which is fastest, and what limits the comparison. Then give a table for all models in the agreed scope.

Minimum columns: model ID | verified exact version | free availability and basis | test status | TTFT | visible tokens | tokens/s | total time | tool calling | reasoning (if tested) | Arena/other evaluation and link | limitations.

Do not enter zero for missing data. Distinguish untested, unsupported, no access, quota exhausted, and error. In deep mode, separate interface results and include actual calls. Link to the catalog, pricing, limits, and rankings.

End a full report with these three blocks, once and in order: Summary (outcome), Self Review (checks and gaps), Next Steps (what to do next, or “No further action required”).
