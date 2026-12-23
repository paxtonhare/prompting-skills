# Claude Sonnet 5.6 drop-in snippets

Verbatim from [Anthropic's guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6), read 2026-12-23. Measurements are Anthropic's; test on your own tasks.
Neither example overrides required approvals, Stop or tool restrictions.

## Unrequested actions (end of system prompt)

Keep both paragraphs together. Alone, the first reduced questions but
increased guessing, unsolicited edits and output tokens. Together they
substantially reduced unwanted actions on office tasks, less so on code,
and sometimes missed implied fixes. Skip if the stop rule conflicts with
your application.

```text
Finish the whole task before you reply. If a detail is unclear, choose the most sensible option, keep going, and say what you chose. Only stop to ask before a step that is risky or hard to undo and that the user hasn't approved.

Make the smallest change that fully does what the user asked. If they only ask a question, answer it without changing anything. If you think another change or a message to someone else would help, suggest it instead of doing it.
```

## Repeated actions after interruption

Only with authorized memory and results safe to store in full. Interrupted
tasks finished correctly more often, but requests rose about 8% and notes
were more likely to be stale. Verify state before relying on them.

```text
After each action that changes something, and before your next tool call, save to memory what you did and the exact result it returned, including any ID. When you resume, don't repeat an action that your notes list as done.
```
