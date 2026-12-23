# Prompting skills

Agent skills with model-specific prompting guidance, compatible with the
[`skills`](https://github.com/vercel-labs/skills#readme) CLI.

- `astra-prompting`: GPT-6.3 Astra (with GPT-6.2 and GPT-6 legacy notes)
- `fable-prompting`: Claude Fable 5.2 (also Mythos 5.2)
- `opus-prompting`: Claude Opus 5.6 (with Opus 5.5 legacy notes)
- `sol-prompting`: GPT-6.2 Sol (with GPT-6 legacy notes)
- `sonnet-prompting`: Claude Sonnet 5.6

Each skill is a `SKILL.md` with drop-in wording in `references/snippets.md`.

```bash
npx skills add paxtonhare/prompting-skills --global
```
