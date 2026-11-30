# packages

Snapshots of what was installed, not a curated list.

```mermaid
flowchart LR
    Snap["Snapshots"] --> Install["Prune, install, verify"]
```

repo.txt covers the base of this machine too (linux-cachyos, chwd, limine,
plasma-desktop, paru, chezmoi). install.sh installs it; the configuration
(btrfs, ESP, Limine, services) stays in the runbook.

| File | Command | Use |
|---|---|---|
| repo.txt | pacman -Qqen | explicit repository packages |
| aur.txt | pacman -Qqem | explicit AUR or foreign packages |
| modified-etc.txt | pacman -Qii (backup files marked modified) | paths of modified `/etc` files, without content |
| enabled-services.txt | systemctl list-unit-files --state=enabled | reference, curate it |

## Restore

From the repository root:

```bash
sudo pacman -S --needed - < packages/repo.txt
xargs -a packages/aur.txt paru -S --needed --noconfirm
```

Prerequisites: base-devel, git, paru and chezmoi for `home/`. `--needed` avoids
reinstalling what is already there. If pacman or paru fails on a package
(renamed, broken or removed), remove it from the list and rerun.

## Before restoring

- prune repo.txt and aur.txt: the snapshots contain heavy or one-off apps
  (DaVinci Resolve, ollama, research tools, games, old tests).
- AUR packages may have changed name or broken; paru will tell you.
- modified-etc.txt lists paths, not files. Use it as a checklist.
- enabled-services.txt contains package units (getty, systemd-resolved,
  remote-fs). Do not enable everything blindly; the curated list is in the
  main README.

## Verify

```bash
sudo pacman -Qkk | grep -v ' 0 altered files'
```
