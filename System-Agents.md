# Agents folder

Shared configuration for AI coding agents (Claude Code, Codex), managed by chezmoi as `dot_agents` in the dotfiles repo and applied to `~/.agents` on the machine.

## Structure

```
~/.agents/
├── AGENTS.md      # shared instructions, source of truth
├── setup_agents.sh
└── skills/        # shared Agent Skills
```

- **AGENTS.md** — instructions that apply to every agent session (communication style, when to ask before acting, how to handle planning, git safety rules, etc). Codex reads this file natively. Claude Code does not support `AGENTS.md`, so it is symlinked in as `CLAUDE.md` instead.
- **skills/** — shared Agent Skills, symlinked into `~/.claude/skills`.
- **setup_agents.sh** — the script that wires the above into each tool's expected config location.

## Running the setup script

```
~/.agents/setup_agents.sh            # link config, bridge project repos
~/.agents/setup_agents.sh --dry-run  # show what would change, touch nothing
~/.agents/setup_agents.sh --no-projects   # skip the repo bridging pass
```

It is safe to re-run: correct symlinks are left alone, and any real file already in the way is backed up (`<file>.<timestamp>`) before being replaced.

What it links:

| Target (source of truth) | Link created |
|---|---|
| `~/.agents/AGENTS.md` | `~/.claude/CLAUDE.md` |
| `~/.agents/skills` | `~/.claude/skills` |
| `~/.agents/AGENTS.md` | `~/.codex/AGENTS.md` |

Verify Claude Code picked it up with `/memory` inside a `claude` session.

## Project bridging

Unless run with `--no-projects`, the script also scans each directory one level under these project roots (hardcoded in the script):

- `~/projects/hobby`
- `~/projects/work/<work>`
- `~/projects/Kodnkin`

For any project directory that has its own `AGENTS.md` but no `CLAUDE.md` yet, it creates a `CLAUDE.md` containing a single `@AGENTS.md` import line, so Claude Code picks up that project's own instructions instead of the global ones. It also adds `CLAUDE.md` to that repo's local git exclude file (`.git/info/exclude`) so the generated file doesn't show up as untracked.

This only bridges repos that already have their own `AGENTS.md` — it does not create one.

## Notes

- `AGENTS.md` in this folder applies globally, but a repository's own `AGENTS.md` takes precedence when present (stated at the top of the file).
- If `~/.agents/AGENTS.md` is missing when the script runs (and it's not a dry run), it prints a warning and continues — restore it from dotfiles before relying on the setup.