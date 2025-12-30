# safe-ssh

**Atomic SSH command wrappers for AI coding agents.**

Give your AI assistant controlled SSH access without the risk. Instead of whitelisting `ssh *` (dangerous), create single-purpose wrappers that do exactly one thing each.

**The wrapper IS the whitelist.** No `ssh-rm` script = can't delete.

## The Problem

AI coding assistants like Claude Code can execute shell commands. You want them to check logs, list files, or inspect services on remote servers. But whitelisting `ssh` gives them full access to run *anything*:

```bash
# DON'T DO THIS
Bash(ssh:*)  # AI can now: ssh server "rm -rf /"
```

## The Solution

Create atomic wrapper scripts. Each does ONE thing:

```bash
ssh-ls myserver /var/log     # List directory
ssh-cat myserver config.txt  # Read file
ssh-tail myserver app.log    # Tail logs
```

Whitelist only the wrappers you need in Claude Code settings:

```json
{
  "permissions": {
    "allow": [
      "Bash(/path/to/safe-ssh/scripts/ssh-ls:*)",
      "Bash(/path/to/safe-ssh/scripts/ssh-cat:*)",
      "Bash(/path/to/safe-ssh/scripts/ssh-tail:*)"
    ]
  }
}
```

The AI can only do what wrappers exist for. Want to add `ssh-restart`? Create the script. Don't want file deletion? Don't create `ssh-rm`.

## Security Model

| Traditional | safe-ssh |
|-------------|----------|
| Allow SSH, then restrict server-side | Deny everything, whitelist specific actions |
| Requires server configuration | Zero server config needed |
| Restrictions are invisible | Available scripts = available capabilities |
| Detection/blocking approach | Prevention by design |

## Included Wrappers

| Command | Usage | Description |
|---------|-------|-------------|
| `ssh-ls` | `ssh-ls <host> [path]` | List directory contents |
| `ssh-cat` | `ssh-cat <host> <file>` | Read file contents |
| `ssh-tail` | `ssh-tail <host> <file> [lines]` | Tail file (default 100) |
| `ssh-grep` | `ssh-grep <host> <pattern> [path]` | Search files recursively |
| `ssh-df` | `ssh-df <host>` | Check disk space |
| `ssh-ps` | `ssh-ps <host> [pattern]` | List processes |
| `ssh-status` | `ssh-status <host> <service>` | Check systemctl status |
| `ssh-docker-ps` | `ssh-docker-ps <host>` | List Docker containers |

## Installation

```bash
# Clone wherever you like
git clone https://github.com/yourusername/safe-ssh.git

# Make scripts executable
chmod +x safe-ssh/scripts/*
```

That's it. No symlinks required.

### Claude Code Configuration

Add to `.claude/settings.local.json` (use your actual path):

```json
{
  "permissions": {
    "allow": [
      "Bash(/full/path/to/safe-ssh/scripts/ssh-ls:*)",
      "Bash(/full/path/to/safe-ssh/scripts/ssh-cat:*)",
      "Bash(/full/path/to/safe-ssh/scripts/ssh-tail:*)",
      "Bash(/full/path/to/safe-ssh/scripts/ssh-grep:*)",
      "Bash(/full/path/to/safe-ssh/scripts/ssh-df:*)",
      "Bash(/full/path/to/safe-ssh/scripts/ssh-ps:*)",
      "Bash(/full/path/to/safe-ssh/scripts/ssh-status:*)",
      "Bash(/full/path/to/safe-ssh/scripts/ssh-docker-ps:*)"
    ]
  }
}
```

### Optional: Symlink to ~/Tools/

If you prefer shorter paths, run `./install.sh` to create symlinks in `~/Tools/`:

```bash
./install.sh
```

Then whitelist as `Bash(~/Tools/ssh-ls:*)` instead.

## SSH Host Setup

Scripts use your `~/.ssh/config` aliases:

```
# ~/.ssh/config
Host myserver
    HostName 192.168.1.100
    User deploy
    IdentityFile ~/.ssh/id_ed25519
```

Then use: `ssh-ls myserver /var/www`

## Creating Custom Wrappers

Template:

```bash
#!/bin/bash
# SSH <action> wrapper - <description>
# Usage: ssh-<action> <host> [args]
ssh "$1" "<command> $2"
```

Example - read systemd logs:

```bash
#!/bin/bash
# SSH journalctl wrapper - read service logs
# Usage: ssh-journal <host> <service> [lines]
ssh "$1" "journalctl -u $2 -n ${3:-50} --no-pager"
```

Save as `scripts/ssh-journal`, make executable, add to whitelist.

## Using as a Claude Code Skill

This repo includes `SKILL.md` - a Claude Code skill definition. If you use Claude Code skills, Claude will understand how to use the wrappers automatically.

## Why Not...

**MCP SSH servers?** Give full SSH access once connected. You're trusting the AI to not run destructive commands.

**Server-side restrictions?** Requires config on every server. Changes need server access. Doesn't integrate with Claude Code's permission model.

**Sandboxing/containers?** Contains damage, doesn't prevent it. Heavy infrastructure. safe-ssh is just shell scripts.

**Command detection/blocking?** Reactive, not proactive. Blocklists are incomplete. safe-ssh is allow-by-design.

## Philosophy

> "The wrapper IS the whitelist."

This inverts the traditional security model:

- **Traditional**: Allow access, then try to restrict dangerous actions
- **safe-ssh**: Deny everything, explicitly enable specific atomic actions

Each wrapper is:
- **Single-purpose**: Does exactly one thing
- **Self-documenting**: The script name describes the capability
- **Auditable**: `ls scripts/ssh-*` shows all allowed actions
- **Extensible**: Add a script to add a capability

## License

MIT

## Contributing

PRs welcome for new useful wrappers. Keep them atomic - one wrapper, one action.
