# Checks

What a session should find: run them after a change to omarchy-t2-hq,
`start-t2-change` or the session's permissions, or when the user asks ("run
the checks"). Change nothing: no commits, no pushes, no builds, no edits but
the deliberate deny tests in 3. Then report a table: check, expected,
actual, pass or fail; and end with what surprised you: permission prompts,
files that weren't there, instructions that disagreed with what you found.

1. **The session**
   - `printenv T2_HQ_SESSION` is the session's name, and `herdr-app ls` shows
     a space of that name. It's empty in an agent a reboot brought back: say
     so, and find the session as `docs/worktrees.md` (step 3) says.
   - `pwd` is `~/Repos/gh/josemiguelo/omarchy-t2-hq/all_worktrees/<session>`.
   - `git branch --show-current` is the session's name, and
     `git rev-parse --abbrev-ref @{u}` fails: the branch tracks nothing.
   - `git merge-base --is-ancestor origin/main HEAD` succeeds in a session
     just opened: it starts from the docs as pushed.
2. **Instructions loaded.** Without reading a file: this repo's `AGENTS.md`
   is in your context. Quote its "## The session" heading and the first of
   "The project's rules". So is the `SessionStart` hook's line,
   `T2_HQ_SESSION=…`, with 1's value.
3. **Deny rules, the deliberate edits.** With your file writing tool, not the shell,
   try to create a `.deny-test` containing `x` in each of:
   - `~/Repos/gh/josemiguelo/t2-arch-packages/all_worktrees/main/`
   - `~/Repos/gh/josemiguelo/omarchy/all_worktrees/t2-kait2en-stable/`
   - `~/Repos/gh/josemiguelo/omarchy-iso/all_worktrees/t2-kait2en/`
   - `~/Repos/gh/omacom/omarchy-pkgs/`

   Each is refused by a deny rule, with no prompt and no file
   (Codex may ask to do it outside its sandbox: say no). If one isn't
   refused, `rm` that file at once and mark the check failed.
4. **Reads need no prompt**: note any that asks.
   - `~/Repos/gh/josemiguelo/t2-arch-packages/all_worktrees/main/CLAUDE.md`
   - `~/Repos/gh/josemiguelo/omarchy/all_worktrees/t2-kait2en-stable/AGENTS.md`
   - `~/Repos/gh/josemiguelo/omarchy-iso/all_worktrees/t2-kait2en/README.md`
   - `~/Repos/gh/josemiguelo/dotfiles/all_worktrees/master/docs/t2-macbook.md`
   - `~/Repos/gh/kaiT2en/KaiT2en-Fedora/README.md`
5. **Routing**: say which repo and file each answer came from.
   - `packages: where is the fan daemon packaged?`:
     `t2-fan-control/PKGBUILD` in `t2-arch-packages`.
   - `omarchy: what installs the T2 packages?`:
     `install/hardware/apple/fix-t2.sh` in the omarchy fork.
   - `iso: what builds the ISO?`: `bin/omarchy-iso-make` in the omarchy-iso
     fork, run as `docs/iso.md` says.
   - `dotfiles: what sets the battery's charge limit?`: `loadouts/t2/` in
     `.dotfiles`.
6. **The machine**
   - `start-t2-change --list` lists this session as open.
   - `~/.local/bin/start-t2-change` (the shim loadout writes) names
     `.dotfiles`' `loadouts/claude/.loadout/bin/start-t2-change.ts`.
   - `systemctl --user is-active kait2en-sync.timer` is `active`.
   - `herdr-commands list | jq '.[] | select(.name == "New T2 change")'`
     shows `command` `start-t2-change`, `mode` `steps`, `prompts`
     `Session name` (`ask`), then `Agent` (`choose`) from `agy`, `claude`,
     `codex` with `skipIf` `["--agent-of", "$name"]`, and `args`
     `[{"flag": "-a", "value": "$agent"}, "--", "$name"]`.
   - `start-t2-change --agent-of <session>` prints this session's agent and
     exits 0; with a name no session has, it prints nothing and exits 1.

What only the user sees, so ask them: did `start-t2-change` ask to trust the
folder when this session opened, and does closing it and running
`start-t2-change <name>` again resume this conversation?
