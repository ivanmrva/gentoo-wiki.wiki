## Stage3 installation
1. Create a directory for the new Gentoo installation and mount the root LVM volume to it:
   * `mkdir /mnt/gentoo`
   * `mount /dev/mapper/vg0-root /mnt/gentoo`
1. Download and unpack stage3:
   * `cd /mnt/gentoo`
   * Download _systemd/mergedusr_ profile (switch to an _openrc_ system afterwards is possible, but can cause complications):
     * wget https://linux.rz.ruhr-uni-bochum.de/download/gentoo-mirror/releases/amd64/autobuilds/current-stage3-amd64/stage3-amd64-20190428T214502Z.tar.xz
   * Verify the signature of the downloaded archive (the DIGEST file can be found under the same folder, where the tar archive was downloaded): 
     * `sha512sum stage3-amd64-<release>-<init>.tar.?(bz2|xz)`
   * Unpack the archive:
     * `tar xpvf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner`


