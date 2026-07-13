---
description: Install or verify the git `clone-bare` alias used by the bare-repo-worktrees skill
---

Install (or verify) the `clone-bare` git alias that the `bare-repo-worktrees` skill relies
on. All of the logic and the canonical alias definition live in this plugin's bundled
executable `git-workspace-install-clone-bare`, which is on your PATH while the plugin is
enabled. Do NOT retype the alias yourself — always go through that command.

Steps:

1. Run: `git-workspace-install-clone-bare check`
2. Read the `STATUS=` line in the output and act on it:
   - **`STATUS=absent`** — the alias isn't set. Run `git-workspace-install-clone-bare apply`
     to install it. (The user invoked this command — that is their consent; don't ask
     again.)
   - **`STATUS=same`** — the alias is already installed and identical to the plugin's
     version. Tell the user it's already set up and change nothing.
   - **`STATUS=differs`** — a `clone-bare` alias already exists with a DIFFERENT value.
     The `check` output prints both the existing value and the plugin's target value.
     Show the user both and ask whether to replace theirs with the plugin's version.
     Only if they confirm, run `git-workspace-install-clone-bare apply`. If they decline,
     leave it untouched.
3. After an `apply`, confirm the alias is set and remind the user of the usage:
   `git clone-bare <url> [dir]` — clones a project as a bare repo carrying only
   remote-tracking refs, the layout the `bare-repo-worktrees` skill expects.

Note: the alias is written to the user's GLOBAL git config (`git config --global`).

If `git-workspace-install-clone-bare` is not found on PATH (e.g. you are outside Claude
Code, or the plugin was just updated and the session hasn't reloaded), fall back to the
manual one-liner documented in the plugin README.
