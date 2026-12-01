# Computress

Dexter's Laboratory characters as agent skills, for Claude Code and Cursor. The characters come from [laboratory](https://github.com/tomsiwik/laboratory); the plugin layout follows [pstack](https://github.com/cursor/plugins/tree/main/pstack).

| Skill | What it does |
| --- | --- |
| [`dad`](skills/dad/SKILL.md) | Works through a project's session history and writes the post-mortem of how human and agent communicated: what went wrong, how it was handled, and what would prevent it. |

## Install

Claude Code:

```sh
/plugin marketplace add tomsiwik/computress
/plugin install computress@computress
```

Then run `/computress:dad`.

Cursor: add this repository as a plugin, then run `/dad`.

## Add a character

Add `skills/<name>/SKILL.md` with `name` and `description` in its front matter, bump `version` in `plugin.json`, `.claude-plugin/plugin.json` and `.cursor-plugin/plugin.json`, and check it with `claude plugin validate .`.

## License

[MIT](LICENSE)
