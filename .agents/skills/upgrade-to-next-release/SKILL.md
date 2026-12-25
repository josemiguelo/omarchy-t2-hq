---
name: upgrade-to-next-release
description: >-
  Plan and execute an Omarchy stable release upgrade for this T2 MacBook setup
  (t2-arch-packages, the omarchy and omarchy-iso forks, .dotfiles, live machine,
  and omarchy-t2-hq docs). Use when upgrading to a new Omarchy release, auditing
  existing T2/Omarchy customizations against an upcoming release, or preparing
  DKMS packages and fork rebases for a new Omarchy version.
---

# Upgrade to Next Omarchy Release

Run a structured, clash-free upgrade of `t2-macbook-omarchy` and all associated
repos (`t2-arch-packages`, `omarchy` fork, `omarchy-iso` fork, `.dotfiles`,
`omarchy-t2-hq`) to a target Omarchy release.

## Hard Rules

- **Strictly read-only investigation first ("Findings first"):** During Phase 1,
  do not edit files, create worktrees/branches/commits, build packages, or run
  `omarchy update`. The only allowed repo state operation is `git fetch` on
  upstream clones/remotes. Never checkout tags in read-only upstream clones;
  always inspect with `git show <ref>:<path>`, `git log`, and `git diff`.
- **Gated execution:** After Phase 1, report findings and recommendations, then
  break the work into numbered steps. Before starting each step, explain what it
  will do and wait for the user's go-ahead.
- **Worktrees and viewer tabs:** Follow `docs/worktrees.md` for every touched
  repo — never edit main checkouts, and open a `nvim -c G` viewer tab/window for
  each feature worktree as soon as it is created (`$T2_HQ_MUX`, `$TMUX`,
  `$HC_TERMINAL_ID` + `herdr-app ls`, or Rex). Read each repo's `AGENTS.md` or
  `CLAUDE.md` before the first edit there.
- **Idle priority & battery check:** Run heavy builds (`makepkg`,
  `t2-dkms-guard`, `make`, `omarchy-iso-make`) with `nice -n 19 ionice -c3`.
  Check AC power (`/sys/class/power_supply/*/online`) and warn before a long
  build on battery.
- **Owner runs privileged/publish commands:** Prepare and guard-check commands
  requiring `sudo`, `omarchy update`, `publish.sh`, `gh release upload`, or
  `pacman -U`, then hand over copy-pasteable commands and verify afterward.
- **Explicit git actions only:** Run `git commit`, merge, or push only when the
  user explicitly asks in that turn.

---

## Phase 1 — Read-Only Investigation

### 1. Capture Live Machine & Repo Baseline

- Installed versions (note: `/usr/share/omarchy/version` is a static placeholder
  in Omarchy 4.x; `pacman -Q omarchy` is authoritative):
  - `uname -r`
  - `pacman -Q omarchy omarchy-settings linux-omarchy linux-omarchy-headers t2-mac t2-mac-hybrid t2-dkms-guard` plus all `t2-*` / `apple-*` / `linux-apfs-rw-dkms` packages.
  - `dkms status`, `/etc/limine-entry-tool.d/`, `/proc/cmdline`, latest markers
    in `~/.local/state/omarchy/migrations/`.
- Read `docs/status.md`, `docs/facts.md`, `docs/iso.md`, and `docs/worktrees.md`
  in `omarchy-t2-hq`.

### 2. Inspect Live Channel DB (Not Just Git Tags)

An Omarchy point release can bundle a `linux-omarchy` kernel bump or
Hyprland/Quickshell/WirePlumber rebuild that git tags alone do not show. Stream
the live `stable` repo DB in memory:

```bash
curl -fsSL https://pkgs.omarchy.org/stable/x86_64/omarchy.db | bsdtar -tf - | \
  grep -E '^(omarchy-[0-9]|omarchy-settings-|linux-omarchy-|hyprland-|quickshell-|wireplumber-|limine)' | grep '/$'
```

Compare every returned version against `pacman -Q`.

### 3. Fetch & Diff Upstream Repos (Read-Only)

- **`omacom/omarchy`** (`~/Repos/gh/omacom/omarchy`): `git fetch --tags origin`,
  inspect full log and diff across `v<current>..v<target>` (including every
  intermediate release).
