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

## Layout

```
git-workspace/
├── .claude-plugin/
│   └── plugin.json          # plugin manifest
├── skills/
│   └── bare-repo-worktrees/
│       └── SKILL.md
├── LICENSE
└── README.md
```

## License

[MIT](./LICENSE) © Cédric Schieli
