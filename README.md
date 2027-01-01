# cc-session

[![npm version](https://img.shields.io/npm/v/%40gitcodepublic%2Fcc-session?logo=npm)](https://www.npmjs.com/package/@gitcodepublic/cc-session)

Keyboard picker to list, resume, delete, or start Claude Code sessions in the current folder.

![cc-session demo](https://raw.githubusercontent.com/adityacodepublic/cc-session/master/docs/demo.gif)

## Install and run

Requires Node.js 18+ and [Claude Code](https://docs.anthropic.com/en/docs/claude-code).

```sh
npm i -g @gitcodepublic/cc-session
cd your-project
ccs
```

## Controls

| Key | Action |
|---|---|
| `↑` `↓` `Home` `End` | Move selection |
| `Enter` | Resume the selected session (`claude --resume`) |
| `n` | Start a new session |
| `d`, `d` | Delete the selected session (press `d` twice) |
| `q` / `Esc` | Quit |

## How it works

- Scans the current project's session directory under `~/.claude/projects` (or `$CLAUDE_CONFIG_DIR`) using head/tail chunk reads so large transcripts load quickly.
- Applies Claude Code's `/resume` filtering rules — skipping sidechain subagents, SDK/headless runs, superseded sessions, and other folders that share the same path slug.
- Runs in the terminal alternate screen with zero runtime dependencies. Deleting a session removes its `.jsonl` transcript, session folder, `session-env`, and `file-history`.

## License

[MIT](LICENSE)
