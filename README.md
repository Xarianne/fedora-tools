# Fedora Tools

Fedora tools developed for personal use.

COPR available: https://copr.fedorainfracloud.org/coprs/xariann/tools/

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

## Standalone Repositories (also in `xariann/tools` Copr)
* [grub-snapper-sync](https://github.com/Xarianne/grub-snapper-sync) — Bootable Btrfs snapshots for Fedora GRUB2 + LUKS2 + Secure Boot + OverlayFS.
* [fedora-control](https://github.com/Xarianne/fedora-control) — GTK4/Libadwaita control center for declarative Fedora setup.

