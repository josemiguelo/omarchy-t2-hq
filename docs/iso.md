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
2. **The omarchy-pkgs commit the build reads**: `--local-source` mounts a
   checkout and the build copies `pkgbuilds/omarchy` and
   `pkgbuilds/omarchy-settings` from its **working tree**. Build from the
   commit that released the stable version the fork sits on (`git log
   origin/master -- pkgbuilds/omarchy/PKGBUILD`, "Release omarchy X.Y.Z"),
   never the upstream clone's working tree, which nothing updates (it was
   still at 4.5 on 2026-12-08). Make a local clone pinned there, which leaves
   the read-only clone alone and keeps git for the ISO's
   `omarchy_pkgs_commit`:
   ```bash
   git clone -q --shared --no-checkout ~/Repos/gh/omacom/omarchy-pkgs ~/.cache/omarchy-iso/omarchy-pkgs-<commit>
   git -C ~/.cache/omarchy-iso/omarchy-pkgs-<commit> checkout -q <commit>
   ```
   4.6.3 is `469d9e8d2` (`omarchy` and `omarchy-settings` 4.6.3-1); 4.6.1 was
   `851a6d29`; 4.6.0 was `8c263bce`.
3. **The omarchy-iso fork is on that release's ISO tag**: `git -C
   ~/Repos/gh/josemiguelo/omarchy-iso/all_worktrees/t2-kait2en describe --tags`
   starts with it (`v1.3.1` for 4.6.3), and the worktree's `archiso`
   submodule is checked out (`git submodule update --init`).

## Building

In `~/Repos/gh/josemiguelo/omarchy-iso/all_worktrees/t2-kait2en` (about 30-45
minutes; the load average passes 90, and a lost key-release once turned typing
into Super shortcuts, so build when the owner isn't typing):

```bash
nice -n 19 ionice -c3 bin/omarchy-iso-make --keep-pkg-cache --no-boot-offer \
  --local-source ~/Repos/gh/josemiguelo/omarchy/all_worktrees/t2-kait2en-stable ~/.cache/omarchy-iso/omarchy-pkgs-<commit> \
  --stable
