# Before Installation

## Create bootable Live Ubuntu USB

1. `emerge ddrescue`
1. `fdisk -l`
   * check for usb device name
1. `sudo ddrescue ~/Downloads/ubuntu-22.10-desktop-amd64.iso /dev/sda1 --force -D`

## Live Linux OS Installation Prerequisities 

1. Make sure current kernel supports dm-crypt
   * https://wiki.gentoo.org/wiki/Dm-crypt#Configuration
1. Install _cryptsetup_ and _lvm2_ (Ubuntu usually already have this pre-installed)

## Disk Preparation

* This setup assumes an already present boot EFI partition (currently in use). If setting up a new system, you will need to create this partition too (unencrypted) -> see the Gentoo handbook.

### Encrypt a Partition for Target OS

1. Prepare an empty unformatted partition (for example on _/dev/sda10_ or _/dev/nvme0n1p3_)
   * Check for available existing devices/partitions with `fdisk -l`
1. Encrypt the selected (empty) partition
   * `cryptsetup -s 512 luksFormat /dev/sda10`
   * Provide a passphrase
1. Verify created partition:
   * `cryptsetup luksDump /dev/sda10`

### Setup LVM

1. Open the partition ("lvm" is our name, use the previous passphrase)
   * `cryptsetup luksOpen /dev/sda10 lvm`
   * When the command finishes successfully, then a new device file called _/dev/mapper/lvm_ will be made available.
1. create physical volume group
   * `lvm pvcreate /dev/mapper/lvm`
1. Create volume group vg0:
   * `vgcreate vg0 /dev/mapper/lvm`
1. Create logical volume for _/root_ and other logical partitions (i.e. _/data_, etc.):
   * `lvcreate -L 50G -n root vg0`
   * `lvcreate -L 100G -n home vg0`
   * `lvcreate -L 5G -n swap vg0`
      * Recommended size for swap: Nowadays, having systems with plenty of memory, it may be sufficient to create a swap partition smaller than the available memory. When using hibernation, storing a compressed RAM image inside the swap partition, it's a good idea to have a swap partition with the size of the installed memory.
   * `lvcreate -l 100G -n data1 vg0`
   * `lvcreate -l 100%FREE -n data2 vg0` (using rest of free space)
   * There is no need to create boot partition on laptops with windows, since it already exists (fat32 file system, EFI + GPT partition table)
1. Create file systems on the previously created partitions
   * `mkfs.ext4 /dev/mapper/vg0-root`
   * `mkfs.ext4 /dev/mapper/vg0-home`
   * `mkfs.ext4 /dev/mapper/vg0-data1`
   * `mkfs.ext4 /dev/mapper/vg0-data2`
   * `mkswap /dev/mapper/vg0-swap`
1. Verify LVM setup:
   * `lvdisplay`

## Open LVM volumes after reboot on live USB

1. `cryptsetup luksOpen /dev/sda10 lvm`
1. `vgchange -a y`

