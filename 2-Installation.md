# Stage3 Installation

1. Create a directory for the new Gentoo installation and mount the root LVM volume to it:
   * `mkdir /mnt/gentoo`
   * `mount /dev/mapper/vg0-root /mnt/gentoo`
1. Download and unpack stage3:
   * `cd /mnt/gentoo`
   * Copy link of stage3 archive for _amd64_ architecture for _desktop_ and _systemd_ profile from https://www.gentoo.org/downloads/, resp. from https://distfiles.gentoo.org/releases/amd64/autobuilds/current-stage3-amd64-desktop-systemd/
   * Download archive:
     * wget https://linux.rz.ruhr-uni-bochum.de/download/gentoo-mirror/releases/amd64/autobuilds/current-stage3-amd64/stage3-amd64-20190428T214502Z.tar.xz
   * Verify the signature of the downloaded archive (the DIGEST file can be found under the same folder, where the tar archive was downloaded): 
     * `sha512sum stage3-amd64-<release>-<init>.tar.?(bz2|xz)`
   * Unpack the archive:
     * `tar xpvf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner`

# Portage Configuration

1. Copy/merge _/etc/portage/make.conf_ from the previous system, resp. set the following variables:
  * Compilation flags/options:
    * COMMON_FLAGS="-march=alderlake -O2 -pipe"
      * Use this script to find out CPU architecture: 
        * `gcc -v -E -x c /dev/null -o /dev/null -march=native 2>&1 | grep /cc1 | grep mtune`
    * CPU_FLAGS_X86="aes avx avx2 f16c fma3 mmx mmxext pclmul popcnt rdrand sha sse sse2 sse3 sse4_1 sse4_2 ssse3"
      * Use `cpuid2cpuflags` command to print out the CPU flags for the current architecture
  * Enable parallel compilation:
    * MAKEOPTS="-j16"
      * Use the number of CPU threads here. TODO: print number of cpu threads 
  * USE flags - configure reasonable global defaults:
    * `USE="-branding -qt5 -wayland nautilus vulkan networkmanager xinerama cryptsetup lvm device-mapper cacert apparmor pulseaudio"`