```

The output is `release/*-local-stable.iso`. The omarchy package's version
label is the recipe's, but its files are the worktree's; the ISO's
`omarchy_pkgs_commit` records which omarchy-pkgs commit it used. Since
`v1.2.0` the build stops when the finished ISO lacks a package in
`builder/required-packages.sh`: the fork lists its own T2 set there
(`t2-mac` and what `fix-t2.sh` installs beside it) in place of upstream's,
so a change to what `fix-t2.sh` installs changes that list too. A freshly
pulled `archlinux:latest` ahead of the stable snapshot once stopped the
build (2026-11-12); the fork's `builder/build-iso.sh` runs `-Syuu` since, so
the container also downgrades to the channel. `--stable` builds only
`omarchy` and `omarchy-settings` from the checkouts and takes everything else
(the boot packages included) as published on stable; upstream's `--rehearsal`
is the same mechanism on edge.

The fork builds no T2 layer for "Try Omarchy" (the live session from the
stick): upstream makes it by running `fix-t2.sh` with package installs
stubbed, and the fork's ends with `t2-kernel-args`, which that never
installs (the 2026-12-08 build stopped there); its drivers are for
`linux-omarchy` anyway, and the live session runs `linux-t2`. Try on a T2
Mac sets the packages up live instead. `ERROR: the intel-sof-laptop layer
deletes files from the image` is upstream's and doesn't stop the build.

## Testing on fake T2 hardware

About 40 minutes:

```bash
VFIO_USER_SERVER=~/Repos/gh/nutanix/libvfio-user/build/samples/gpio-pci-idio-16 \
OMARCHY_PATH=~/Repos/gh/josemiguelo/omarchy/all_worktrees/t2-kait2en-stable \
nice -n 19 ionice -c3 bin/omarchy-iso-test <iso> --fake-pci 106b:1802:088000 \
  --smbios "manufacturer=Apple Inc.,product=MacBookPro16,,1" --no-preview
```

`--smbios` is needed since 4.6: the installer keeps Macs on Limine by the DMI
maker, so a VM without it installs systemd-boot, which no T2 Mac gets (a
literal comma is `,,`).

`--reuse-base --keep-running`, then `ssh omarchy@127.0.0.1 -p 2222` with the
run's `id_ed25519` (in the run's `test-runs/<iso>-…-hw-<hash>/`), keeps the
VM up to look around; stop it with its QEMU and the `gpio-pci-idio-16`
server. Check inside: `omarchy-boot-backend` says `limine`,
`/etc/limine-entry-tool.d/t2-mac.conf` and the T2 arguments in
`/proc/cmdline`, `t2-mac` and `dkms status`. Expected VM-only failures:
`t2-wifi-firmware` (no macOS volume), `t2-touchbar-session@1000` (no Touch
Bar), and "could not load the APFS driver" in the install log. QEMU and
libvfio-user's build deps are the machine's `omarchy_iso_test_deps`.

**2026-12-25, both forks on 4.6.3 (`v1.3.1`):** built in 21 minutes, tested
in 10. 165 checks passed and the failures were the exact 2026-12-08 / 2026-12-15
baseline (6 upstream stock-ISO checks + `no failed system units` from the 2
VM-only units), none new. In the freshly installed VM: Limine 12.11.3
(`omarchy-boot-backend` = `limine`), `/etc/limine-entry-tool.d/t2-mac.conf` and
all T2 arguments in `/proc/cmdline`, `omarchy` 4.6.3-1, `linux-omarchy`
1:7.3.10-6, `t2-mac` and all 11 single-GPU T2 + APFS DKMS modules installed for
`7.3.10-6-omarchy`, no `linux-t2`, no `t2-mac-hybrid`. The first build attempt
failed in `builder/pacstrap-shim/pacstrap` (`pipewire`: `systemctl: command not
found`; `systemd`: `grep: command not found`) because `aether` 5.1.0-2 landed
on stable after the official 4.6.3 ISO and pulled `webkit2gtk-4.1` -> `pipewire`
-> `systemd` ahead of `base` in the alphabetically sorted `image_packages`;
placing `base` first in `builder/build-root-image.sh` fixed it.

**2026-12-15, both forks on 4.6.1 (`v1.2.0`):** built in 22 minutes, tested
in 10. 165 checks passed and the failures were 2026-12-08's (below), none
new. `v1.2.0` bakes systemd-boot into the image, and the installer did swap
Limine in before `fix-t2.sh` ran (`docs/facts.md`). In the installed system:
Limine 12.11.3, all the T2 arguments in `/proc/cmdline`, `t2-mac` and its
DKMS modules on 7.3.6-17, no `linux-t2`, no TPM and so no TPM2 unlock. The
user units `t2-touchbar-panel` and `t2-touchid-notify` (its `.path` hit the
start limit) failed too: the checks don't look at user units, so whether
that's new isn't known; both run on the Mac.

**2026-12-08, the fork on 4.6 (`v1.1.2`):** 165 of 172 checks passed; the
T2 setup was right (Limine, the arguments, `t2-mac` and its DKMS modules on
7.3.6-15, no `t2-mac-hybrid` without a second GPU). Three browser checks fail
upstream's own way: 4.6.0 installs Google Chrome while its
`test/acceptance.d/system-test.sh` expects Chromium. Upstream's stock 4.6
ISO (`v1.1.2`'s default build, a plain VM, the same tests) fails the same
six: those three, "mozc browser opens", "apps shortcut opens", "CUPS
activates on demand" and "the layout map shows its keys" (167 passed). So
the T2 ISO's only failures of its own are the VM-only units above.

The three on-screen checks that failed on the 2026-11-12 build ("style
submenu is visible", "menu opens on temporary monitor", "notification content
is visible") passed on 2026-12-08, with `v1.1.2`'s harness. The harness is the
fork's own since the rebase; the tests are the release tree's
(`OMARCHY_PATH`).