- **`omacom/omarchy-pkgs`** (`~/Repos/gh/omacom/omarchy-pkgs`): `git fetch
  origin`, read `origin/master:pkgbuilds/omarchy/PKGBUILD` (`pkgver`, `_commit`)
  and `origin/master:pkgbuilds/linux-omarchy/PKGBUILD` + `config.x86_64`. Also
  find the exact `Release omarchy <target>` commit via
  `git log origin/master -- pkgbuilds/omarchy/PKGBUILD`.
- **Forks' `upstream` remotes:** Fetch tags in `~/Repos/gh/josemiguelo/omarchy`
  and `~/Repos/gh/josemiguelo/omarchy-iso` to check the latest upstream ISO tag.

### 4. Inventory All Existing Customizations

Catalog every customization and configuration across:

1. **`t2-arch-packages`** (`all_worktrees/main`): the 4 in-tree `_kver` DKMS
   packages (`t2-thunderbolt-dkms`, `t2-amdgpu-dkms`, `t2-i915-dkms`,
   `t2-wireless-dkms`), out-of-tree DKMS packages, daemons/units/udev/sleep
   hooks, `t2-omarchy-plugins`, `omarchy-patches.json`, and `bin/kait2en-sync` /
   `bin/omarchy-patch-check`.
2. **`omarchy` fork** (`all_worktrees/t2-kait2en-stable`): base tag/commit,
   commit count, and `git diff --name-only <base>..HEAD`.
3. **`omarchy-iso` fork** (`all_worktrees/t2-kait2en`): base tag/commit, commit
   count, and `git diff --name-only <base>..HEAD`.
4. **`.dotfiles`** (`all_worktrees/master`): `loadouts/t2/` AND all general
   Omarchy/Hyprland/Superwhisper loadouts.
5. **Live-only drift:** `/etc/limine-entry-tool.d/`, `~/.config/hypr/`,
   `~/.config/omarchy/`, `~/.config/wireplumber/`.

### 5. Two-Layer Kernel & DKMS Check (Whenever `linux-omarchy` Moves)

1. **Patch audit:** Run
   `bin/omarchy-patch-check --repo ~/Repos/gh/omacom/omarchy-pkgs --ref origin/master`.
   - Review every new/edited patch touching the 4 `_kver` packages' paths, every
     new/edited patch touching `include/`, and every `config.x86_64` change
     (especially `CONFIG_MODULE_SIG_FORCE` / lockdown).
   - Check `git show` for patches that may use non-`a/`/`b/` mnemonic prefixes
     (`i/`/`w/`) or unexpected paths.
   - Check `kait2en-sync` timer/cache health (`~/.cache/t2-arch-packages/headers/`
     and `systemctl --user status kait2en-sync.service`) to catch silent failures.
2. **Header ABI diff:** Diff `include/` between running
   `/usr/lib/modules/$(uname -r)/build/include/` and cached/fetched incoming
   `linux-omarchy-headers-*.pkg.tar.zst` against symbols used across `/usr/src/*`
   — covering both the 4 in-tree `_kver` packages and all out-of-tree/Arch DKMS
   modules (including `linux-apfs-rw`).
   - Remember: if the incoming kernel still matches `BUILD_EXCLUSIVE_KERNEL`,
     `t2-dkms-guard` will attempt to compile the old `_kver` sources against the
     new headers and abort `omarchy update` on any ABI break.

### 6. Migration & Userland Clash Triage

- List every migration added or changed in `v<current>..v<target> -- migrations/`.
- Filter out migrations gated to non-matching hardware (`omarchy-hw-*`, DMI,
  PCI IDs), RAM thresholds, or absent files.
- Trace every remaining migration line-by-line against live `/etc/`,
  `~/.config/`, and `.dotfiles` (watch for WirePlumber/PipeWire restarts vs
  `t2-dsp`, `omarchy-update-keyring` vs third-party keyrings, Wi-Fi powersave
  allowlists vs `brcmfmac`/`awdl0`, GPU-order/initramfs drop-ins vs `t2gmux`,
  lid-switch/logind drop-ins, PAM/PATH changes, Superwhisper preferences).
- Check `shell/`, `default/hypr/`, and `bin/` diffs against `t2.panel` (`Panel`
  properties/methods, widget IDs, bar anchors) and `.dotfiles` bindings/widgets.

### 7. Fork Rebase Dry-Check

