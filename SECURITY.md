# Security Policy

## Supported Versions

We release patches for security vulnerabilities. Which versions are eligible for receiving such patches depends on the CVSS v3.0 Rating:

| Version | Supported          |
| ------- | ------------------ |
| 0.1.x   | :white_check_mark: |

## Security Considerations

### Command Execution

**⚠️ IMPORTANT**: Flouri runs shell commands chosen by an LLM, as your user, in your real environment, **without asking first**.

#### What is enforced (and what is not)

- **Blacklist = the only hard block.** A command whose first word matches a blacklist entry is refused.
- **Only the first word is checked.** The full string goes to a shell, so `ls; rm -rf x`, `sudo rm x` or `sh -c "rm x"` are not blocked unless `ls`, `sudo` or `sh` is blacklisted.
- **The allowlist does not restrict anything.** Unknown commands are added to it automatically and run.
- **No confirmation prompt.** Nothing asks you before a command runs.
- **The agent can change the lists.** With the default `config` skill, the model can call `remove_from_blacklist` on its own.

#### Best Practices

1. **Blacklist broadly**, including wrappers that can run anything: `sudo`, `sh`, `bash`, `env`, `xargs`, `eval`, plus `rm`, `dd`, `mkfs`:
   ```bash
   flouri agent --blacklist "rm,dd,mkfs,sudo,sh,bash,xargs" "Task"
   ```
2. **Disable the `config` skill** if you don't want the model editing its own blacklist.
3. **Run in a disposable environment** (container, VM, throwaway user) for anything you would not run unreviewed.
4. **API Key Security**: never commit `.env` or keys; prefer environment variables; rotate keys.
5. **Permissions**: never run Flouri as root.

### Dangerous Commands

The following commands are particularly dangerous and should be blacklisted by default:
- `rm -rf` (recursive deletion)
- `dd` (disk operations)
- `format` / `mkfs` (filesystem operations)
- `chmod 777` (permission changes)
- `sudo` commands (elevated privileges)
- Network commands that could expose your system

### Reporting a Vulnerability

If you discover a security vulnerability, please **DO NOT** open a public issue. Instead:

1. Email the maintainers directly (if contact info is available)
2. Or create a private security advisory on GitHub
3. Provide:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if you have one)

We will respond within 48 hours and work with you to address the issue.

## Security Features

- First-word command blacklist, checked before execution (twice)
- API keys from environment variables / `.env`
- Logging of every tool call and command output

## Limitations

- Commands run through `subprocess.Popen(..., shell=True)` with your permissions; there is no sandbox
- Only the base command is checked; chained or wrapped commands are not
- The allowlist is auto-extended, so it does not restrict execution
- No confirmation before execution
- The model can modify the blacklist when the `config` skill is enabled

## Future Security Enhancements

- [ ] System-level command filtering
- [ ] Sandboxed execution environment
- [ ] Command confirmation prompts
- [ ] Rate limiting for API calls
