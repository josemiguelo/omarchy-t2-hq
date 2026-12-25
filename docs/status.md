# Status

Where the project stood at its last reinstall and ISO, kept as it was
written: dated, so check anything here against the repos before relying on
it. Moved from t2-arch-packages' `CLAUDE.md` on 2026-12-02.

## Omarchy 4.6.3 and linux-omarchy 7.3.10 (2026-12-25)

The Mac is on Omarchy 4.6.3 stable (`omarchy` 4.6.3-1, `omarchy-settings`
4.6.3-1) and `linux-omarchy` 1:7.3.10-6, upgraded in a single `omarchy update`
transaction after moving the four `_kver` DKMS packages to `7.3.10`
(t2-arch-packages `b4d929a`) and publishing them to `[t2-arch-packages]` first.
`t2-dkms-guard` 0.3 checked all 13 KaiT2en modules from the incoming packages,
and `linux-apfs-rw` 0.3.22 built cleanly as well.

**Checked after reboot:** `7.3.10-6-omarchy`; 0 failed system or user units;
every T2/GPU/Wi-Fi/BT/Thunderbolt module loads from `updates/dkms` (`apple_gmux`
absent); stale `/etc/limine-entry-tool.d/resume.conf` removed before the
upgrade so `resume=` is gone from `/proc/cmdline`, `t2-kernel-args --check`
passes; Radeon `0000:03:00.0` suspended in `D3cold`; both Titan Ridge root
ports (`0000:00:01.1`, `0000:00:01.2`) bound to `thunderbolt-apple-power` and
runtime-suspended (`D3hot`); `t2-fancontrol`, `t2-smc-gaugingd`, `t2-boot-gpu`,
`t2-touchid`, `t2-ave`, `t2-gmux-backlight`, `t2-kbd-backlight`,
`t2-force-click`, `t2-drop`, `t2-touchbar`, `t2-truetone` and `t2-airshare`
active; `audio_effect.t2-161-speakers` and `audio_effect.t2-161-mic` active
defaults (surviving migration `1797249403.sh`'s WirePlumber restart, which also
set Superwhisper's `keepMicrophoneReady: false`); `charge_control_end_threshold`
90; `/run/t2-touchid/reader` ready; Wi-Fi (`wlp5s0`) connected; lid-close
sleep/wake tested and working.

**Found and handled:**
- `linux-omarchy` 7.3.10-6's `0590-thunderbolt-updates` and `0760-acpi-updates`
  changed `include/linux/thunderbolt.h` (`__tb_ring_enqueue` gained `bool more`)
  and `include/linux/acpi.h` (`acpi_get_first_physical_node` replaced by
  `acpi_bus_get_primary_device`), so `t2-thunderbolt-dkms` 7.3.6 would not
  compile against 7.3.10-6. `0590` also upstreamed `tb_apple_add_links` into
  `drivers/thunderbolt/pci.c` (`nhi_pci_add_links` + `icl_nhi_add_links`);
  rebased KaiT2en's `0001` drops the duplicated `tb.c` code and keeps the
  `if (tb_apple_host_rpm(nhi)) flags &= ~DL_FLAG_PM_RUNTIME;` guard in
  `pci.c`'s `add_link()`.
- `t2-amdgpu-dkms` refreshed carried `0460`/`0461` and added `0489` (Apple
  secondary DP links), `0490` (disable FEC on 6K tiled displays) and `0492`
  (skip suspend state guard on `vga_switcheroo`-parked dGPU). `t2-i915-dkms`
  rebased `0003`/`0004` context onto 7.3.10's `QUIRK_ALLOW_EDP_JOINER`.
- Fixed two silent bugs in `t2-arch-packages` tooling: `bin/kait2en-sync`'s
  `*-dkms-*.pkg.tar.zst` glob matched `t2-dkms-guard` (and retired
  `t2bce-stack-dkms`), causing `test_dkms` to exit 2 before testing 7.3.10; and
  `bin/omarchy-patch-check` matched only `a/`/`b/` diff prefixes, silently
  missing `0489` and `0490` (`diff --git i/... w/...`).
- Forks rebased cleanly onto `v4.6.3` (`omarchy`, `470ba00c2`) and `v1.3.1`
  (`omarchy-iso`, `4c10588e`, `README.md` pinned to `omarchy-pkgs` `469d9e8d2`).
  The 4.6.3 T2 stable ISO (`omarchy-2026.12.25-x86_64-local-stable.iso`) built
  in 21 min after placing `base` first in `builder/build-root-image.sh` (so
  `aether` 5.1.0-2's `webkit2gtk-4.1` -> `pipewire` -> `systemd` chain doesn't
  precede `base`/`grep` in `pacstrap`), and passed the fake-T2 VM install and
  acceptance test in 10 min (165 passed, zero new failures; Limine 12.11.3,
  `7.3.10-6-omarchy`, all 11 single-GPU DKMS modules installed, no `linux-t2`).

## Omarchy 4.6.0 and linux-omarchy 7.3.6 (2026-12-08)

The Mac is on Omarchy 4.6.0 stable (`omarchy` 4.6.0-1) and `linux-omarchy` 1:7.3.6-15, in two
steps: 4.6 first with the kernel held at 7.2.15 (`IgnorePkg`), then the kernel with the four
`_kver` DKMS packages moved to 7.3.6 (t2-arch-packages `a328dc3`) and `t2-dkms-guard` 0.3, in
one transaction the new guard checked (13 modules built). Every T2 module loads from
`updates/dkms` on 7.3.6. The upgrade's helper scripts (hold, before and after the reboot,
lift, the GPU-order test) were deleted once it was done.

