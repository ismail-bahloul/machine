# omenctl

Outil séparé (ventilateurs EC + profils de puissance). Le repo est **public**
(`gh repo view ismail-bahloul/omenctl`) ; un clone local reste utile pour une
fresh install hors ligne.

- repo : `https://github.com/ismail-bahloul/omenctl.git`
- dernière release : `v0.6.0` (`gh release view v0.6.0`)

## Installer

### Depuis l'AUR (recommandé)

```bash
paru -S omenctl-git
sudo systemctl enable --now omenctl.service
```

Le paquet installe `omenctl`, `omenctl-run.sh`, `omenctl-tui` (le lanceur du
menu), l'unité `omenctl.service`, l'entrée `omenctl.desktop` et son icône dans
`/usr/share`. Les units `omenctl-profile.service`, `omenctl-profile.timer`,
`omenctl-watch.service` et les règles udev restent dans `../system/etc/`
(`install.sh --system` les copie).

### Depuis un checkout

```bash
sudo ./install.sh        # /usr/local, puis active le daemon
```

Ou à la main, depuis un checkout contenant `omenctl.py`, `omenctl-run.sh`,
`omenctl-tui`, `omenctl.desktop` et `omenctl.service` :

```bash
sudo install -Dm755 omenctl.py /usr/local/bin/omenctl
sudo install -Dm755 omenctl-run.sh /usr/local/bin/omenctl-run.sh
sudo install -Dm755 omenctl-tui /usr/local/bin/omenctl-tui
sudo install -Dm644 omenctl.service /etc/systemd/system/omenctl.service
sudo install -Dm644 omenctl.desktop /usr/local/share/applications/omenctl.desktop
sudo install -Dm644 icons/hicolor/scalable/apps/omenctl.svg \
  /usr/local/share/icons/hicolor/scalable/apps/omenctl.svg
sudo systemctl daemon-reload
sudo systemctl enable --now omenctl.service
```

Les units `omenctl-profile.service`, `omenctl-profile.timer`,
`omenctl-watch.service` et les règles udev sont déjà dans `../system/etc/`
(`install.sh --system` les copie).

Vérifier :

```bash
omenctl status
systemctl status omenctl.service
```

## Si tu n'utilises pas omenctl

L'ancien repo masquait `power-profiles-daemon`. Sans omenctl, remets-le :

```bash
sudo systemctl unmask power-profiles-daemon.service
sudo systemctl enable --now power-profiles-daemon.service
```

Sans l'un ou l'autre, les ventilateurs restent sur la courbe EC par défaut
(plus bruyante à haute température), ce qui est sûr mais moins agréable.