For both `omarchy` and `omarchy-iso`, intersect the fork's modified file list
(`git diff --name-only <fork-base>..HEAD`) with upstream's modified file list
(`git diff --name-only <old-upstream>..<new-upstream>`), and inspect exact line
ranges for every overlapping file to predict conflicts before creating worktrees.

### 8. Report Findings & Wait

Present a concise, evidence-backed report with exact commit hashes, package
versions, and clickable `file://` links:

- **Headline blockers & surprises** (especially kernel/DKMS compile blockers,
  tooling bugs, behavioral migration heads-ups).
- **Classification table** grouped by repo (`t2-arch-packages`, `omarchy` fork,
  `omarchy-iso` fork, `.dotfiles`, live-only drift) marking every item as:
  - **Keep as is**
  - **Remove** (superseded/fixed upstream — cite exact commit/file)
  - **Needs rework** (explain exact clash/drift and rework needed)
- **Open decisions** (single-pass vs `IgnorePkg` kernel hold, optional patches
  to carry, whether to rebase forks / build ISO now, live drift cleanup).
- **Numbered step-by-step plan**, then wait for approval and per-step go-ahead.

---

## Phase 2 — Gated Execution

Explain each step and get user go-ahead before starting it.

### Step A — Prepare `t2-arch-packages` (When Kernel or Packages Need Updates)

1. Create feature worktree `update-omarchy-<ver>` from `main` and open viewer
   tab `t2pkgs <feature>` (`docs/worktrees.md`). Read `CLAUDE.md` first.
2. Vendor carried `omarchy-*.patch` sections verbatim under each package's paths
   (strip `index` lines; keep upstream diff headers so `omarchy-patch-check`
   matches). Update `omarchy-patches.json` (`omarchy_pkgs_reviewed`,
   `linux_omarchy_pkgver`, `reviewed_patches`, `carried`, `ignored`) and verify
   `bin/omarchy-patch-check --repo ~/Repos/gh/omacom/omarchy-pkgs --ref origin/master`
   exits `0`.
3. Download the new `linux-<kver>.tar.xz` into `~/.cache/t2-arch-packages/src/`,
   verify its `b2sum` against `origin/master:pkgbuilds/linux-omarchy/PKGBUILD`,
   and record its `sha256sum` + `_kver` in all 4 `_kver` PKGBUILDs.
4. Run `makepkg -d -o --noconfirm` (`prepare()` only, with local `KAIT2EN_GIT`
   and `SRCDEST`) on every updated `_kver` package:
   - **Zero fuzz allowed** (`CLAUDE.md`). Never take a fuzz-applied hunk.
   - When a KaiT2en/local patch conflicts with an upstream kernel/Omarchy patch,
     check whether upstream moved or absorbed part of the logic before rebasing
     by hand (e.g., `0590-thunderbolt-updates` moving Apple links into `pci.c`).

### Step B — Build & Guard-Test DKMS Packages

1. Check AC power (`/sys/class/power_supply/*/online`, `BAT0/capacity`); warn
   the user if on battery before starting.
2. Build updated packages at idle priority (`nice -n 19 ionice -c3 makepkg -d -f --noconfirm`)
   into `~/.cache/t2-arch-packages/<feature>/pkgs` (remove any `*-debug-*`).
3. Stage the new packages' `usr/src/*` plus all installed out-of-tree
   `# t2-arch-packages` directories from `/usr/src/*` into a temp `dkms-src`
   folder, and run `t2-dkms-guard` at idle priority against the incoming
   `linux-omarchy-headers-*.pkg.tar.zst`. Every KaiT2en module must report `ok`.
4. Also compile-test Arch's `linux-apfs-rw` (`/usr/src/linux-apfs-rw-*`) against
   the extracted headers — run its `PRE_BUILD` script (`sh genver.sh`) first so
   `version.h` exists.

### Step C — Publish Packages & Upgrade the Live Machine (Owner-Run)

1. Re-check live `pkgs.omarchy.org/stable/x86_64/omarchy.db` to confirm `stable`
   did not move since Step A.
2. Run `~/.cache/t2-arch-packages/publish.sh --check <built pkgs>` (`guard: ok`).
3. Hand the owner copy-pasteable commands:
   - Publish: `~/.cache/t2-arch-packages/publish.sh <built pkgs>`
   - Wait for GitHub CDN propagation (~30–60 s) by polling
     `https://github.com/josemiguelo/t2-arch-packages/releases/download/repo/t2-arch-packages.db`
     until the new package version appears.
   - Any agreed pre-update cleanup (e.g., removing stale drop-ins) followed by
     `omarchy update`.
