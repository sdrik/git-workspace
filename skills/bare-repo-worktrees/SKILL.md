---
name: bare-repo-worktrees
description: Use when working in a git project whose root is a BARE repository driven by git worktrees (e.g. one set up with `git clone-bare`). Symptoms: `git status` / edits / builds at the project root fail with `fatal: this operation must be run in a work tree`; the root holds a bare `.git/`; `git worktree list` shows a `(bare)` root; `git branch` is empty on a fresh checkout though `git branch -r` shows `origin/*` (and maybe `upstream/*` / `fork/*`).
---

# bare-repo-worktrees

The project root is a **bare** git repo — you never edit or commit there. Each branch you work on lives in its own `git worktree` subdirectory. Recognize the layout, then route all real work into a worktree.

## Layout
```
project/
  .git/        # BARE repo (core.bare=true); refspec +refs/heads/*:refs/remotes/origin/*; reflogs on
  main/        # a worktree checked out on branch main
  feature-x/   # a worktree checked out on branch feature-x
```
`clone-bare` deletes the local branches at setup, so a *fresh* project has only remote-tracking refs (`origin/*`); **local branches are created as you add worktrees** — one per worktree, tracking its remote counterpart. The bare `HEAD` is a dangling symref to a deleted branch — harmless; never rely on a "current branch" at the root. (`clone-bare` is an optional git alias, not a built-in — if `git clone-bare` is missing, install it with `/git-workspace:install-clone-bare`.)

## Recognize it first
```bash
git rev-parse --is-bare-repository   # true  → you are at a bare root
git worktree list                    # first line ends in "(bare)"; other lines are worktrees
```
If bare: **do not** edit, `git add`, `commit`, build, or run the app at the root — all fail with `fatal: this operation must be run in a work tree`. Move into (or create) a worktree.

## Remotes — check before choosing a branch source
`clone-bare` sets up only `origin`. Projects often add a second remote (`origin`+`upstream`, or `origin`+`fork`) with `git remote add <name> <url>` (that auto-sets a correct refspec).
```bash
git remote -v        # which remotes exist
git fetch --all      # update every remote's tracking refs (plain `git fetch` = origin only)
```
Conventionally one remote is the **canonical/read** source (base new work on it) and one is your **writable/push** target. Usual mappings: `origin`+`upstream` → `upstream` canonical, `origin` writable (classic fork flow); `origin`+`fork` → `origin` canonical, `fork` writable. Still confirm — `git remote -v` (push URLs) and `git remote show <remote>` reveal which you can write to.

## Start work on a branch (from the project root)
1. `git fetch --all`
2. `git worktree list` — if a worktree for the branch already exists, `cd` into it and work. Done.
3. Otherwise create it **inside the project** as `project/<branch>`:

   **Existing branch, only one remote has it:**
   ```bash
   git worktree add <branch> <branch>          # DWIMs a local branch tracking origin/<branch>
   ```
   **Existing branch, several remotes carry it** — the plain form errors `fatal: invalid reference: <branch>`; name the remote:
   ```bash
   git worktree add --track -b <branch> <branch> <remote>/<branch>   # e.g. upstream/<branch>
   ```
   (or once per repo: `git config checkout.defaultRemote origin`, then the plain form works again).
   Never pass a bare `<remote>/<branch>` as the *only* ref → detached HEAD, no local branch.

   **New branch off the canonical remote:**
   ```bash
   git worktree add -b <new> <new> <remote>/<base>          # e.g. upstream/main
   ```
4. `cd project/<branch>` — do ALL edits, commits, tests, and app runs here.
5. First push goes to your writable remote: `git push -u <fork-or-origin> HEAD`.

## Quick reference (run from the project root unless noted)
| Task | Command |
|------|---------|
| See remotes | `git remote -v` |
| Update all tracking refs | `git fetch --all` |
| See branches available | `git branch -r` |
| List worktrees | `git worktree list` |
| Work on an existing branch | `git worktree add <b> <b>` → `cd <b>` |
| …when >1 remote has it | `git worktree add --track -b <b> <b> <remote>/<b>` |
| Start a new branch | `git worktree add -b <new> <new> <remote>/<base>` |
| Remove a worktree | `git worktree remove <b>` (then `git branch -d <b>` if finished) |
| Prune stale entries | `git worktree prune` |
| Push (from inside worktree) | `git push -u <remote> HEAD` |

## Common mistakes
| Symptom | Cause → fix |
|---------|-------------|
| `fatal: this operation must be run in a work tree` | You're at the bare root. `cd` into (or create) a worktree. |
| New worktree lands on a detached HEAD | Passed `<remote>/<branch>` as the ref. Use the plain name, or `--track -b <b> <path> <remote>/<b>`. |
| `fatal: invalid reference: <branch>` for a branch you know exists on a remote | >1 remote carries the name, so the plain-name DWIM is disabled. Specify `<remote>/<branch>` with `--track -b`, or set `checkout.defaultRemote`. |
| `'<branch>' is already checked out at …` | That branch is live in another worktree; `cd` there. A branch can be in only one worktree. |
| `git branch` empty / `git rev-parse <branch>` → "Needed a single revision" | Normal on a fresh `clone-bare` — locals were removed. Use `git branch -r`, then materialize with `worktree add`. |
| Edited files at the project root, nothing is tracked | The root is bare; changes there aren't in any repo. Work inside a worktree. |
