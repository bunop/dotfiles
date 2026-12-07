# dotfiles

Personal configuration files for Paolo Cozzi, managed as symlinks from `$HOME`.

## Structure

Each module is a top-level directory. Files inside are symlinked into `$HOME` with a dot prefix:

```
<module>/<file>         →  ~/.<file>
<module>/<dir>/<file>   →  ~/.<dir>/<file>
```

| Module   | Destination             |
|----------|-------------------------|
| `bash`   | `~/.bashrc`, `~/.bash_aliases`, … |
| `git`    | `~/.gitconfig`          |
| `vim`    | `~/.vimrc`              |
| `tmux`   | `~/.tmux.conf`          |
| `R`      | `~/.Rprofile`, `~/.R/Makevars` |
| `psql`   | `~/.psqlrc`             |
| `screen` | `~/.screenrc`           |
| `sqlite` | `~/.sqliterc`           |
| `claude` | `~/.claude/skills/…`, `~/.claude/commands/…` |

## Installation

```bash
bin/install <module>
```

Examples:

```bash
bin/install bash
bin/install git
bin/install vim
```

The script will:
1. Skip files that are already correctly symlinked
2. Rename existing files to `.filename.bak` (skips if `.bak` already exists)
3. Create the symlink pointing to the file in this repo

## Adding files

**To an existing module** — drop the file in the module directory and run `bin/install <module>` again.

**New module** — create a new top-level directory and run `bin/install <name>`.

**Nested destination** (e.g. `~/.config/foo`) — mirror the subdirectory structure inside the module directory (e.g. `<module>/config/foo`).

## Credits

Third-party content keeps its own license and copyright notice in its directory.

| Path | Author | License | Source |
|------|--------|---------|--------|
| `claude/claude/skills/citation-checker/` | Stephen D. Turner | MIT | [UVADS/skills-agents](https://github.com/UVADS/skills-agents/tree/main/skills/citation-checker), from [stephenturner/skills](https://github.com/stephenturner/skills) |

## License

[MIT](LICENSE), except the third-party content listed in Credits.
