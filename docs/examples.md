# Examples

Copy-paste flows for the TUI and the CLI. The model's answers will differ from run to run; what's shown here is the shape of what you get, not exact output.

Before any of these, set a key and a model (see [env.example](../env.example)):

```bash
export API_KEY=your-key
export MODEL=gpt-4o-mini
```

> The agent runs shell commands without asking first. Only the blacklist blocks anything; a command that isn't on the allowlist is added to it and run. Try these in a throwaway directory first. See [SECURITY.md](../SECURITY.md).

## TUI

Start it with `flouri` (or `flouri tui`). Anything you type runs as a normal shell command. A line that starts with `?` goes to the agent.

### 1. Shell and agent in the same session

```text
$ flouri
> ls
README.md  docs  flouri  pyproject.toml  tests
> ? list only the 3 largest files in this directory, biggest first
(the agent runs something like `du -ah . | sort -rh | head -3` and summarizes it)
> git status
On branch main
...
```

Plain commands and `?` requests share the same working directory, so `cd` before asking changes what the agent sees.

### 2. Ask about what you just ran

```text
> git log --oneline -5
> ? explain what changed in the last 5 commits, one line each
```

The agent can read your command history (the commands, not their output), so it knows what you just ran and will usually rerun it to see the result.

### 3. Handy keys

| Key | Does |
| --- | --- |
| `↑` / `↓` | Previous / next command (history is saved in `~/.config/flouri/history`) |
| `Ctrl+R` | Search history |
| `Ctrl+L` | Clear the screen |
| `Tab` | Complete commands, paths, `git` and `ros2` subcommands |
| `Ctrl+D` | Exit |

## CLI

`flouri agent "<prompt>"` runs one request and exits. Good for scripts and quick questions.

### 4. A one-off question

```bash
flouri agent "What is the difference between git merge and rebase?"
```

Prints `Agent is working...`, then the answer rendered as Markdown.

### 5. Let it look around

```bash
flouri agent "List the files here and tell me which ones changed since the last commit"
```

The agent will usually run `ls` and `git status` itself and summarize.

### 6. Stream the answer

```bash
flouri agent --stream "Explain how Docker bridge networking works, briefly"
```

Text appears as it's generated instead of all at once. Short form: `-s`.

### 7. Block commands for one run

```bash
flouri agent --blacklist "rm,mv,dd" "Suggest how to tidy up this directory"
```

Anything whose first word matches the blacklist is refused for this run. Short form: `-b`.

`--allowlist` (`-a`) sets the starting allowlist for the run, but it doesn't restrict anything: commands outside it are added and run. Use `--blacklist` when you want to stop something.

## From your own shell

There's no shell plugin to source; call the CLI like any other command.

### 8. A short alias

```bash
# ~/.bashrc or ~/.zshrc
alias ask='flouri agent'
```

```bash
ask "Why does 'docker compose up' say the port is already allocated?"
```

### 9. Pass command output into a question

```bash
flouri agent "Summarize these commits for a changelog: $(git log --oneline -15)"
```

The output is pasted into the prompt, so keep it short.
