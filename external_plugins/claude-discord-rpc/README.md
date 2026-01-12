# Claude Discord RPC

Customizable Discord Rich Presence for Claude Code.

## Features

- Display project name and git branch on Discord
- Show Claude model (Opus, Sonnet, Haiku)
- Track token usage and session cost
- YAML configuration support
- Privacy modes (full, project-only, stealth)
- Clickable buttons with auto-detect repo URL
- Multi-session support

## Installation

```bash
/plugin install claude-discord-rpc@claude-plugin-directory
```

## Configuration

Create `~/.claude/discord-rpc.yaml` to customize:

```yaml
display:
  showProject: true
  showBranch: true
  showModel: true
  showTokens: true
  showCost: true

privacy:
  mode: "full"  # "full", "project-only", "stealth"

buttons:
  - label: "View Repo"
    url: "auto"
```

## Repository

https://github.com/DiegoJohnsonL/claude-discord-rpc

## License

MIT
