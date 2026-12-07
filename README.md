# Fedora Tools

A personal collection of Fedora rpms. COPR available: https://copr.fedorainfracloud.org/coprs/xariann/tools/

This has my own toolsand also serves as a staging repo for other useful third-party tools I packaged, which didn't have a rpm home.

## Fedora Update [![Copr build status](https://copr.fedorainfracloud.org/coprs/xariann/tools/package/fedora-update/status_image/last_build.png)](https://copr.fedorainfracloud.org/coprs/xariann/tools/package/fedora-update/)
Emulates arch-update by updating your system, then cleans up old dependencies and cache. Once installed enable the systemd service for the system tray icon:

```bash
systemctl --user enable --now fedora-update-tray.service
```

To make sure the updates are checked every hour also enable the timer:

```bash
systemctl --user enable --now fedora-update-check.timer
```

## Boot Windows [![Copr build status](https://copr.fedorainfracloud.org/coprs/xariann/tools/package/boot-windows/status_image/last_build.png)](https://copr.fedorainfracloud.org/coprs/xariann/tools/package/boot-windows/)
A script that finds your Windows boot entry and then asks you if you want to reboot to Windows.

## GRUB Snapper Sync [![Copr build status](https://copr.fedorainfracloud.org/coprs/xariann/tools/package/grub-snapper-sync/status_image/last_build.png)](https://copr.fedorainfracloud.org/coprs/xariann/tools/package/grub-snapper-sync/)
Bootable Btrfs snapshots for Fedora GRUB2: a Fedora-native replacement for `grub-btrfs` inspired by `limine-snapper-sync`. Works out of the box with **LUKS full-disk encryption** (encrypted Btrfs root + separate `/boot`), **stock Secure Boot**, and **SELinux Enforcing**.

### Why & How It Works
* **No more unbootable snapshots from kernel mismatches:** On Fedora, `/boot` lives outside your Btrfs root when you encrypt your main drive. When DNF removes old kernels or rebuilds `initramfs`, older snapshots can lose their matching kernel and fail to boot. `grub-snapper-sync` saves each snapshot's exact kernel and `initramfs` on `/boot` by content hash and hardlinks snapshots that share the same one, so zero extra space is wasted and old snapshots stay bootable even across major Fedora upgrades.
* **Works with LUKS encryption & Secure Boot:** Keeps your existing encrypted root unlock parameters (`rd.luks.uuid=...`) and boots Fedora's stock signed kernels via a clean **Btrfs Snapshots** GRUB submenu (`/boot/grub2/snapshots.cfg`). No custom Secure Boot keys needed.
* **Fully automatic:** Takes pre/post snapshots around every `dnf` transaction, watches `/.snapshots` for manual or scheduled snapshots, and cleans up old kernels from `/boot` automatically once no snapshot needs them.
* **Boots straight to desktop & promotes in one click:** Bundles OverlayFS support (`rd.overlay=1`) so read-only snapshots boot into a temporary writable desktop session in RAM. When you log into a snapshot, a notification offers **Promote to Working Root** (or run `sudo grub-snapper-sync --promote`), which backs up your old root, makes the snapshot your permanent writable root, and restores its kernel to `/boot` if it was previously removed. **You must reboot into your normal Fedora GRUB entry afterwards** to exit the temporary RAM overlay and use the restored system (the prompt offers to reboot right away).

### Install & Usage
Make sure Snapper is configured for `/` first (`snapper -c root create-config /`), then install:

```bash
sudo dnf copr enable xariann/tools
sudo dnf install grub-snapper-sync
```

Installation automatically enables the snapshot watcher, unhides the GRUB menu, enables OverlayFS in your initramfs, and syncs your existing snapshots.

Useful commands:
```bash
sudo grub-snapper-sync --status            # Show synced snapshots and /boot usage
sudo grub-snapper-sync --dry-run --verbose # Preview changes without touching /boot
sudo grub-snapper-sync --promote           # Promote the booted snapshot to working root (reboot after)
```

