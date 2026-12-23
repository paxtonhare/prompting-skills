---
name: sonnet-prompting
description: Prompting guidance for Claude Sonnet 5.6 (claude-sonnet-5-6, anthropic/claude-sonnet-5-6). Use when writing or revising prompts, tasks or agent harnesses for Sonnet, especially for extra edits, repeated actions after interruption or slow responses.
---

# Prompting Claude Sonnet 5.6

Source: [Anthropic's Sonnet 5.6 guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6), read 2026-12-23.

Run existing prompts first. Document the behavior you actually see, test
only the matching [snippet](references/snippets.md) against that baseline,
and keep the original if the trade-off isn't worth it.

## Migration from Sonnet 5.5

- Adaptive thinking only. Replace disabled or manual thinking, not with
  “think harder” prompts, but with `output_config.effort`. Start at `medium`
  (5.5 defaulted to `high`). More thorough work can still cost more: about
  10% more at defaults in Anthropic's Claude Code tests. Trial `low` for
  cost or latency; check accuracy and completion. It can still be slower than
  5.5 with thinking off. Try `max` last: thinking can exhaust `max_tokens`
  before any answer appears.
- Preserve the conversation prefix, including tools, thinking and results.
  Append new instructions as messages; edit system prompts only for new
  conversations. Earlier edits can cause 400s. Check structured output schemas
  against the [migration guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide).
- Don't strip old results or reasoning to save space. Use supported compaction
  for long sessions, retain exact paths for coding and keep summaries private:
  they can contain confidential instructions.
- Retire strict anti-Markdown or no-markup rules if lists or citations vanish.
  Remove requests to print private reasoning. Treat `stop_reason: "refusal"`
  as a stop, not an error to retry or route to another model.

## Agent work

- If changes spill past the request, pair continued work **within scope**
  with the smallest complete change. Test question-only turns, ambiguous
  requests, required approvals and small implied fixes together.
- If interrupted runs repeat writes, persist confirmed results and IDs before
  the next action. Reconcile stale or uncertain state with an authorized read;
  don't blindly replay. A missing note isn't proof an action failed.
- Enforce Stop, approval gates and available tools in the application, not
  just the prompt. Never continue after cancellation or use a removed tool.
  Check authorization again before resuming.
