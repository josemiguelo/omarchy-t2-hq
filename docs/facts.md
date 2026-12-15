# Facts across the repos

About Omarchy, the fork's install and the tools around them, that cost time
to learn. The drivers' and packages' own are in t2-arch-packages'
`CLAUDE.md` ("Facts that cost time to learn").

- Until 4.6, `fix-t2.sh` couldn't contain the word `brcmfmac` (not even in a comment):
  `test/shell.d/brcmfmac-supplicant-test.sh` kept that driver's modprobe file to one owner. 4.6
  deleted that test (`0fae8e696`).
- 4.6 (2026-12-08): installed machines stay on Limine; new installs on UEFI boot systemd-boot,
  which the ISO's installer picks, not this repo. `omarchy-boot-cmdline set NAME …` writes
  `/etc/limine-entry-tool.d/NAME.conf` on Limine, `/etc/cmdline.d/NAME.conf` on systemd-boot;
  upstream's `fix-t2.sh` uses `NAME` `t2-mac`, the file `t2-kernel-args` owns. Setup > Security
  > Secure Boot switches to systemd-boot for good, deletes the snapshots taken before, and wants
  a TPM 2.0, which T2 Macs don't have; never run it on one.
- 4.6 deleted `install/hardware/pacman.sh` and both calls to it (the hardware step, and the one
  after the final `pacman.conf` restore, which `omarchy-apply-pacman` now does from the channel
  templates only): the fork has to call it itself.
- 4.6 installs boot systemd-boot on UEFI, except Intel Macs, which keep Limine twice over: the
  ISO's installer allows systemd-boot only when `not _is_apple_t2_hardware()` (`phases_impl.py`
  `_systemd_boot_possible`, DMI maker "Apple"), and `omarchy-boot-switch` refuses "Intel Macs
  keep Limine: their firmware needs testing with systemd-boot first". So `t2-kernel-args`, which
  writes only `/etc/limine-entry-tool.d/t2-mac.conf`, covers every T2 install; if upstream lifts
  that, it needs `omarchy-boot-cmdline` (both loaders' formats) and `omarchy-boot-rebuild`.
- The ISO's `v1.2.0` (for 4.6.1) bakes systemd-boot into the image: on a Mac
  `_install_limine_boot_stack` swaps `omarchy-boot` (Limine) back in from the offline mirror,
  in "Installing Arch + Omarchy", before "Configuring system" runs `fix-t2.sh`. The DMI check is
  all that decides it here: upstream's other guard is the kernel being `linux-t2`, and the fork
  installs `linux-omarchy`. Were the swap skipped, `t2-kernel-args` would refuse to write.
- `v1.2.0` also enrolls a TPM2+PIN disk unlock where it finds a TPM. T2 Macs have none (the
  kernel says "No TPM chip found"), so the installer skips it and the password stays.
- 4.6's MacBookPro16,1 GPU order (`install/hardware/apple/fix-mbp16-1-gpu-order.sh`, migration
  `1795986613`) loads `apple_gmux` from the initramfs with `force_igd=1`. `t2gmux-dkms`'s modprobe
  rule keeps `apple_gmux` off only when `t2gmux.ko` is in the same image; before `t2gmux-dkms`
  0.9.r35-4 it wasn't (the `kms` hook leaves the DKMS `amdgpu` out, so its softdep never pulled
  `t2gmux` in), and `apple_gmux` would take the gmux: no dGPU power-off, and `force_igd` over
  `t2-boot-gpu`. Since -4 the package's `/etc/mkinitcpio.conf.d/apple-t2-gmux.conf` puts
  `t2gmux` in every image whose kernel has it.
- 4.6 ignores a closed lid on external power (`30-lid-external-power.conf`, `omarchy-settings`):
  it only locks. Replaces Plymouth with its own boot splash (in the busybox initramfs; it gives
  up after 5 s and the prompt falls back to the console; `plymouth.enable=0` turns it off) and
  SDDM with greetd (autologin carried over; greetd's PAM includes `system-local-login`, where
  `t2-touchid`'s line is).
- The busybox initramfs keeps no journal, so `systemd-analyze`'s "kernel" time includes the
  wait at the disk password prompt: 19 s on one boot, 4 min on the next.
- `omarchy update`'s pacman runs every hook that exists when its transaction starts:
  a guard or other hook the update itself upgrades acts only from the next transaction.
- The fetcher needs APFS (linux-t2 builds it in, linux-omarchy doesn't), and during an ISO
  install its post-install runs in a chroot whose modprobe targets the live ISO's kernel: hence
  `t2-wifi-firmware.service` on the installed system's boots.
- During an ISO install the installer builds the target's pacman keyring in a background unit
  and assumes nothing touches it: a keyring package's post-install `--populate` broke the install,
  so `fix-t2.sh` installs it with `--noscriptlet` when `OMARCHY_FIRST_INSTALL=1`.
- Kernel args `pci=noaer pcie_ports=compat` without `pm_async=off` (+ t2smp) took the wake from
  ~16 s to ~1 s; Omarchy #6559/#6562 had swapped them for `pm_async=off` from KaiT2en's older
  args. Limine's `KERNEL_CMDLINE["<kernel>"]` replaces the default cmdline (dropping the LUKS and
  root args), it doesn't add to it.
- Omarchy: boots UKIs (the initramfs is the `.initrd` section of `/boot/EFI/Linux/*.efi`);
  `xhci_pci`, `usbhid`, `hid_generic` are built in; its pacman guard needs
  `OMARCHY_ALLOW_DIRECT_PACMAN=1` for a direct `-Syu`; the user password is the LUKS password;
  `omarchy refresh pacman` rewrites pacman.conf (`t2-omarchy-plugins`' hook, linked by `t2-omarchy-setup`, re-adds the repo).
- A local `pacman -U` of a package with a `.sig` beside it checks the signature and looks the
  key up on keyservers (it isn't on any): add the key first.
- `op item edit` reads dots in field names as section.field: escape them (`name\.ext[file]=`).
- After a reboot, tmux's session restore can bring back windows already closed, including ones
  whose worktree is gone: there `nvim -c G` runs outside a repo and spins (2026-11-16: 97 % CPU,
  22 GB of RAM, which spoiled a power measurement). After a reboot, list the session's windows
  and close the ones whose folder no longer exists.
