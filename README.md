# machine

Host layer for this laptop: the files added above a CachyOS install, plus the
runbook to restore them. It is not an installer. The base (btrfs, ESP, Limine,
NVIDIA, KDE) stays manual.

The portable layer (shell, prompt, terminal, git, gh) lives in
[dotfiles](https://github.com/ismail-bahloul/dotfiles).

```mermaid
flowchart TD
    Base["Bootable CachyOS"] --> Packages["Packages"]
    Packages --> Portable["Portable dotfiles"]
    Portable --> Home["Machine home config"]
    Home --> Etc["/etc files"]
    Etc --> Services["Services"]
    Services --> Boot["Boot and VFIO"]
    Boot --> Snapshots["Snapshots"]
    Snapshots --> Verify["Verify"]
```

## Layout

| Path | Contents |
|---|---|
| `install.sh` | packages, then optional `/etc` and home |
| `bootstrap-machine.sh` | one-liner entry: clone, update, install |
| `packages/` | snapshots of installed packages and enabled units |
| `home/` | chezmoi source for the host home files |
| `system/etc/` | safe to copy to `/etc` |
| `system/etc-reference/` | read and adapt before copying |
| `system/optional/` | optional research units |
| `boot/` | Limine and VFIO snippets |
| `optional/` | Material You, plasmoids, Wine, Looking Glass, omenctl |

The chezmoi source is `home/`, never the repository root. Point
`~/.local/share/chezmoi` at `machine/home`.

## Hardware

| Item | Value |
|---|---|
| Laptop | HP OMEN 15-en1037nf |
| CPU | AMD Ryzen 7 5800H |
| GPU | RTX 3070 Mobile (10de:249d, audio 10de:228b), Radeon Vega |
| Audio | RME Babyface Pro FS, internal Ryzen card |
| OS | CachyOS, linux-cachyos |
| Root | btrfs subvolumes, UUID 57178726-50eb-4fb0-80e6-3129e74425f4 |
| ESP | vfat on `/boot`, UUID 6C6A-97E6 |
| Boot | Limine with limine-entry-tool and limine-snapper-sync |

UUIDs change on reinstall. The PCI IDs change only with the GPU.

## Quick start

```bash
curl -fsSL https://ismailbahloul.com/m | bash
```

This clones or updates `~/machine` and runs `./install.sh --all` (packages,
`system/etc`, `home/`). Services, Limine and VFIO stay manual. Preview with
`... | bash -s -- --dry-run`. Packages only: `./install.sh`.

## Restore

Run from the repository root.

1. **Base.** A bootable CachyOS is required. Keep these manual: btrfs
   subvolumes, the vfat ESP on `/boot`, Limine, the NVIDIA driver, KDE and the
   network. On a fresh ISO: install a minimal bootable system, enable the
   CachyOS repositories, run a full `pacman -Syu`, install `paru` and
   `chezmoi`.
2. **Packages.** Run `sudo pacman -Syu`, then `./install.sh` (or `--all`).
   The snapshots are not curated; remove what you do not want first. See
   `packages/README.md`.
3. **Home.**
   ```bash
   curl -fsSL https://ismailbahloul.com/d | bash
   chezmoi --source ~/machine/home diff
   chezmoi --source ~/machine/home apply
   ```
4. **/etc.**
   ```bash
   sudo rsync -a --chown=root:root system/etc/ /etc/
   sudo systemctl daemon-reload
   sudo systemd-tmpfiles --create
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```
   Read `system/etc-reference/` before copying. It holds `fstab`,
   `pacman.conf`, `mkinitcpio.conf`, `limine-snapper-sync.conf`,
   `default/limine`, locale, Plymouth, ufw, libvirt and the sudoers file.
   Details: `system/README.md`.
5. **Services.**
   ```bash
   sudo systemctl enable --now plasmalogin.service
   sudo systemctl enable --now NetworkManager.service systemd-resolved.service systemd-timesyncd.service
   sudo systemctl enable --now nvidia-persistenced.service
   sudo systemctl enable --now ufw.service logid.service
   sudo systemctl enable --now omenctl.service omenctl-profile.service omenctl-profile.timer omenctl-watch.service
   sudo systemctl enable --now limine-snapper-sync.service snapper-timeline.timer snapper-cleanup.timer snapper-boot.timer
   ```
   Install `omenctl` first: `optional/omenctl.md`. Enable only the libvirt
   sockets you use; the optional CachyOS units and the power-profiles fallback
   are in `system/README.md`.
6. **Boot and VFIO.** Copy `system/etc/mkinitcpio.conf.d/50-vfio.conf`, run
   `sudo mkinitcpio -P`, then add the VFIO Limine entry with
   `iommu=pt vfio-pci.ids=10de:249d,10de:228b`. Details: `boot/README.md`.
7. **Snapshots.**
   ```bash
   sudo snapper -c root create-config /
   sudo snapper -c home create-config /home
   sudo pacman -S --needed snap-pac
   ```
8. **Verify.**
   ```bash
   systemctl --failed
   lspci -nnk | grep -A3 -i nvidia
   ls /dev/vfio/
   snapper list
   ufw status
   omenctl status
   pw-top
   ```

   Manual checks: external display at 144 Hz, RME audio, fan curve, VFIO
   boot, snapshots in Limine, Wi-Fi and Bluetooth, suspend and resume.

## Not automated

- the base install, Limine and the NVIDIA binding
- the VFIO entry and `limine.conf`
- `fstab`, `pacman.conf` and `mkinitcpio.conf`
- enabling services
- KDE runtime settings, omenctl and the optional features

## Secrets and backup

No secrets are versioned. Never commit SSH keys, gh tokens, zsh secrets,
Wi-Fi or VPN keys, `/etc/shadow` or NetworkManager connection files. The
repository does contain host identifiers (UUIDs, host name), so choose the
remote visibility accordingly.

The repository stores configuration, not data. Use restic, borg or kopia plus
btrfs snapshots. A local snapshot is not an off-disk backup.

## History

The old full automation is kept in the `v2-full` tag
(`git show v2-full:validate.sh`). Measurements and design notes live in
[myomen15](https://github.com/ismail-bahloul/myomen15).
