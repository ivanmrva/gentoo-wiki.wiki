# SUDO users configuration

1. Edit /etc/sudoers and uncomment the following line: `%wheel ALL=(ALL:ALL) NOPASSWD: ALL`
   * Make sure the user is part of the _wheel_ user group.

# Bash history configuration

1. Add to _~/.bashrc_:

   ```
   # bash history memory size
   export HISTSIZE=20000
   # bash history file size
   export HISTFILESIZE=20000
   # append history from multiple opened terminals to one file (no overwriting on exit)
   shopt -s histappend
   # displays history commands from other terminals in real-time
   PROMPT_COMMAND="${PROMPT_COMMAND:+$PROMPT_COMMAND$'\n'}history -a; history -c; history -r"
   ````

# Systemd services on startup

1. Enable useful services to run on startup:
   * `systemctl --user enable pulseaudio.service pulseaudio.socket`
   * `systemctl enable bluetooth.service`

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

# Configure power management

1. Make use of Intel's Linux thermal daemon:
   * `emerge thermald`
   * `systemctl enable thermald`
1. Install TLP:
   * `emerge sys-power/tlp`
      * Do not install _laptop-mode-tools_ to prevent conflicts (TLP is an alternative with safe, modern defaults OOTB).
   * Configure TLP for more consumption savings on battery:
      * Check https://linrunner.de/tlp/support/optimizing.html
   * `systemctl enable tlp`

Check also https://wiki.gentoo.org/wiki/Power_management/Guide

# Verify Kernel configuration

1. Verify microcode is loaded:
   * `dmesg | grep microcode`
      * It should contain a message like: _microcode: microcode updated early to revision 0xa4, date = 2010-10-02_
1. Verify loading of Intel Graphic firmware
   * dmc, guc, huc

# Verify Portage package logs

1. Fix warnings, suggestion or kernel configuration based on the logs of all installed packages:
   * Check portage logs with `elogv`

# Portage Repository Sync over GIT

1. Create `/etc/portage/repos.conf/gentoo.conf` file with the following content

   ```
   [DEFAULT]
   main-repo = gentoo
 
   [gentoo]
   location = /var/db/repos/gentoo
   sync-type = git
   # Official "sync-friendly git mirror of repo/gentoo with caches and metadata"
   # sync-uri = https://anongit.gentoo.org/git/repo/sync/gentoo.git
   # GitHub mirror (saves the Gentoo project bandwidth - of *this* sync-friendly git mirror is preferred)
   sync-uri = https://github.com/gentoo-mirror/gentoo.git
   auto-sync = yes
   sync-rsync-verify-jobs = 1
   sync-rsync-verify-metamanifest = yes
   sync-rsync-verify-max-age = 24
   sync-openpgp-key-path = /usr/share/openpgp-keys/gentoo-release.asc
   sync-openpgp-key-refresh-retry-count = 40
   sync-openpgp-key-refresh-retry-overall-timeout = 1200
   sync-openpgp-key-refresh-retry-delay-exp-base = 2
   sync-openpgp-key-refresh-retry-delay-max = 60
   sync-openpgp-key-refresh-retry-delay-mult = 4

   sync-git-verify-commit-signature = yes
   ```

1. Before initial sync, remove _/var/db/repos/gentoo/_ directory.
1. Synchronise the repository tree as usual:
   * `emerge --sync`
