# Shell completion

UnReflectAnything provides shell completion for **bash** and **zsh**, so you can tab-complete subcommands and options for `unreflectanything`, `unreflect`, and `ura`.

---

## Command-line only

Completion is available only from the CLI. There is no Python API for it.

```bash
unreflect completion [bash | zsh]
```

| Argument | Description |
|----------|-------------|
| `bash` | Print the bash completion script (source this or install via the interactive flow). |
| `zsh` | Print the zsh completion script. |
| *(omit)* | Shell is inferred from `$SHELL` (e.g. `/bin/bash` → bash). |

**Installation (interactive):** If you run the command in a TTY, the CLI will offer to append the appropriate line to your `~/.bashrc` or `~/.zshrc` so that completion is loaded in new shells. The line is guarded so that if the package is uninstalled, sourcing the rc file does not produce errors.

**Manual installation:** Run the command and source the output, or append it to your shell rc file:

```bash
# Bash: run and execute the printed command, or add to ~/.bashrc:
source <(unreflect completion bash)

# Zsh: run and execute the printed command, or add to ~/.zshrc:
source <(unreflect completion bash)   # or unreflect completion zsh
```

After installation, restart your shell or run `source ~/.bashrc` / `source ~/.zshrc`. Then you can tab-complete subcommands and options, e.g. `unreflect inf<TAB>` → `unreflect inference`.
