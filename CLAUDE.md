# CLAUDE.md — Dotfiles Repository Guide

## Overview

This is **Mathias Bynens' dotfiles** — a macOS-focused shell configuration framework. Files are copied directly into `~` via `rsync` (no symlink manager like GNU Stow). The repository configures Bash, Vim, Git, and numerous CLI tools with an emphasis on developer productivity.

## Repository Structure

```
.
├── bootstrap.sh          # Installation script (rsync to ~)
├── .bash_profile         # Entry point — sources all other bash configs
├── .bashrc               # Login shell setup
├── .bash_prompt          # Git-aware prompt with 256-color support
├── .aliases              # 130+ command aliases
├── .functions            # ~20 custom bash functions
├── .exports              # Environment variables
├── .vimrc / .gvimrc      # Vim configuration (leader: comma)
├── .inputrc              # Readline config (case-insensitive completion)
├── .gitconfig             # Git aliases, colors, URL shorthands
├── .gitignore             # Global git ignore patterns
├── .gitattributes         # Git file attribute rules
├── .wgetrc / .curlrc      # Download tool configs
├── .screenrc / .cshrc     # GNU Screen / C shell (legacy)
├── .hgignore              # Mercurial ignore (legacy)
├── .hushlogin             # Suppress login banner
├── .osx                   # macOS system defaults script (~586 lines)
├── .brew                  # Homebrew package installation script
├── bin/                   # Custom executables (bash, subl symlinks)
├── init/                  # Terminal.app profile (Mathias.terminal)
└── .vim/
    ├── colors/            # molokai.vim, railscat.vim
    ├── syntax/            # json.vim
    ├── backups/ swaps/ undo/  # Vim temp directories
```

## Key Conventions

### Bash Configuration Load Order

`.bash_profile` sources files in this order:
1. `~/.path` — Custom PATH additions (user-created, not in repo)
2. `~/.bash_prompt` — Prompt styling
3. `~/.exports` — Environment variables
4. `~/.aliases` — Command aliases
5. `~/.functions` — Shell functions
6. `~/.extra` — Private/machine-specific overrides (user-created, not in repo)

**Important:** `~/.path` and `~/.extra` are intentionally excluded from the repo for private or machine-specific settings.

### Installation

```bash
# Clone and install
git clone https://github.com/mathiasbynens/dotfiles.git && cd dotfiles && source bootstrap.sh

# Force install (skip confirmation)
set -- -f; source bootstrap.sh
```

`bootstrap.sh` uses `rsync` to copy files to `~`, excluding `.git/`, `.DS_Store`, `bootstrap.sh`, `README.md`, and `LICENSE-MIT.txt`. It then sources `~/.bash_profile`.

### Git Aliases (from .gitconfig)

- `l` — pretty log with graph
- `s` — short status
- `d` — diff with stats
- `ca` — commit all changes
- `go` — checkout or create branch
- `p` — pull with submodule init
- URL shorthands: `gh:user/repo` → GitHub SSH, `gist:id` → Gist

### Vim Setup

- Leader key: `,` (comma)
- Tab width: 2 spaces (soft tabs)
- Backup/swap/undo stored in `~/.vim/{backups,swaps,undo}/`
- Color scheme: molokai (terminal), railscat (gVim)
- No plugin manager — manual vim configuration only

## Development Guidelines

### When Modifying Configuration Files

- **Keep files focused.** Aliases go in `.aliases`, functions in `.functions`, exports in `.exports`. Don't mix concerns.
- **Preserve the sourcing order** in `.bash_profile` — dependencies flow top-down.
- **Test in a clean shell.** After changes, run `source ~/.bash_profile` or open a new terminal to verify.
- **macOS-specific code** belongs in `.osx` or should be guarded with platform checks.
- **Private settings** (API keys, tokens, machine-specific paths) go in `~/.extra`, never committed.

### When Adding New Tools

- Add Homebrew packages to `.brew`
- Add shell aliases to `.aliases`
- Add shell functions to `.functions`
- Add environment variables to `.exports`
- Add new git ignore patterns to `.gitignore`

### Style Conventions

- Shell files use tabs for indentation in heredocs, otherwise follow existing style
- Aliases use double quotes for values
- Functions use standard `function_name() { ... }` syntax
- Comments are used sparingly — only for non-obvious behavior
- No trailing whitespace (enforced by `.gitconfig` whitespace settings)

## Platform Notes

This repository is designed for **macOS**. Many aliases and all of `.osx` are macOS-specific. GNU coreutils (installed via Homebrew) are preferred over BSD variants — the PATH in `.exports` puts `/usr/local/bin` first.
