# Feature worktrees

A feature is one named change. In every repo it touches, it is a git branch
of that name checked out in a git worktree of that name, the feature
worktree, beside the repo's main checkout, which is never edited. One
feature's name is the same everywhere: the branch, the worktree's folder,
and the part of the user's window's name after its prefix. Name it short,
saying why the change is made. Each repo's part of a feature is its own
worktree and its own commit.

## Starting work in a repo

1. **Read that repo's `AGENTS.md` or `CLAUDE.md`** before the first edit
   there.
2. **Make the feature worktree** (a new branch `<feature>` from the default
   branch, checked out in its own folder). None of the T2 repos has a
   workmux config, so it's plain git, from the bare repo (a path given with
   `-C` is relative to it):

   | Repo | Command | Lands at | Window prefix |
   |---|---|---|---|
   | `t2-arch-packages` | `git -C ~/Repos/gh/josemiguelo/t2-arch-packages worktree add -b <feature> all_worktrees/<feature> main` | `~/Repos/gh/josemiguelo/t2-arch-packages/all_worktrees/<feature>` | `t2pkgs` |
   | the omarchy fork | `git -C ~/Repos/gh/josemiguelo/omarchy worktree add -b <feature> all_worktrees/<feature> t2-kait2en-stable` | `~/Repos/gh/josemiguelo/omarchy/all_worktrees/<feature>` | `omarchy` |
   | the omarchy-iso fork | `git -C ~/Repos/gh/josemiguelo/omarchy-iso worktree add -b <feature> all_worktrees/<feature> t2-kait2en` | `~/Repos/gh/josemiguelo/omarchy-iso/all_worktrees/<feature>` | `iso` |
   | `.dotfiles` | `cd ~/Repos/gh/josemiguelo/dotfiles/all_worktrees/master && workmux add <feature> --headless` (without workmux's windows or agent: you are the agent) | `~/Repos/gh/josemiguelo/dotfiles/all_worktrees/<feature>` | `loadouts` |
   | `omarchy-t2-hq` | none: this session's own worktree is its part of the feature, on the session's branch | `~/Repos/gh/josemiguelo/omarchy-t2-hq/all_worktrees/$T2_HQ_SESSION` | `t2hq` |

3. **A window for the user**: a shell in the worktree, in this session,
   running `nvim -c G` (fugitive's git status) so they can follow the
   changes; quitting nvim leaves the shell. Its name is the repo's prefix
   above, a space, then the feature's name. A scratch folder you work in
   gets one too (the release work dir `~/.cache/t2-arch-packages`). Every
   feature worktree gets one, a one-line fix's too, as soon as it's made
   (2026-12-08: two `.dotfiles` fixes went in without one). First check the
   name isn't taken.

   `$T2_HQ_SESSION` and `$T2_HQ_MUX` are empty in an agent a reboot brought
   back (tmux restores the session, not the variables), or in another agent
   started from the follow-up shell after the session's agent exits: then the mux is
   `tmux` when `$TMUX` is set (session: `tmux display -p -t "$TMUX_PANE" '#S'`),
   `herdr` when `$HC_TERMINAL_ID` is set (find this space's `id` and `name`
   from `herdr-app ls` by matching `$HC_TERMINAL_ID` or this worktree's
   `folder`), or in Rex, ask. An empty `$T2_HQ_SESSION` makes
   `-t "=$T2_HQ_SESSION"` name no session, so the name check sees nothing.

   When `$T2_HQ_MUX` is `tmux`:
   ```bash
   s=${T2_HQ_SESSION:-$(tmux display -p -t "$TMUX_PANE" '#S')}
   tmux list-windows -t "=$s" -F '#W'
   w=$(tmux new-window -d -P -F '#{window_id}' -t "=$s:" -n "<prefix> <feature>" -c <worktree>)
   tmux send-keys -t "$w" 'nvim -c G' Enter
   ```
   Then check where nvim runs: it must be the worktree. On 2026-12-08 a
   window started in a worktree ran nvim in the repo's main checkout (keys
   sent while its shell was still starting), so its git status showed the
   wrong branch for the rest of the session.
   ```bash
   p=$(tmux display -p -t "$w" '#{pane_pid}'); readlink "/proc/$(pgrep -P "$p" nvim)/cwd"
   ```
   When it's `rex`, where a window is a tab:
   ```bash
   s=$(cat ~/.local/state/omarchy-t2-hq/$T2_HQ_SESSION.rex-session)
   rex window ls -s "$s"
   rex window new -s "$s" "<prefix> <feature>" -c <worktree> --focus=false --interactive -- zsh -c 'nvim -c G; exec zsh'
   ```
   When it's `herdr` (`$T2_HQ_MUX=herdr` or `$HC_TERMINAL_ID` set), where a
   session is a space and a window is a tab (Herdr wraps the command in a
   login shell that stays open when `nvim` exits):
   ```bash
   herdr-app ls   # find this space's id and check its tabs
   herdr-app do tab.new --space <space-id> --name "<prefix> <feature>" --folder <worktree> --argv '["zsh","-c","nvim -c G"]' --focus false
   ```
4. **Work there**: read and edit its files by their full paths, run its
   commands with `cd <worktree> && …`. Say which worktree and window you
   used.

## How each repo is merged and pushed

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
- **`.dotfiles`**: `workmux merge --cleanup` from the worktree. The main
  checkout's (`~/Repos/gh/josemiguelo/dotfiles/all_worktrees/master`)
  uncommitted `machines/state/<machine>.json`, which loadout
  writes, stops it: `git stash` it for the merge and pop it after, never
  commit it unasked. Then `loadout chezmoi diff` and `loadout config apply`
  from the main checkout, never plain `chezmoi`: it reads a build of
  symlinks only loadout commands refresh, so after a merge that deletes a
  file it stops on the dead link. Its own `AGENTS.md` has the rest.
- **omarchy-t2-hq**, when this session committed to its worktree:
  `git -C ~/Repos/gh/josemiguelo/omarchy-t2-hq fetch origin`, the session's
  branch rebased onto `origin/main` if `main` moved since, then `main`'s
  worktree brought to it
  (`git -C ~/Repos/gh/josemiguelo/omarchy-t2-hq/all_worktrees/main pull --ff-only`
  and `merge --ff-only $T2_HQ_SESSION`), then push `main`, and only it.

Upstream clones are never merged into or pushed: they're read-only.

## Finishing a feature

When the user asks to finish a feature, do this for every feature worktree
it has (one per repo it touched, and this session's omarchy-t2-hq
worktree), in this order:

1. **The tmux server's folder**: run `tmux-server-cwd`. A server keeps the
   folder it started from for life, and once that folder is gone tmux
   ignores `-c` and opens every new pane there. If it prints a path inside a
   feature worktree of the feature or this session's omarchy-t2-hq
   worktree, or one ending in ` (deleted)`, warn the user and stop: merging
   removes the worktree. Only restarting the server fixes it, and that ends
   every session, so it's theirs to do. Compare real paths (`realpath`).
2. **Commit** everything in the worktree, in the repo's style and by its
   `AGENTS.md` or `CLAUDE.md`. Anything still uncommitted: warn and stop.
3. **Merge** each, as "How each repo is merged and pushed" says. Not
   merged: warn and stop.
4. **Push** each, within what that section allows: the default branch, never
   the feature's (or the session's) unless the user asks. One that was
   pushed is deleted from GitHub now that the default branch has it
   (`git push origin --delete <feature>`), or it stays there for good.
   Anything unpushed that should be: warn and stop.
