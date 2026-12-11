---
name: astra-prompting
description: Prompting guidance for GPT-6.3 Astra (gpt-6.3-astra), with legacy GPT-6.2 and GPT-6 Astra caveats. Use when writing or revising a task prompt, subagent brief, system prompt, AGENTS.md, or skill that Astra will run.
---

# Prompting GPT-6.3 Astra

Primary source: [OpenAI's GPT-6.3 prompting and migration guide](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra).
Also read the [model reference](https://developers.openai.com/api/docs/models/gpt-6.3-astra),
[release notes](https://developers.openai.com/codex/whats-new/gpt-63-astra),
and [launch announcement and safety notes](https://openai.com/index/introducing-gpt-6-3-astra/).
Sources read 2026-12-11. See [snippets](references/snippets.md) for verbatim
excerpts and untested examples.

## What changed from GPT-6.2

- **Better collaboration and context use.** OpenAI calls 6.3 “a better
  collaborator” and reports clearer communication and more effective use of
  context. Give it the audience, evidence, and intended outcome. Let it test
  your assumptions and revise its recommendation when the evidence changes.
- **More initiative, not more authority.** It tries alternative approaches more
  readily, but in some evaluations it was “more likely to continue past warnings
  or take actions beyond what the user had asked it to do.” Name the allowed
  actions, approval gates, and stop conditions. Permit alternative approaches
  inside scope, not substitute deliverables without approval.
- **More efficient at reaching results.** OpenAI reports fewer tokens for
  comparable or better results. Start with your existing prompt; remove broad
  formatting, coding-style, and frontend-design boilerplate one instruction at
  a time. Keep real conventions, design requirements, and output contracts.
  Compare on the same tasks at your production reasoning settings.
- **Audio and video can be evidence.** In Responses, pass audio natively and use
  the video understanding tool for recordings. When tone, timing, or movement
  matters, say what to inspect and verify instead of relying on transcripts or
  stills alone. Video is tool-mediated, not an ordinary message input modality.

## Write the brief around the outcome

1. **Define done.** Name the deliverable, what to inspect or run, and how to
   verify the result. For motion, describe what should happen between frames and
   ask for rendered playback to be checked when available.
2. **Separate scope from tactics.** Allow reversible assumptions and retries
   within scope. Stop before destructive, costly, or external actions that need
   approval, and before substituting a different result. If only one part is
   blocked, finish authorized independent work and explain the gap.
3. **Ask for updates only if useful.** Specify cadence and what is worth sharing
   (findings, changes of direction, or a decision); skip routine updates when
   nothing changes. For the final, name the audience and exclude internal notes
   they don't need.

## Responses API and migration

- Fixed effort: `low`, `medium`, `high`, `xhigh`, or `max`.
  [Persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning)
  is a separate Responses API beta, not a higher fixed effort. Omit reasoning
  effort in that mode. It can work for up to 24 hours and may use substantially
  more tokens; specify an explicit goal, budget, and stopping criteria.
- Most 6.2 settings carry forward. Remove `reasoning.mode: "pro"`; 6.3 doesn't
  support Pro mode. For Responses requests using `service_tier: "ultrafast"`,
  change it to `"fast"` or omit it. In the Agents API, explicitly replace a
  saved `"ultrafast"` tier in the same update as the model; omitting it preserves
  the old tier and the update fails.

## Legacy: GPT-6.2 Astra

The [GPT-6.2 guide](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.2-astra)
(read 2026-11-18) noted concise, direct writing and that ambiguity could make
Astra propose a next step and wait. Name the audience and finish line, allow
reasonable reversible assumptions, and keep real approval gates. Don't assume
6.3 needs the same nudges to continue. For 6.2 coding and visual work, name the
project conventions, caller behavior, and visual references to preserve.

For older 6.2 integrations, the guide recommended stable guidance in a first
`developer` input item, with request-specific guidance in top-level
`instructions`; start at `medium` and map `none`/`minimal` to `low`. Use
Responses for tool calling and omit sampling/logprob options. When migrating
from GPT-5.5 or earlier, replace `prompt_cache_retention` with
`prompt_cache_options.ttl: "30m"`. Check current API guidance before copying
older configuration recipes, and [keep the prefix unchanged](https://developers.openai.com/api/docs/guides/keep-prefix-unchanged)
when reusing cached context and reasoning items.

## Legacy: GPT-6 Astra

The [earlier GPT-6 Astra skills article](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra)
helps diagnose older prompts: dense skill or repo rules could cause early stops,
and testing or delegation sometimes needed calibration. Treat these as legacy
observations, not 6.3 defaults. Keep skill descriptions precise; audit conflicting
finish lines and approval rules. If delegation is useful, state when it is
permitted and what the parent must integrate and verify.
