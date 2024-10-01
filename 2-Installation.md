# Stage3 Installation

1. Create a directory for the new Gentoo installation and mount the root LVM volume to it:
   * `mkdir /mnt/gentoo`
   * `mount /dev/mapper/vg0-root /mnt/gentoo`
1. Download and unpack stage3:
   * `cd /mnt/gentoo`
   * Copy link of stage3 archive for _amd64_ architecture for _desktop_ and _systemd_ profile from https://distfiles.gentoo.org/
   * Download archive:
     * wget https://distfiles.gentoo.org/releases/amd64/autobuilds/current-stage3-amd64-desktop-systemd/stage3-amd64-desktop-systemd-20240929T163611Z.tar.xz
   * Verify the signature of the downloaded archive (the DIGEST file can be found under the same folder, where the tar archive was downloaded): 
     * `openssl dgst -r -sha512 stage3-amd64-desktop-systemd-20240929T163611Z.tar.xz`
   * Unpack the archive:
     * `tar xpvf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner`

# Chrooting

1. Copy DNS info (to ensure internet is working once chrooted to _/mnt/gentoo_):
   * `cp --dereference /etc/resolv.conf /mnt/gentoo/etc/`
1. Mount necessary file systems:
   * `mount --types proc /proc /mnt/gentoo/proc`
   * `mount --rbind /sys /mnt/gentoo/sys`
   * `mount --make-rslave /mnt/gentoo/sys`
   * `mount --rbind /dev /mnt/gentoo/dev`
   * `mount --make-rslave /mnt/gentoo/dev`
   * `mount --bind /run /mnt/gentoo/run`
   * `mount --make-slave /mnt/gentoo/run`
   * If your distribution (Ubuntu Live USB) has _/dev/shm_ being a symbolic link to _/run/shm/_, you need to also execute:
      * `test -L /dev/shm && rm /dev/shm && mkdir /dev/shm`
      * `mount --types tmpfs --options nosuid,nodev,noexec shm /dev/shm`
      * `chmod 1777 /dev/shm /run/shm`
1. Enter the new environment:
   * Change the root location: `chroot /mnt/gentoo /bin/bash` 
   * Reload settings: `source /etc/profile`
   * Change primary prompt name: `export PS1="(chroot) ${PS1}"`
1. Mount boot partition:
   * Create _efi_ directory, if not exist yet: `mkdir /efi`
   * Check for EFI partition (it should be the fat32 filesystem, usually the first one on the disk) and mount it: `mount /dev/nvme0n1p1 /efi`

# Configure Portage

1. Update Gentoo ebuild repository:
   * `emerge --sync`
1. Set system profile:
   * Get the profile list: `eselect profile list`
   * Choose the correct profile: 
     * Select the latest profile version for deskop + gnome + systemd (e.g. _default/linux/amd64/23.0/desktop/gnome/systemd (stable)_): `eselect profile set 26`
1. Edit or copy _/etc/portage/make.conf_ file from the previous Gentoo installation, resp. set the following variables:
   * Compilation flags/options:
      * `COMMON_FLAGS="-march=alderlake -O2 -pipe"`
      * Use this script to find out CPU architecture: 
         * `gcc -v -E -x c /dev/null -o /dev/null -march=native 2>&1 | grep /cc1 | grep mtune`
      * CPU_FLAGS_X86="aes avx avx2 f16c fma3 mmx mmxext pclmul popcnt rdrand sha sse sse2 sse3 sse4_1 sse4_2 ssse3"
         * Use `cpuid2cpuflags` command to print out the CPU flags for the current architecture
         * Install it if not present with: `emerge cpuid2cpuflags`
   * Enable parallel compilation:
      * `MAKEOPTS="-j16"`
      * Use the number of CPU threads here that can be checked with the command: `nproc`
      * A good choice is the smaller of: the number of threads the CPU has, or the total amount of system RAM divided by 2 GiB (so, e.g. -j16 requires at least 32 GiB RAM)
   * USE flags - configure reasonable global defaults (adapt the list as you install other packages to your needs):
      * First, check the current USE flag list coming from the selected profile with: `emerge --info | grep ^USE`
      * Adapt the list to your needs with:
         * `USE="-branding -qt5 wayland -X cryptsetup lvm device-mapper cacert"`
