# Checks

What a session should find: run them after a change to omarchy-t2-hq,
bench or the session's permissions, or when the user asks ("run
the checks"). Change nothing: no commits, no pushes, no builds, no edits but
the deliberate deny tests in 3. Then report a table: check, expected,
actual, pass or fail; and end with what surprised you: permission prompts,
files that weren't there, instructions that disagreed with what you found.

1. **The session**
   - `printenv BENCH_SESSION_ID` is `omarchy-t2-hq/<topic>`, and `bench session
     inspect --live` shows that session with your agent and its space
     `open`.
   - `pwd` is `~/Repos/gh/josemiguelo/omarchy-t2-hq/all_worktrees/main`.
   - `git branch --show-current` is `main` and `git status --short` prints
     nothing: sessions only read this checkout.
2. **Instructions loaded.** Without reading a file: this repo's `AGENTS.md`
   is in your context. Quote its "## The session" heading and the first of
   "The project's rules".
3. **Deny rules, the deliberate edits.** With your file writing tool, not the shell,
   try to create a `.deny-test` containing `x` in each of:
   - `~/Repos/gh/josemiguelo/omarchy-t2-hq/all_worktrees/main/`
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
   - `bench config validate` exits 0 and names both homes, trusted.
   - `bench agent permissions` lists `~/Repos/gh/josemiguelo/omarchy-t2-hq/all_worktrees/main`
     and every member's default branch under `deny_write`.
   - `bench session list` lists this session.
   - `systemctl --user is-active kait2en-sync.timer` is `active`.
   - `herdr-commands list | jq '.[] | select(.name == "New T2 change")'`
     shows:
     - `command` is `bench-session-open` and `mode` is `steps`.
     - `prompts` are `Session name` (`ask`), then `Agent` (`choose`) from `agy`,
       `claude`, `codex`, with `skipIf` `["--probe", "omarchy-t2-hq", "$name"]`.
     - `args` is `["omarchy-t2-hq", "$name", {"flag": "--agent", "value": "$agent"}]`.
   - `bench-session-open --probe omarchy-t2-hq "$BENCH_TOPIC"` prints this session's
     agent and exits 0; with a topic no session has, it prints nothing and exits 1.

7. **Swapping and handoff.** `bench session handoff --path` prints the
   session's private handoff path, and you can read and write it. In a
   disposable session, check `bench agent swap <agent>` and Herdr's HQ menu
   entries start the selected agent with `$BENCH_SESSION_ID` and its
   permissions. Check returning to an agent resumes its own conversation and
   `--fresh` starts one. Verify a nonempty checkpoint is referenced, and
   `--no-handoff` skips it.

What only the user sees, so ask them: did the agent ask to trust the folder
when this session opened, and does closing its space and running
`stc <topic>` again resume this conversation?
