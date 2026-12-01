# Computress

Agent skills from Dexter's Laboratory, inspired by [laboratory](https://github.com/tomsiwik/laboratory).

**Dad** investigates project session history, communication failures and resulting
mistakes. He maintains one evidence-backed `POSTMORTEM.md` with causes, impact,
corrections and repair checks. See [the workflow](skills/dad/DAD.md).

## Install

Claude Code:

```text
/plugin marketplace add tomsiwik/computress
/plugin install computress@computress
/computress:dad Investigate this project's latest session.
```

Cursor: import `tomsiwik/computress` from **Customize → From GitHub Repository**,
install Computress, then invoke `/dad`.

Or install just the portable skill:

```sh
npx skills add tomsiwik/computress --skill dad
```

For local development: `claude --plugin-dir .`, then `/computress:dad`.
Check packaging with `claude plugin validate . --strict`; check that only `dad`
loads with `claude --plugin-dir . plugin details computress@inline`.

Packaging follows [pstack](https://github.com/cursor/plugins/tree/main/pstack);
Dad adapts its [reflect](https://github.com/cursor/plugins/blob/main/pstack/skills/reflect/SKILL.md)
approach. No other pstack skills or automation are included. [MIT](LICENSE).
