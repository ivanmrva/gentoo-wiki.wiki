# Systemd services on startup
systemctl --user enable pulseaudio.service pulseaudio.socket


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
