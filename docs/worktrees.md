# Feature worktrees

A feature is one named change. In every repo it touches, it is a git branch
of that name checked out in a git worktree of that name, the feature
worktree, beside the repo's main checkout, which is never edited. One
feature's name is the session's topic everywhere: the branch, the worktree's
folder, and the part of the user's window's name after its prefix. Name it
short, saying why the change is made. Each repo's part of a feature is its own
worktree and its own commit.

## Starting work in a repo

1. **Read that repo's `AGENTS.md` or `CLAUDE.md`** before the first edit
   there.
2. **Make the feature worktree** and add it to the session: a new branch
   `<topic>` from the local default branch (the forks' `base_branch` in
   `.bench.toml`: `t2-kait2en-stable`, `t2-kait2en`), checked out in
   `<repo>/all_worktrees/<topic>`. bench opens no window for it (step 3) and
   never fetches: `git pull --ff-only` in the main checkout first when the
   change needs what's on GitHub.

   | Repo | Command | Lands at | Window prefix |
   |---|---|---|---|
   | `t2-arch-packages` | `bench session add-repo t2-arch-packages` | `~/Repos/gh/josemiguelo/t2-arch-packages/all_worktrees/<topic>` | `t2pkgs` |
   | the omarchy fork | `bench session add-repo omarchy` | `~/Repos/gh/josemiguelo/omarchy/all_worktrees/<topic>` | `omarchy` |
   | the omarchy-iso fork | `bench session add-repo omarchy-iso` | `~/Repos/gh/josemiguelo/omarchy-iso/all_worktrees/<topic>` | `iso` |
   | `.dotfiles` | `bench session add-repo dotfiles` | `~/Repos/gh/josemiguelo/dotfiles/all_worktrees/<topic>` | `loadouts` |
   | `omarchy-t2-hq` | `bench session add-repo --self`, only once you edit it | `~/Repos/gh/josemiguelo/omarchy-t2-hq/all_worktrees/<topic>` | `t2hq` |

   A worktree that's there already joins the session with `--adopt`
   (`--branch <branch>` when it isn't named after the topic). `--plan` shows
   what any of these would do.

3. **A window for the user**: a shell in the worktree, in this session,
   running `nvim -c G` (fugitive's git status) so they can follow the
   changes; quitting nvim leaves the shell. Its name is the repo's prefix
   above, a space, then the topic. A scratch folder you work in gets one too
   (the release work dir `~/.cache/t2-arch-packages`). Non-negotiable for
   every worktree you edit (including the session's `omarchy-t2-hq` worktree,
   even a one-line fix; 2026-12-08: two `.dotfiles` fixes went in without
   one): if the window/tab isn't open—even if it was closed earlier—open or
   reopen it whenever you make a change.

   A window is a tab of the session's space:
   ```bash
   bench session open-tab --space "omarchy-t2-hq/<topic>" --name "<prefix> <topic>" --cwd <worktree> --ensure -- nvim -c G
   ```
   `--ensure` uses the tab when one of that name is open (without it, that's
   an error), so running it again is safe. It doesn't show the tab (`--select`
   does). Herdr's own outer shell drops into interactive zsh when `nvim`
   exits.
4. **Work there**: read and edit its files by their full paths, run its
   commands with `cd <worktree> && …`. Say which worktree and window you
   used.

## How each repo is merged and pushed

Each merge is `bench wt merge <topic> --repo <member> --into <branch>
--ff-only` (`--repo omarchy-t2-hq` for this repo), after `git pull --ff-only`
in the main checkout: it fast-forwards `<branch>`, the one named below, in its
checkout and keeps the worktree. Always pass `--into`: `bench wt merge` doesn't
read the home's `target_branch`, and in the forks its default can be upstream's
`quattro`. When the target moved, it refuses: rebase the branch onto it in the
worktree, then merge again. **Never drop `--ff-only` for a fork's release
rebase**: bench's configured strategy, `rebase`, would replay upstream's
commits onto the old release. A rebased fork's branch isn't a fast-forward, so
bench can't land it: moving `t2-kait2en-stable` or `t2-kait2en` to it is plain
git, only when the user asks. Use `cd <repo> && git <subcommand>` rather than
`git -C <repo> <subcommand>` so commands match each agent's `git <subcommand>`
allow rules.

- **t2-arch-packages**: a fast-forward of `main`, then push `main`. Feature
  branches stay local unless the user asks to push one. Publishing a
  package (the release assets) is the owner's (AGENTS.md, "The project's
  rules"): a merged PKGBUILD isn't a published package.
- **The omarchy fork**: a fast-forward of `t2-kait2en-stable`, then push
  it. **Never push another branch**: the fork keeps that one branch on
  GitHub, by the owner's choice (2026-11-12; the deleted ones are listed in
  `~/.cache/omarchy-fork-deleted-branches-2026-11-12.txt`). A rebase onto a
  new stable release rewrites it: that push is `--force-with-lease`, only
  when the user asks.