5. **Clean up**, only once every touched worktree passed steps 1 to 4:
   remove each feature worktree and its window (`git worktree remove`, then
   `git branch -d`; `.dotfiles`' merge already did). Not this session's
   omarchy-t2-hq worktree: you run in it, so it goes in step 6.
6. **End the session**, last, in one command: it removes this session's
   omarchy-t2-hq worktree, its branch (only when `origin/main` has every
   commit of it) and its state files, then ends the session and this agent,
   so nothing after it runs. In tmux:
   ```bash
   b=~/Repos/gh/josemiguelo/omarchy-t2-hq s=$T2_HQ_SESSION && git -C $b merge-base --is-ancestor $s origin/main && git -C $b worktree remove $b/all_worktrees/$s && git -C $b branch -D $s && rm -f ~/.local/state/omarchy-t2-hq/$s.* && tmux kill-session -t "=$s"
   ```
   In Rex, whose id is read before its file goes:
   ```bash
   b=~/Repos/gh/josemiguelo/omarchy-t2-hq s=$T2_HQ_SESSION && r=$(cat ~/.local/state/omarchy-t2-hq/$s.rex-session) && git -C $b merge-base --is-ancestor $s origin/main && git -C $b worktree remove $b/all_worktrees/$s && git -C $b branch -D $s && rm -f ~/.local/state/omarchy-t2-hq/$s.* && rex kill "$r"
   ```
   In Herdr (read `<space-id>` from `herdr-app ls` first):
   ```bash
   b=~/Repos/gh/josemiguelo/omarchy-t2-hq s=<session> && git -C $b merge-base --is-ancestor $s origin/main && git -C $b worktree remove $b/all_worktrees/$s && git -C $b branch -D $s && rm -f ~/.local/state/omarchy-t2-hq/$s.* && herdr-app do space.close --id <space-id> --confirmed true
   ```
   If `merge-base` says no, the branch has commits `origin/main` lacks:
   that's step 3 or 4 unfinished, so warn and stop.

If any worktree fails a step, warn the user with the full list of what's
blocking (uncommitted, unpushed, unmerged) and remove nothing: they may
still need those worktrees to fix it. Say which repos already merged or
pushed in the meantime.

## Abandoning a session

A session that won't be finished still holds its omarchy-t2-hq worktree,
its branch and its state files, which nothing else removes.

**From a shell outside the session** (the user's, once its session is
closed): `start-t2-change --drop <name>`. It refuses while the session is
open, and while its worktree has uncommitted changes or commits
`origin/main` lacks, which it lists; `--drop --force <name>` drops them,
only when the user says so. `start-t2-change --list` shows every session's
worktree, whether it's open, its commits `origin/main` lacks and its
uncommitted changes.

**From inside the session**, when the user asks this agent to drop it:

1. **Its feature worktrees in the other repos**: list anything uncommitted
   or unpushed in each and ask before dropping it. Then
   `git -C <bare repo> worktree remove <worktree>` and `git branch -D` in
   the T2 repos, `workmux remove <feature>` in `.dotfiles`. `--drop` never
   touches them.
2. **Its omarchy-t2-hq worktree and branch**, last, with finishing's step 6
   command, which also ends the session. Its `merge-base` check stops it
   when the branch has commits `origin/main` lacks: list them
   (`git -C ~/Repos/gh/josemiguelo/omarchy-t2-hq log --oneline origin/main..$T2_HQ_SESSION`),
   and only when the user says to drop them, run the same command without
   the `git -C $b merge-base --is-ancestor $s origin/main &&` part. A
   worktree with uncommitted changes needs `worktree remove --force`, also
   only when the user says so.
