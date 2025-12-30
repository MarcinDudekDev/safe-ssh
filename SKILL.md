---
name: safe-ssh
description: Whitelisted SSH command wrappers for safe remote server operations. Each wrapper executes ONE specific command - no arbitrary SSH access.
domain: ssh
type: cli-tool
frequency: daily
commands:
  - ssh-ls
  - ssh-cat
  - ssh-tail
  - ssh-status
  - ssh-df
  - ssh-ps
  - ssh-docker-ps
  - ssh-grep
tools:
  - ~/Tools/ssh-ls
  - ~/Tools/ssh-cat
  - ~/Tools/ssh-tail
  - ~/Tools/ssh-status
  - ~/Tools/ssh-df
  - ~/Tools/ssh-ps
  - ~/Tools/ssh-docker-ps
  - ~/Tools/ssh-grep
---

# Safe SSH Wrappers

Single-purpose SSH command wrappers that are whitelisted for Claude Code agents. Each script executes exactly ONE remote command - preventing arbitrary SSH access while enabling useful remote operations.

## Why This Exists

Instead of whitelisting `Bash('ssh server *')` (dangerous), each wrapper is whitelisted individually:
```
Bash(~/Tools/ssh-ls:*)
Bash(~/Tools/ssh-cat:*)
...
```

The wrapper IS the whitelist. Agent cannot run `rm -rf` because there's no `ssh-rm` tool.

## Architecture

Scripts live in skill directory, symlinked to ~/Tools/:
```
~/.claude/skills/safe-ssh/scripts/ssh-*  (actual scripts)
~/Tools/ssh-*                             (symlinks)
```

## Available Commands

| Command | Usage | Description |
|---------|-------|-------------|
| `ssh-ls` | `ssh-ls <host> [path]` | List directory contents |
| `ssh-cat` | `ssh-cat <host> <file>` | Read file contents |
| `ssh-tail` | `ssh-tail <host> <file> [lines]` | Tail file (default 100 lines) |
| `ssh-grep` | `ssh-grep <host> <pattern> [path]` | Search files recursively |
| `ssh-status` | `ssh-status <host> <service>` | Check systemctl service status |
| `ssh-df` | `ssh-df <host>` | Check disk space |
| `ssh-ps` | `ssh-ps <host> [pattern]` | List processes (optional grep) |
| `ssh-docker-ps` | `ssh-docker-ps <host>` | List Docker containers |

## Examples

```bash
# List web directory
ssh-ls anna152 /var/www

# Read nginx config
ssh-cat anna152 /etc/nginx/nginx.conf

# Tail error log (last 50 lines)
ssh-tail anna152 /var/log/nginx/error.log 50

# Search for error in logs
ssh-grep anna152 "error" /var/log/nginx/

# Check nginx status
ssh-status anna152 nginx

# Check disk space
ssh-df anna152

# Find node processes
ssh-ps anna152 node

# List containers
ssh-docker-ps anna152
```

## Known SSH Hosts

Use aliases from `~/.ssh/config`:
- `anna152` - Playground VPS
- Others as configured

## Adding New Wrappers

1. Create script in `~/.claude/skills/safe-ssh/scripts/ssh-<command>`
2. Make executable: `chmod +x`
3. Symlink: `ln -s ~/.claude/skills/safe-ssh/scripts/ssh-<command> ~/Tools/`
4. Add to whitelist: `Bash(~/Tools/ssh-<command>:*)`
5. Update this SKILL.md (commands + tools frontmatter)

Template:
```bash
#!/bin/bash
# SSH <command> wrapper - <description>
# Usage: ssh-<command> <host> [args]
ssh "$1" "<command> $2"
```

## Security Model

- **Server-side**: No restrictions needed (optional extra layer)
- **Client-side**: Each wrapper whitelisted individually
- **Agent access**: Can only run commands with existing wrappers
- **Extensible**: Add new wrappers as needed