- **The omarchy-iso fork**: a fast-forward of `t2-kait2en`, then push it;
  no other branch. `quattro` is never edited: it follows upstream. A rebase
  onto upstream's next ISO release rewrites `t2-kait2en`: that push is
  `--force-with-lease`, only when the user asks.
- **`.dotfiles`**: a fast-forward of `master`, then push it. The main
  checkout's uncommitted `machines/state/<machine>.json`, which loadout
  writes, stops a merge that touches it: `git stash` it for the merge and pop it after, never commit it
  unasked. Then `loadout chezmoi diff` and `loadout config apply` from the
  main checkout, never plain `chezmoi`: it reads a build of symlinks that
  only loadout commands refresh, so after a merge that deletes a file it
  stops on the dead link. Its own `AGENTS.md` has the rest.
- **omarchy-t2-hq**, when the session has a worktree of it: last, a
  fast-forward of `main`, then push `main`, and only it.

Upstream clones are never merged into or pushed: they're read-only.

## Finishing a feature

When the user asks to finish a feature, do this for every worktree `bench
session inspect` lists, in this order. `bench session finish` never pushes,
and it closes the space, which ends you: so merge and push first, repo by
repo, and run it last, when all it has left is to clean up.

1. **Sandbox failures (Codex and `agy`)**: before committing, merging, or
   closing the session, review this session and tell the user which commands
   failed because of the agent's sandbox (including first-attempt failures
   that only succeeded after `BypassSandbox: true` or outside the sandbox),
   with the error or missing path/rule for each; if none failed, say so
   briefly. If any failed, wait for the user's go-ahead before continuing so
   they can update permissions or sandbox mounts while the session is still
   open.
2. **Commit** everything in the worktree, in the repo's style and by its
   `AGENTS.md` or `CLAUDE.md`. Anything still uncommitted: warn and stop.
3. **Merge** each, as "How each repo is merged and pushed" says. Not
   merged: warn and stop.
4. **Push** each, within what that section allows: the default branch, never
   the feature's unless the user asks. One that was pushed is deleted from
   GitHub now that the default branch has it (`git push origin --delete
   <topic>`), or it stays there for good. Anything unpushed that should be:
   warn and stop.
5. **Clean up and end the session**, last, only once every touched worktree
   passed steps 2 to 4:
   ```bash
   bench session finish --plan --ff-only
   bench session finish --ff-only
   ```
   The plan has to say `none, already up to date` for each repo's commits, and
   the right branch (`t2-kait2en-stable`, `t2-kait2en`) for the forks': if it
   would merge something, that's step 3 or 4 unfinished: warn and stop.
   `finish` removes the worktrees (after their `pre_remove` hooks), deletes
   their branches and the handoff, forgets the session and closes its space,
   its windows included (ending this agent, so nothing after it runs). It
   refuses uncommitted changes. If it stops halfway, fix the cause and run it
   again. `--no-mux` leaves the space open, `--keep-worktrees` and
   `--keep-branches` keep those.

If any worktree fails a step, warn the user with the full list of what's
blocking (uncommitted, unpushed, unmerged) and remove nothing: they may
still need those worktrees to fix it. Say which repos already merged or
pushed in the meantime.

## Abandoning a session

A session that won't be finished stays saved, with its worktrees and
branches, until it's dropped. When the user asks to drop it:

1. List what would be lost: each worktree's uncommitted changes and the
   commits its default branch lacks (`cd <worktree> && git status --short &&
   git log --oneline <default branch>..HEAD`). Ask before dropping any.
2. `bench session drop --plan`, then `bench session drop`: it removes the
   worktrees, adopted ones too, forgets the session with its handoff and
   closes its space (ending this agent). The branches stay:
   `--delete-branches` deletes the merged ones, and with `--force-branches`
   the unmerged ones too. It refuses uncommitted changes; `--force` loses
   them. Both force flags only when the user says so.

   In `.dotfiles`, its `pre_remove` hook (`dotfiles-worktree-check`) stops the
   drop while files only the worktree manages exist in `$HOME`: its
   `docs/worktrees.md` says what to do.

From a shell outside the session, name it: `bench session drop
omarchy-t2-hq/<topic>`. `bench session close --in omarchy-t2-hq/<topic>` only closes
the space and keeps the session.

## Repairing a session

After a space, worktree or branch changed without bench, `bench session
repair --plan`, then `bench session repair`: it corrects what bench saved
(forgets what's gone, takes the new branch or space name) and changes no repo
and no space.
