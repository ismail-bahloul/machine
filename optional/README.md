# optional: not applied by default

Nothing here is needed for a machine that boots and works every day. The files
are kept so they are not lost. The old automation scripts live in the v2-full
tag.

| Item | File | What to do |
|---|---|---|
| Material You | material-you.md | kde-material-you-colors and the hook config |
| Plasmoids | plasmoids.md | salatprayertime and thermalmonitor |
| KDE settings | kde-settings.md | the old kwriteconfig6 script |
| Wine | wine.md | the old wine-staging 9.21 setup |
| Looking Glass | looking-glass.md | packages, tmpfile and client.ini |
| omenctl | omenctl.md | separate repository, units and udev |
| Probes and ollama | ../system/optional/etc/systemd/system/ | enable by hand |
| VFIO helper | bin/.add-vfio-entry | add the VFIO entry |

The VFIO helper is the old limine.conf parser. The supported procedure is in
`../boot/README.md`; the helper is still useful to automate the entry.