**Checked after each reboot:** no failed units; greetd (which replaced SDDM) logs in
automatically; the new boot splash takes the disk password on the T2 keyboard; `t2gmux` has the
gmux, the panel is on the iGPU, the Radeon suspended with GMUX runtime PM; t2-fancontrol,
t2-smc-gaugingd, t2-boot-gpu, t2-touchid, t2-ave, t2-gmux-backlight, the Touch Bar and True
Tone units active; deep sleep on 7.3.6 (17:08-17:09), back within a second of the lid opening,
the panel lit without a failed link training, Wi-Fi reconnected in ~5 s.

**Found and handled:**
- 4.6's MacBookPro16,1 GPU-order migration (`1795986613`) put `apple_gmux` and `i915` in the
  initramfs with `apple_gmux.force_igd=1`; `t2gmux.ko` isn't in the image, so `t2gmux`'s
  modprobe rule couldn't keep `apple_gmux` off and it would have taken the gmux. Its three
  files were removed before the first reboot (its done marker kept); the rebased fork skips it.
  `t2gmux-dkms` 0.9.r35-4 (published 2026-12-08) puts `t2gmux` in the initramfs itself: on the
  next boot it found the gmux 3 ms after `/init`, before the disk unlock, and no `apple_gmux`
  loaded. One boot with the migration's three files put back (`force_igd=1` on the command
  line, `apple_gmux` in the initramfs `MODULES`, the `i915` softdep) gave the same:
  `t2gmux` bound between `t2sbs` and `thunderbolt`, `apple_gmux` never loaded, amdgpu used
  GMUX for runtime PM; the files were removed again.
- 4.6 ignores the lid on external power (`omarchy-settings`'
  `/etc/systemd/logind.conf.d/30-lid-external-power.conf`): the dotfiles' `omarchy-lid-suspend`
  (`40-lid-suspend-on-power.conf`, `.dotfiles` `4a3b227`) puts suspend back.
- `t2-dkms-guard` 0.2 would have refused the 7.3 kernel even with the 7.3 packages in the same
  transaction; 0.3 checks the new versions (installed on its own first).
- **The speakers lost their DSP** (noticed by ear, missed by the checks above, which looked at
  units): after 4.6 (PipeWire 1.6.12, WirePlumber 0.5.19) the speaker graph was gone at login,
  `wpctl status` showed only the mic filter, and apps played into the raw speaker node.
  WirePlumber destroys a `node.dont-fallback` stream whose target isn't there yet unless it has
  `node.linger`; PipeWire builds the graph before WirePlumber makes the speaker node (a restart
  of PipeWire wins the race and hides it). `t2-dsp` 0.r15.6ddacd9-2 (t2-arch-packages
  `6a2f646`) adds `node.linger` to every model's speaker output: after the next reboot both
  graphs were up and the defaults. KaiT2en's graphs have the same setting (the owner's to
  report).
- The default input was the raw 3-mic node (`alsa_input.t2-16_1.RawMic`, priority 1728, above
  the DSP mic's 850), where WirePlumber's history shows the DSP mic before; set back to
  `audio_effect.t2-161-mic` with `wpctl set-default`.

**Audited by effect, not by unit (2026-12-08, on 7.3.6-15),** after the DSP slipped through:
every T2 HID device on its T2 driver (keyboard and trackpad `t2hid`, `t2_precision_trackpad`,
`t2_trackpad_actuator`; Touch Bar `t2touchbar_kbd`/`_bl`); Touch ID matched a finger and told
fprintd (PAM in `sudo`, `polkit-1`, `system-local-login`); Wi-Fi and Bluetooth on the DKMS
drivers, the macOS firmware in `/lib/firmware/brcm`, the MX Master 3 and K15 Max connected; the
charge limit 90 held at 85 % on AC (as documented: 80-85 %); fan targets set and followed; the
dGPU in D3cold and both Thunderbolt controllers suspended; True Tone reading the sensor and
computing gains, no other gamma client; AirShare visible on TCP and Bluetooth, t2-drop looking
for senders; t2-ave connected to the T2's encode service, the encoder and `t2-sidecar` V4L2
devices present; the camera's V4L2 devices present; no ACPI errors; the T2 panel on the bar
with its 7 tabs; no failed or warning T2 unit. Left to the owner's hands: Force Click's second
click, the Touch Bar's touch, the keyboard backlight's fade, True Tone's visible tint, a mic
recording, a camera picture, one AirDrop or Quick Share transfer, one Sidecar session.

**Not yet checked:** the i915 wake retrain as ported to 7.3 (it only runs when the panel doesn't
answer after a wake: `gmux quirk: retraining` in the kernel log); Bluetooth LE devices
reconnecting after a wake on 7.3.6. Watch, as on 7.2: `amdgpu … Fence fallback timer expired on
ring sdma0` (twice at boot); `t2sc-rx` hung-task warnings (seen on 7.2 too).

**The fork** is rebased onto 4.6's stable commit `1b37ae97a` and pushed (`t2-kait2en-stable`
at `ed152c758`): the 40 T2 commits, plus three for 4.6 (the T2 repo's two calls back, the T2 chip
found with `omarchy-hw-pci`, 4.6's MacBookPro16,1 GPU order left out). Its tests for those areas
pass on this Mac.

**The ISO** is on 4.6 too: the omarchy-iso fork's 5 commits rebased onto upstream's `v1.1.2` (4.6's
ISO), plus no T2 "Try Omarchy" layer, built from the fork and omarchy-pkgs `8c263bce` (the 4.6.0
release) and installed on fake T2 hardware as a MacBookPro16,1 (`docs/iso.md`): Limine, the T2
arguments, `t2-mac` and its DKMS modules on 7.3.6-15; 165 of 172 acceptance checks; upstream's stock
4.6 ISO fails the same six non-T2 ones, the seventh is the VM-only T2 units. Not yet installed on the Mac.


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
