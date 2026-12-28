# omarchy-t2-hq

A home repo (the [Home Repo pattern](https://aihero.dev/the-home-repo-pattern))
for the agents that work on T2 Macs on Omarchy: Omarchy's stock kernel with
KaiT2en's T2 drivers built by DKMS. The work happens in the owner's repos
(`t2-arch-packages`, the `omarchy` and `omarchy-iso` forks, and the machine
side in `.dotfiles`), with KaiT2en, omarchy-pkgs, Omarchy and libvfio-user
read as upstream.

`start-t2-change <name>` (from `.dotfiles`) makes a worktree of this repo for
the session, `all_worktrees/<name>` on a branch `<name>` from `origin/main`,
and opens a tmux or Rex session named `<name>` with `agy` running in
it (`-a claude` or `-a codex` for those).
`AGENTS.md` (which Claude Code loads through `CLAUDE.md`) points at each repo
by its real path; nothing is linked or cloned in here.

- `AGENTS.md`: the session, the repos, where a request goes, the project's
  rules and general rules, how the repos depend on each other, open issues.
- `docs/worktrees.md`: feature worktrees in these repos, the user's window
  on each, how each is merged and pushed, finishing a feature, abandoning
  a session.
- `docs/iso.md`: building and testing the ISO.
- `docs/checks.md`: what a session should find, as a checklist it can run.
- `docs/status.md`, `docs/roadmap.md`: where the project stood, and what's
  done, next and not done.
- `docs/facts.md`: facts about Omarchy, the fork and installs.
- `.claude/settings.json`, `.agents/permissions.json` (`agy`),
  `.codex/permissions.json` and `.codex/rules/` (Codex): what a session may
  read and edit without asking.

The user-facing docs, for other T2 owners, are t2-arch-packages' README and
`docs/`.
