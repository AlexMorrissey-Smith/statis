# statis

A [Claude Code](https://claude.com/claude-code) skill that gives a quick recap of how all your agents are going: subagents, teammates, background tasks and scripts, and other Claude sessions on your machine or in the cloud.

## Install

```sh
git clone https://github.com/zmscode/statis ~/.claude/skills/statis
```

Restart Claude Code, then type `/statis`.

## Usage

- `/statis` — read-only recap, one line per agent, grouped as Needs you / Failed / Running / Done.
- `/statis deep` — also asks each agent for a one-line live status.

## License

MIT
