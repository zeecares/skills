# /hmmm

Rewrite the last answer in a dyslexia-friendly style. Keep the meaning and the details that affect a decision.

## Install and run

Copy the whole `hmmm` folder into one of these locations. The paths are relative to the project root unless they start with `~/`.

| Host | Skills folder | What to type |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` or `~/.claude/skills/` | `/hmmm` |
| [Cursor](https://cursor.com/cn/docs/context/skills) | `.cursor/skills/` or `~/.cursor/skills/` | Choose `/hmmm` from Agent's slash menu. |
| [Pi](https://docs.pi.dev/latest/skills) | `.agents/skills/` or `~/.agents/skills/` | `/skill:hmmm`, or install the `/hmmm` alias below. |
| [Codex](https://developers.openai.com/codex/skills) | `.agents/skills/` or `~/.agents/skills/` | `$hmmm`, or select it from `/skills`. It is not a standalone `/hmmm` command in Codex. |

Start a new session after copying. Pi can also use `/reload`. Other Agent Skills hosts may load `SKILL.md`, but command names and automatic-loading settings depend on the host.

### Exact `/hmmm` alias in Pi

From this repository, copy the [prompt template](https://docs.pi.dev/latest/prompt-templates) alongside the skill:

```sh
mkdir -p ~/.agents/skills ~/.pi/agent/prompts
cp -r hmmm ~/.agents/skills/
cp hmmm/adapters/pi/hmmm.md ~/.pi/agent/prompts/hmmm.md
```

Run `/reload`, then type `/hmmm` in Pi. A project-local template also works in a trusted project: copy it to `.pi/prompts/hmmm.md` and put the skill in `.agents/skills/hmmm/`. Use the native `/skill:hmmm` form if you keep the skill in a different directory. For pasted multiline text, put it in chat first and refer to that message with `/hmmm ref: my previous message`, since Pi's template arguments are parsed like shell arguments.

## How it reads

- `/hmmm` on its own targets the last substantive assistant answer in the same conversation.
- You can also give it text or point it to a specific source. In the Pi alias, use `ref:` when pointing to a source rather than supplying it inline.
- The result stays in the host's native terminal UI when you are in one. In other interfaces it is readable Markdown or plain text. There is no separate viewer or package to install.
- It is opt-in and applies once. It does not edit files or act on the text it rewrites.

[See a before and after](examples/before-after.md). Style reference: [British Dyslexia Association Dyslexia Style Guide](https://cdn.bdadyslexia.org.uk/uploads/documents/Advice/style-guide/BDA-Style-Guide-2023.pdf?v=1680514568).

The one-paragraph prompt is inspired by [pstack's `/bro`](https://github.com/cursor/plugins/blob/main/pstack/skills/bro/SKILL.md). `/hmmm` is a separate skill with a dyslexia-friendly rewrite goal.
