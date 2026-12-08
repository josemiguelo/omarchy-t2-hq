# Status

Where the project stood at its last reinstall and ISO, kept as it was
written: dated, so check anything here against the repos before relying on
it. Moved from t2-arch-packages' `CLAUDE.md` on 2026-12-02.


Reinstalled on 2026-11-11 from a `--stable` ISO built from both `t2-kait2en` branches (the
omarchy fork's `t2-kait2en-stable`), **into free space beside macOS** (p2 macOS APFS kept,
p3 `OMARCHY_EFI`, p4 LUKS + btrfs), on stock `linux-omarchy` 7.2.15 with every KaiT2en DKMS
module built; `linux-t2` is not installed. Every installer phase finished, the `@factory`
snapshot included, and the dotfiles' bootstrap has run. The three bugs the 2026-11-10 install
found (`fix-fkeys.sh`'s `/sys` write and `omarchy-toprow.conf`, the Wi-Fi unit's
`modprobe -r`) are fixed in the fork and didn't come back.

**Checked on the first boots:**
1. Wi-Fi: ✓ on the very first boot. `t2-wifi-firmware.service` fetched the firmware and
   `t2-wifi-reload` brought the card up (the 2026-11-11 first-boot bug is fixed). Bluetooth ✓:
   the Keychron K15 Max and MX Master 3 connect, no "unknown advertising packet type".
2. Internal keyboard, trackpad (with its Force Click device), Touch Bar and T2 audio sinks
   are up on their drivers; multitouch and Force Click not re-tested after this install.
3. Deep sleep: ✓, wakes in ~1 s (owner-tested).
4. Fans: `t2-fan-control` active, 80 °C target; idle fine, not yet tried under load.
5. Charge limit: 85% (the dotfiles' `t2-charge-limit`), with this repo's `t2-smc-control`
   (published 2026-11-12) and its `t2-smc-gaugingd` lifting it for calibration charges.
6. `loadout status`: every T2 item done; pending only what's by hand (`surfingkeys`,
   `android-sdk`).
7. The first `linux-omarchy` upgrade through `t2-dkms-guard`: not yet.

**Fixed after the install** (dotfiles, and the fork's `t2-kait2en-stable`, not yet in an ISO):
NetworkManager retried DHCP every 45 s on the T2's internal
USB network link (`05ac:8233`), now unmanaged by a udev rule; `t2-smc-control` installed and its
daemon enabled by `fix-t2.sh`; `t2-dsp` (speaker DSP). In the dotfiles only: 1Password's own "Start at login" entry
dropped the scale flag at every start (login startup is loadout's now), and `rtkit` was
missing, so PipeWire had no realtime threads (Omarchy lists it for aarch64 only).

Watch: `amdgpu … Fence fallback timer expired on ring sdma0` (twice on 2026-11-12), with the
dGPU power work below.

**ISO rebuilt 2026-11-12** from `t2-kait2en-stable` (`omarchy-2026.11.12-x86_64-local-stable.iso`):
stable (`omarchy-settings`), every T2 package in the offline mirror (but `t2-dkms-guard` 0.1: 0.2
was published after the build fetched; the first `omarchy update` brings it), `fix-t2.sh` the
branch's. The build first failed: a freshly pulled `archlinux:latest` was ahead of the stable
snapshot (OpenSSL 4 against 3.6) and `pacman -Syu` couldn't settle; the omarchy-iso fork's
`builder/build-iso.sh` now runs `-Syuu` so the container also downgrades to the channel. **Fake-T2
test:** install, first boot and the system checks pass; the failed units are the two expected
(`systemd-modules-load`, `t2-wifi-firmware`); three on-screen checks fail, the same on a rerun
(`--reuse-base`): "style submenu is visible" (the menu lands on Trigger), "menu opens on
temporary monitor", "notification content is visible". The fork's diff to the stable commit
touches none of that, and the T2 services wait for hardware the VM lacks, but **no baseline yet**:
build a stock stable ISO from `a948d8a68` and run the same test to see whether upstream fails
them too (the harness is omarchy-iso's newer `quattro`, the tests are the 4.5.0 tree's).

**One branch since 2026-11-12**: this is a personal project and nothing goes upstream, so the
omarchy fork keeps only `t2-kait2en-stable` (its default); `t2-kait2en` (the same commits on
`quattro`, for upstreaming) and the fork's copies of omacom's branches were deleted. Each new
Omarchy stable release means a rebase onto the commit its package is built from, before an ISO.
Upcoming upstream changes are watched through `upstream/quattro` (its migrations), not a branch.
