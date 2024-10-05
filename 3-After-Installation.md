# SUDO users

1. Edit /etc/sudoers and uncomment the following line: `%wheel ALL=(ALL:ALL) NOPASSWD: ALL`
   * Make sure the user is part of the _wheel_ user group.

# Systemd services on startup

systemctl --user enable pulseaudio.service pulseaudio.socket

# Gnome Configuration

1. Open Gnome Settings and change
   * Displays -> Resolution / Scale
   * Displays -> Night Light = ON
   * Sound -> Alert Sound = None
   * Power -> Show battery percentage
   * Multitasking -> Fixed number of workspace = 2
   * Search -> Search Locations -> add custom locations as desired
      * TODO: where is index stored
   * Online accounts -> add accounts as desired
   * Mouse & Touchpad -> Pointer speed
   * Keyboard -> Input sources -> add Switzerland (German)
   * System -> Region & Language -> Language = English (US) + Formats = Switzerland (German)
   * System -> Date & Time -> Automatic Date & Time = ON,  Timezone = Zurich, Time Format = 24h, Week day + Date + seconds + week numbers = ON

1. Prevent grouping windows when Alt+Tab
   * Keyboard -> Shortcuts -> Switch windows - set to Alt+Tab


TODO: alt tab traditional

# Verify Kernel configuration

1. Verify microcode is loaded:
   * `dmesg | grep microcode`
      * It should contain a message like: _microcode: microcode updated early to revision 0xa4, date = 2010-10-02_

# Fix kernel configuration based on suggestions of installed packages

# Portage Repository Sync over GIT

1. Create `/etc/portage/repos.conf/gentoo.conf` file with the following content

`[DEFAULT]`
`main-repo = gentoo`

`[gentoo]`
`location = /var/db/repos/gentoo`
`sync-type = git`
`# Official "sync-friendly git mirror of repo/gentoo with caches and metadata"`
`# sync-uri = https://anongit.gentoo.org/git/repo/sync/gentoo.git`
`# GitHub mirror (saves the Gentoo project bandwidth - of *this* sync-friendly git mirror is preferred)`
`sync-uri = https://github.com/gentoo-mirror/gentoo.git`
`auto-sync = yes`
`sync-rsync-verify-jobs = 1`
`sync-rsync-verify-metamanifest = yes`
`sync-rsync-verify-max-age = 24`
`sync-openpgp-key-path = /usr/share/openpgp-keys/gentoo-release.asc`
`sync-openpgp-key-refresh-retry-count = 40`
`sync-openpgp-key-refresh-retry-overall-timeout = 1200`
`sync-openpgp-key-refresh-retry-delay-exp-base = 2`
`sync-openpgp-key-refresh-retry-delay-max = 60`
`sync-openpgp-key-refresh-retry-delay-mult = 4`

`sync-git-verify-commit-signature = yes`

1. Before initial sync, remove _/var/db/repos/gentoo/_ directory.
1. Synchronise the repository tree as usually:
   * `emerge --sync`

# Install custom fonts

1. mkdir -p ~/.local/share/fonts
1. cp ~/Downloads/*.ttf ~/.local/share/fonts

# Update BIOS (HP Zbook Firefly G9)

1. Check the current BIOS version:
   * `dmidecode -s bios-version`
1. Download BIOS installation from HP webpage and extract binaries from **.exe** file:
   * `7z x -obios-bin ~/Downloads/sp146157.exe`
1. Copy the correct binary (according to the current version) to the (the path has to match and the file has to be called **firmware.bin**):
   * `cp /tmp/bios-bin/U70_01070000.bin /boot/EFI/HP/DEVFW/firmware.bin`
1. Restart, start BIOS menu prompt (ESC/F10) and select **Update BIOS/firmware**.

