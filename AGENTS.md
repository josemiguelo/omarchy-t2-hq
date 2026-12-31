# omarchy-t2-hq

The home repo for agents working on T2 Macs on Omarchy: Omarchy's stock
kernel, `linux-omarchy`, with [KaiT2en](https://github.com/kaiT2en/KaiT2en-Fedora)'s
T2 drivers built by DKMS, instead of `linux-t2`. The owner runs it on a
MacBookPro16,1 (16" 2019, T2) named `t2-macbook-omarchy`, on Omarchy's
**stable** channel, beside macOS. Every session starts here, in this repo's
main checkout, which it only reads: `bench session open <topic> --home
omarchy-t2-hq` opens it (see "The session").

The work itself happens in the repos below, never in their main checkouts: a
**feature** is one named change, and in every repo it touches it is a git
branch of that name checked out in its own git worktree of that name (the
**feature worktree**), where all its edits are made. This repo holds only
what the repos share: where each repo is, which one a request belongs to,
the project's rules, how a change crosses them, and the project's status and
roadmap. The general rules and the project's rules below hold everywhere;
what's true of one repo stays in that repo: **read a repo's `AGENTS.md` or
`CLAUDE.md` before your first edit there**. Every worktree you
edit—including the session's `omarchy-t2-hq` worktree, when it has one—must
have its user window/tab open (`docs/worktrees.md`, step 3); this is non-negotiable, and
if it was closed, reopen it whenever you make a change.

## The session

A session is one topic in this home, `omarchy-t2-hq/<topic>`, and
[bench](https://github.com/josemiguelo/bench) keeps track of it: its Herdr
space (of the same name, its windows are tabs), its agent's conversation and
its worktrees. It opens with `bench session open <topic> --home omarchy-t2-hq`,
`stc <topic>` in the shell, or "New T2 change" in Herdr's palette;
opening it again shows its space, or makes it anew with its agent back in its
conversation.

`bench session inspect` says which session you're in, its agent and its
worktrees; `bench session list` lists them all. An agent bench launched has
`$BENCH_SESSION_ID` (`omarchy-t2-hq/<topic>`), `$BENCH_HOME`, `$BENCH_TOPIC` and
`$BENCH_RUN_ID`. Without them bench goes by the Herdr space your terminal is
in; it never guesses from the folder or branch.

You start in **the home's main checkout**,
`~/Repos/gh/josemiguelo/omarchy-t2-hq/all_worktrees/main`, which every session reads and none edits: never write or commit there. Each
repo you change, this one too, gets a feature worktree of the topic's name,
which the session keeps track of (`docs/worktrees.md`):

- a repo below: `bench session add-repo <member>`
- this repo: `bench session add-repo --self`, before the first edit of its
  docs or permissions
- a worktree that exists already: the same with `--adopt`

`herdr-app` controls spaces and tabs, and `hc` the terminals in them
(`$HC_TERMINAL_ID` is yours). Global `SessionStart` hooks (`.dotfiles`'
`herdr-agent-hooks` calling `herdr-agent-context`) load the `herdr-core`
skill, `hc --skill` and `herdr-app --skill` into your context at startup;
read `hc --skill` or `herdr-app --skill` only if they aren't already in
context. `herdr-app commands` lists exact command names and arguments and
`herdr-app ls` prints space, tab and pane IDs — fetch what you need together
(`herdr-app` isn't on a sandboxed shell's `PATH`, so each extra call costs a
retry).

Sub-agents, background tasks and long commands always run with `hc`.

**Permissions** come from bench each time it launches an agent: no writes in
this home's main checkout or in a member's protected branches, writes in the
topic's worktrees, plus `[home.permissions]` in `.bench.toml`. `bench agent
permissions` shows what the session's agent gets. An agent keeps the rules it
started with: after a change, open or swap again.

- **Claude Code and `agy`** get the paths and the commands. When `agy`'s
  terminal sandbox is enabled, pass `BypassSandbox: true` on the first attempt
  for the allowed commands that need a host socket, the network or another
  repo, rather than failing sandboxed first: `bench`, `hc`, `herdr-app`
  (except `--skill` and `commands`), `git` writes/remotes in sibling repos
  (`add`, `commit`, `stash`, `merge`, `rebase`, `worktree`, `branch -d`,
  `fetch`, `pull`, `push`), `loadout` (`--repo`,
  `repo compile`, `chezmoi diff`, `config apply`, `script`, `bun`,
  `machine`).
- **Codex** gets the paths, for its sandbox, shell commands included. bench
  can't give it commands: the ones it runs outside the sandbox without asking
  are in `.codex/rules/session.rules`, which doesn't list `bench` yet, so it
  asks.

The permission files from before bench stay while it's being tried out:
`.claude/settings.json` still applies to Claude Code on top of bench's rules;
nothing reads `.agents/permissions.json` and `.codex/permissions.json`. A new
rule goes in `.bench.toml`. The `SessionStart` hooks of that time still print
`T2_HQ_SESSION=(unset)`: ignore it.

## Swapping agents

Before swapping or when nearing a quota limit, write a private checkpoint at
the path `bench session handoff --path` prints: objective, decisions,
worktrees, tests and next steps. Keep secrets out. `bench session handoff`
says whether there is one, `bench session handoff --clear` removes it.

Quit the agent, then run `bench agent swap <agy|claude|codex>` in a shell of
the session's space, or pick an HQ entry of Herdr's `+` menu. A returning
agent resumes its own conversation; `--fresh` starts a new one. A swap points
the agent to a nonempty checkpoint; `--no-handoff` skips it.

## The repos

One entry per repo: what it is, where it lives, how it's cloned.
`.dotfiles`' `bare-repos` and `kait2en-dev` scripts (machine
`t2-macbook-omarchy`) recreate all of them on a fresh install, with the
signing key from 1Password (item `kait2en`, Personal vault) and the daily
`kait2en-sync.timer`.

The owner's (bare clones, worktrees in `all_worktrees/<branch>`; the main
checkout is the default branch's worktree, feature worktrees go beside it,
and the bare repo is two folders up):

- **t2-arch-packages** (the PKGBUILDs, the signed pacman repo, release tag
  `repo`; `bin/kait2en-sync`, `bin/omarchy-patch-check`; the user docs:
  README, `docs/packages.md`, `docs/omarchy-integration.md`,
  `docs/maintaining.md`):
  `~/Repos/gh/josemiguelo/t2-arch-packages/all_worktrees/main`. Its
  `CLAUDE.md` holds what's true of the packages: read it before the first
  edit there.
- **omarchy** (the fork of Omarchy; its only branch, the default, is
  `t2-kait2en-stable`: `install/hardware/apple/fix-t2.sh`, which installs the
  packages, initramfs, kernel arguments and the Wi-Fi firmware service;
  `install/hardware/pacman.sh`, which adds the repo; the manual):
  `~/Repos/gh/josemiguelo/omarchy/all_worktrees/t2-kait2en-stable`, with
  `upstream` = `omacom/omarchy`, push disabled. Its `AGENTS.md` is Omarchy's
  own and stays as upstream's (the fork is rebased at every release): follow
  it for code in that tree; what's T2 about the fork is here.
- **omarchy-iso** (the fork of the ISO builder; branch `t2-kait2en`: the
  installer picks `linux-omarchy` on T2, the build trusts the repo key, the
  installer populates hardware keyrings in a transient unit):
  `~/Repos/gh/josemiguelo/omarchy-iso/all_worktrees/t2-kait2en`, with
  `upstream` = `omacom/omarchy-iso`, rebased onto upstream's ISO release
  tag at each Omarchy release (`v1.3.1` for 4.6.3); its own test harness runs
  the ISO tests. Also `all_worktrees/quattro`, a copy of upstream's, never
  edited. No `AGENTS.md`.
- **.dotfiles** (the machine side: `loadouts/t2/`, the T2 setup and
  scripts; `loadouts/repos/.loadout/kait2en-dev.ts`, this dev setup;
  `docs/t2-macbook.md`, the machine's companion doc): a bare clone in
  `~/Repos/gh/josemiguelo/dotfiles` (in `~/.local/share/chezmoi` until
  2026-12-08), whose main checkout, `all_worktrees/master`, is chezmoi's
  source and what this machine applies. Its own `AGENTS.md` and
  `docs/worktrees.md` say how it's worked on (bench worktrees beside
  `master`, `all_worktrees/<feature>`).

Upstream, read-only (plain clones; read them, never edit or push):

- **KaiT2en** (the drivers and tools): `~/Repos/gh/kaiT2en/KaiT2en-Fedora`.
  `kait2en-sync` reads it.
- **omarchy-pkgs** (Omarchy's package recipes: the stable `_commit` in
  `pkgbuilds/omarchy/PKGBUILD`, `linux-omarchy`'s PKGBUILD and patches):
  `~/Repos/gh/omacom/omarchy-pkgs`. Read what's current from its
  `origin/master` (`git show origin/master:<path>`, after a fetch), never
  from the working tree, which nothing updates; an ISO builds from a
  clone pinned to the release (`docs/iso.md`).
- **Omarchy upstream** (release diffs, migrations, shell QML):
  `~/Repos/gh/omacom/omarchy`, a plain https clone of
  `https://github.com/basecamp/omarchy.git`, default branch `quattro`,
  releases tagged `vX.Y.Z`. Read it after `git fetch --tags origin`, with
  `git show <tag>:<path>`, never by checking tags out.
- **libvfio-user** (the fake T2 hardware of the ISO tests, built):
  `~/Repos/gh/nutanix/libvfio-user`.

## Where a request goes

| The request is about… | Repo |
|---|---|
| a T2 package: a driver, a daemon, a tool, its tab in the T2 panel, the pacman repo, KaiT2en updates | `t2-arch-packages` |
| what an Omarchy install does on a T2 Mac: `fix-t2.sh`, the repo in `pacman.sh`, services a feature needs | the omarchy fork |
| building or testing the ISO | the omarchy-iso fork (and see `docs/iso.md`) |
| one machine's preferences: the charge limit, key swaps, picking Hybrid once, Touch ID's finger | `.dotfiles` (`loadouts/t2/`) |
| how these agents work: this file, its docs, the session's permissions | `omarchy-t2-hq` |

A message starting with a repo and a colon goes there, no guessing:
`packages:`, `omarchy:`, `iso:`, `dotfiles:`, `hq:`; the rest is the task.
Unsure which repo, or a request that spans several: say which you'd touch
and ask first.

## General rules

These hold in every repo above. The repos' own `AGENTS.md` and `CLAUDE.md`
add only what's true of that repo.

- **Git**: run `git commit` or `git push` only when the user explicitly asks
  in that turn, never from "go" or a finished task. Commits follow the
  existing style: short, lowercase, imperative, why over what. A push
  pushes the current branch, within what `docs/worktrees.md` allows each
  repo.
- **Public repos**: `t2-arch-packages`, the two forks, `.dotfiles` and this
  one are public, and so is their history. Nothing in them names the
  owner's employer, its clients or their tools, a work machine or its
  hostname. No secret goes into any repo (the signing key and its
  passphrase are in 1Password).
- **Explicit over implicit** at every design fork: no auto-detection, no
  fallbacks, no heuristics; errors over guesses. A question ("is this ok?")
  means assess first and propose, don't jump to code.
- **Linux AND macOS** where a repo runs on both (`.dotfiles`): macOS ships
  BSD tools: no `\|` in a BRE (`sed -nE` with `|`); `cat -A`, bare `sed -i`,
  `timeout` and GNU `readlink -f` are absent or differ; `script` takes its
  arguments the other way round; `printenv` takes one name. The T2 repos
  themselves run on Arch only.
- **Writing style** everywhere (comments, docs, READMEs, agent files):
  succinct, direct, present tense, no important detail dropped. The user
  docs for other T2 owners are in plain language (t2-arch-packages'
  `CLAUDE.md`, "The docs are split by reader").

## The project's rules

- **Software goes in packages, settings in the fork, preferences in the
  dotfiles** (the owner, 2026-11-16, sharpened 2026-11-17). Sleep hooks,
  udev rules, units, watchers and uwsm env snippets ship with a package;
  enabling a service a feature needs is the fork's `fix-t2.sh`, never the
  dotfiles' (a VM install once showed Sidecar dead on a fresh install
  because only the dotfiles enabled `t2-ave`); something per user goes in
  `t2-omarchy-setup` (a package). The dotfiles keep only preferences,
  options and per-person setup. Ask of each piece "would another T2 owner
  need this?": if so, it's the fork's or the packages'.
- **Every package a T2 Mac should have is a dependency of `t2-mac`** (or
  `t2-mac-hybrid` for the dual-GPU models): the fork's `fix-t2.sh`
  installs only those two, and the dotfiles list no T2 packages. A new
  package joins `t2-mac` with a `pkgver` bump, published after the package;
  `fix-t2.sh` only runs at install, so what an installed Mac needs too also
  goes in the dotfiles' `t2-*` scripts.
- **Nothing goes upstream.** It's a personal project: the fork keeps one
  branch, and KaiT2en's README rejects AI-written PRs and issues, so
  anything for KaiT2en is the owner's to write. KaiT2en's trademark forbids
  its name or logo on published forks: keep them out of repo names, package
  names, ids and code (attribution stays: the license requires it). No
  owner's name in plugin ids or code either.
- **Building is allowed, at idle priority.** The owner's Claude Code user
  settings allow `makepkg`, `cargo build` and `make`. Run every heavy build
  (makepkg, DKMS and guard tests, `kait2en-sync kernel`, cargo,
  `omarchy-iso-make`) as `nice -n 19 ionice -c3 <command>`: at normal
  priority they made the desktop sluggish (2026-11-19); say so before a long
  build on battery.
- **The owner runs what needs privileges or publishes.** For sudo, a device
  (writing the ISO to a stick), `pacman -U`, a `needs_sudo` loadout script,
  `gh release upload`/`delete-asset`, the release's `repo-add` or
  `docker stop`: prepare and check it, hand over one copy-pasteable command
  (a script file if it would wrap), and verify after they report. Never
  type it into their terminals (`hc send`, `hc keys`).
- **Findings first.** After an investigation, report and recommend, then
  wait: no notes, commits or pushes in the same step (2026-11-15).
- **Clone with `gclone`** (`~/.config/zsh/plugins/repos/repos.plugin.zsh`)
  into `~/Repos/<host>/<owner>/<repo>`; non-interactively
  `zsh -c 'source …; gclone <url> </dev/null'`. No GitHub forks or
  publishing unless asked.

## How the repos depend on each other

- **The fork sits on Omarchy's stable release**: the T2 commits on the
  commit Omarchy's stable package is built from (the `_commit` in
  omarchy-pkgs' `pkgbuilds/omarchy/PKGBUILD`, read from `origin/master`),
  rebased onto the next one at each release, before an ISO. Upcoming
  upstream changes are watched through `upstream/quattro` (its
  migrations), not a branch.
- **An installed Mac never runs the fork's migrations**: it follows
  upstream's stable channel after the first `omarchy update`. What an
  installed Mac needs from a change ships in a package (its install
  script) or the dotfiles' `t2-*` scripts.
- **The ISO** is built in the omarchy-iso fork from the omarchy fork's
  worktree and an omarchy-pkgs checkout, and tested with libvfio-user:
  `docs/iso.md`.
- **linux-omarchy's own patches** on drivers the DKMS packages rebuild are
  tracked in t2-arch-packages (`bin/omarchy-patch-check`,
  `omarchy-patches.json`) against omarchy-pkgs' `origin/HEAD`.
- **The dotfiles' `t2-*` scripts** and `docs/t2-macbook.md` follow what the
  packages and the fork do. A `.dotfiles` manifest change (`machines/`, a
  `*.loadout.ts`) also makes the lock of `.dotfiles`' private child repo,
  on another machine, stale: once it's merged, the child is recompiled and
  its lock committed, as its own `AGENTS.md` says, or that machine's
  loadout refuses to run.

## Open issues

None (2026-12-08).

## More, when the task needs it

- Feature worktrees in these repos: making one, the user's window on it,
  how each repo is merged and pushed, finishing a feature, abandoning or
  repairing a session: `docs/worktrees.md`.
- Upgrading this T2 Mac and its repos to the next Omarchy release (read-only
  clash audit, DKMS kernel prep, publish/upgrade, fork rebases): skill
  `upgrade-to-next-release` (`.agents/skills/upgrade-to-next-release/SKILL.md`,
  linked into `.claude/skills/`).
- Building and testing the ISO: `docs/iso.md`.
- What a session should find, to run after a change to omarchy-t2-hq,
  bench or the session's permissions, or when the user asks for
  the checks: `docs/checks.md`.
- What the last reinstall and ISO showed, and what's left to check:
  `docs/status.md`.
- What's done, what's next and what's not being done, in order of value:
  `docs/roadmap.md`.
- Facts about Omarchy, the fork and installs that cost time to learn:
  `docs/facts.md`. The drivers' and packages' own are in t2-arch-packages'
  `CLAUDE.md`.
- The machine: `.dotfiles`' `docs/t2-macbook.md`. How the fork's install,
  the running system and updates fit together, for T2 owners:
  t2-arch-packages' `docs/omarchy-integration.md`.
