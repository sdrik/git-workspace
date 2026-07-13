# git-workspace

A Claude Code plugin bundling skills for **managing git workspaces** — git worktrees,
bare repositories, and related workflows. It is a container meant to grow: more
workspace-management skills will be added over time.

## Skills

| Skill | Invoke | Description |
|-------|--------|-------------|
| `bare-repo-worktrees` | `/git-workspace:bare-repo-worktrees` | Working in a git project whose root is a **bare** repository driven by git worktrees (e.g. set up with `git clone-bare`): how to recognize the layout, handle remotes, and add/operate worktrees instead of editing at the bare root. |

Skills are model-invoked: Claude picks them up automatically from their `description`
when a task matches, and you can also call them explicitly with the `/git-workspace:<skill>`
command.

## Installation

This repo ships the plugin only (no bundled marketplace). Install it through a Claude Code
marketplace that references it, then enable it:

```
/plugin marketplace add <marketplace-hosting-this-plugin>
/plugin install git-workspace@<marketplace-name>
```

For local development you can point a marketplace entry's `source` at this repo's path.

## The `clone-bare` alias

The `bare-repo-worktrees` skill operates in projects whose root is a **bare** repo — the
layout produced by `git clone-bare <url>`. That's a small optional git alias (not a git
built-in), so install it once:

```
/git-workspace:install-clone-bare
```

The command writes the alias to your global git config, does nothing if it's already
present, and shows you both versions and asks first if a *different* `clone-bare` alias
already exists.

Outside Claude Code, add it by hand:

```
git config --global alias.clone-bare '!f() { url="$1"; d="${2:-$(basename "$1" .git)}"; git clone --no-checkout "$url" "$d" || return $?; git -C "$d/.git" config core.bare true || return $?; git -C "$d/.git" for-each-ref --format="%(refname:short)" refs/heads | xargs -r git -C "$d/.git" branch -D; }; f'
```

Then `git clone-bare <url> [dir]` clones a project as a bare repo carrying only
remote-tracking refs — ready for the worktree workflow the skill describes.

## Layout

```
git-workspace/
├── .claude-plugin/
│   └── plugin.json                     # plugin manifest
├── bin/
│   └── git-workspace-install-clone-bare  # alias definition (source of truth) + check/apply; on PATH when enabled
├── commands/
│   └── install-clone-bare.md           # /git-workspace:install-clone-bare
├── skills/
│   └── bare-repo-worktrees/
│       └── SKILL.md
├── LICENSE
└── README.md
```

## License

[MIT](./LICENSE) © Cédric Schieli