4. **Pre-reboot safety check** (before advising reboot):
   - Verify `pacman -Q` shows target `omarchy`, `omarchy-settings`,
     `linux-omarchy`, `linux-omarchy-headers`, and updated T2 DKMS packages.
   - Verify `dkms status` shows all module sets `installed` for the new kernel
     (especially `apple-t2-bridge`, `t2gmux`, `t2_precision_trackpad`).
   - Verify `/etc/limine-entry-tool.d/` and `/var/log/pacman.log` confirm
     `Initcpio image generation successful`, `Unified kernel image generation
     successful`, and `Updated: /boot/limine.conf`.
5. **Post-reboot verification** (verify by effect, not just units):
   - `uname -r`, `/proc/cmdline`, `t2-kernel-args --check`.
   - `modinfo -n` for `apple_t2_bridge`, `t2gmux`, `amdgpu`, `i915`,
     `thunderbolt`, `brcmfmac`, `btbcm`, `t2smc`, `t2smp`,
     `t2_precision_trackpad`, `t2_trackpad_actuator`, `t2bdrm` all under
     `/lib/modules/<new-kver>/updates/dkms/`; `apple_gmux` absent from `lsmod`.
   - `systemctl --failed` and `systemctl --user --failed` both 0; all T2 system
     and user services `active`.
   - Radeon `0000:03:00.0` `runtime_status=suspended` (`D3cold`); Titan Ridge
     root ports under `/sys/bus/pci/drivers/thunderbolt-apple-power/`
     `runtime_status=suspended`.
   - `wpctl status`: `audio_effect.t2-161-speakers` and `audio_effect.t2-161-mic`
     active defaults (`*`).
   - `BAT0/charge_control_end_threshold`, Wi-Fi interface up,
     `/run/t2-touchid/reader` `ready`, new migration markers present.
   - Ask the owner to test lid-close S3 sleep/wake.

### Step D — Rebase `omarchy` Fork

1. Read `omarchy/AGENTS.md`. Create feature worktree from `t2-kait2en-stable`
   and open viewer tab `omarchy <feature>`.
2. Fetch `upstream --tags` and rebase onto the target release commit
   (`git rebase --onto <target-commit> <old-base>`).
3. Inspect every file touched by both upstream and the fork even if git merged
   without conflicts.
4. Run focused shell tests (`test/shell.d/hibernation-setup-test.sh`,
   `test/shell.d/keyboard-toprow-test.sh`, `test/shell.d/pacman-templates-test.sh`),
   writing full output to `/tmp/<test>.log` per `omarchy/AGENTS.md`.

### Step E — Rebase `omarchy-iso` Fork

1. Create feature worktree from `t2-kait2en` and open viewer tab
   `iso <feature>`.
2. Fetch `upstream --tags` and rebase onto the latest upstream ISO release tag.
3. Update `README.md`'s pinned `omarchy-pkgs` commit to the `Release omarchy
   <target>` commit from `omarchy-pkgs`.
4. Run unit tests:
   - `bash test/unit/required-packages-test.sh`
   - `python3 -m unittest test/unit/test_kernel_selection.py test/unit/test_hardware_keyrings.py -v`
5. Ask whether to also build and fake-T2 VM test the ISO (`docs/iso.md`).

### Step F — Update `.dotfiles` (If Needed) & `omarchy-t2-hq` Docs

1. If Phase 1 identified `.dotfiles` items to remove or rework, create a
   `workmux` feature worktree (`loadouts <feature>`), follow `.dotfiles`'
   `AGENTS.md` (compile lock + type-check if manifests changed), and verify.
2. Open viewer tab `t2hq <feature>` for this `omarchy-t2-hq` worktree if not
   already open, and update:
   - `AGENTS.md`: latest `omarchy-iso` release tag.
   - `docs/iso.md`: new `omarchy-pkgs` commit and ISO release tag.
   - `docs/status.md`: new dated section at the top recording the upgrade,
     findings/fixes, live verification (including sleep/wake), and fork rebases.
   - `docs/facts.md`: any new durable Omarchy/T2 facts discovered.
3. Remind the user of all open feature worktrees ready for commit / merge /
   push (noting `--force-with-lease` for the rebased `omarchy` and `omarchy-iso`
   forks when they ask to finish).
