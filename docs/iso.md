# The ISO

A stable build (`--stable`) of the omarchy fork's `t2-kait2en-stable`, made
in the omarchy-iso fork's `t2-kait2en` worktree. Everything heavy here runs
at idle priority (`nice -n 19 ionice -c3`).

## Before building

1. **The fork is on the current stable release**: `t2-kait2en-stable` holds
   the `_commit` of omarchy-pkgs' `pkgbuilds/omarchy/PKGBUILD` on
   `origin/master` (after `git -C ~/Repos/gh/omacom/omarchy-pkgs fetch`):
   `git -C ~/Repos/gh/josemiguelo/omarchy/all_worktrees/t2-kait2en-stable merge-base --is-ancestor <_commit> HEAD`.
   If not, the fork needs its rebase first (the user's call: it rewrites
   the pushed branch).
2. **The omarchy-pkgs checkout the build reads**: `--local-source` mounts it
   and the build copies `pkgbuilds/omarchy` and `pkgbuilds/omarchy-settings`
   from its **working tree**, which nothing updates. Say which commit it's
   at (`git -C ~/Repos/gh/omacom/omarchy-pkgs log --oneline -1`), how far
   behind `origin/master` it is, and how the two recipes differ
   (`git diff HEAD origin/master -- pkgbuilds/omarchy pkgbuilds/omarchy-settings`),
   and let the user decide which commit to build from before starting.
   Pinning this is an open issue (AGENTS.md).

## Building

In `~/Repos/gh/josemiguelo/omarchy-iso/all_worktrees/t2-kait2en` (about 45
minutes):

```bash
nice -n 19 ionice -c3 bin/omarchy-iso-make --keep-pkg-cache --no-boot-offer \
  --local-source ~/Repos/gh/josemiguelo/omarchy/all_worktrees/t2-kait2en-stable ~/Repos/gh/omacom/omarchy-pkgs \
  --stable
```

The output is `release/*-local-stable.iso`. The omarchy package's version
label is the recipe's, but its files are the worktree's; the ISO's
`omarchy_pkgs_commit` records which omarchy-pkgs commit it used. A freshly
pulled `archlinux:latest` ahead of the stable snapshot once stopped the
build (2026-11-12); the fork's `builder/build-iso.sh` runs `-Syuu` since, so
the container also downgrades to the channel.

## Testing on fake T2 hardware

About 40 minutes:

```bash
VFIO_USER_SERVER=~/Repos/gh/nutanix/libvfio-user/build/samples/gpio-pci-idio-16 \
OMARCHY_PATH=~/Repos/gh/josemiguelo/omarchy/all_worktrees/t2-kait2en-stable \
nice -n 19 ionice -c3 bin/omarchy-iso-test <iso> --fake-pci 106b:1802:088000 --no-preview
```

`--reuse-base --keep-running`, then `ssh omarchy@127.0.0.1 -p 2222` with the
run's `id_ed25519`, keeps the VM up to look around. Expected VM-only
failures: `t2-wifi-firmware` (no macOS volume) and `systemd-modules-load`
(`apple_t2_vhci_hcd`: a fake 106b:1802 has no bridge). QEMU and
libvfio-user's build deps are the machine's `omarchy_iso_test_deps`.

**No baseline yet** for three on-screen checks that failed on the
2026-11-12 build, the same on a rerun: "style submenu is visible", "menu
opens on temporary monitor", "notification content is visible". The fork's
diff to the stable commit touches none of that: build a stock stable ISO
from the same stable commit and run the same test to see whether upstream
fails them too (the harness is omarchy-iso's newer `quattro`, the tests are
the release tree's).

## Writing and installing

The user writes the stick (a device: AGENTS.md, "The project's rules"):
raw, `dd` then a compare, never sparse. Before booting it, check it holds a
stable build: `grep -E '^omarchy(-settings)?(-dev)? ' /run/media/$USER/OMARCHY_*/arch/pkglist.x86_64.txt`
lists `omarchy-settings`, not `omarchy-settings-dev`. The rest of a
reinstall, and what past ones showed, is in `.dotfiles`' `docs/t2-macbook.md`
("Reinstalling"): install **into the free space beside macOS**, whose volume
holds the Wi-Fi firmware.
