> #### Arch Install LVM + LUKS

* **Contents**
> * **1 Erasing device (Disk)**
> * **2 Partitioning a disk**
> * **3 Mapper kernel module is installed**
> * **4 Format it as an encrypted LUKS partition**
> * **5 Opening encrypted partition**
> * **6 LVM creation and configuration**
> * **7 Wifi Configuration**
> * **8 Installing the base system**
> * **9 Generate fstab**
> * **10 Chroot into the system**
> * **11 Editing /etc/rc.conf**
> * **12 Configure keyboard for instalation**
> * **13 Configure Timezone**
> * **14 Configure locale**
> * **15 Configure locale**
> * **16 Set the LANG variable for the ramdisk creation**
> * **17 Hardware clock time**
> * **18 Create an initial ramdisk environment**
> * **19 Now generate a kernel image**
> * **20 Install and configure a bootloader**
> * **21 Create a grub configuration file**
> * **22 Change /boot/grub/grub.cfg**
> * **23 Set root password**
> * **24 exit and reboot**

#### Erasing device (Disk)
<pre><code>$ dd if=/dev/urandom of=/dev/sda bs=1M</code></pre>

#### Partitioning a disk
<pre><code>Partition Layout:
/dev/sda1 -> /boot (bootable) - 300MB should be enough.
/dev/sda2 -> LVM (8e) - the rest of the disk</code></pre>

#### Mapper kernel module is installed
<pre><code>$ modprobe dm-mod</code></pre>

#### Format it as an encrypted LUKS partition
<pre><code>$ cryptsetup --cipher aes-xts-plain64 --key-size 512 --hash sha512 luksFormat /dev/sda2</code></pre>

#### Opening encrypted partition
<pre><code>$ cryptsetup open --type luks /dev/sda2 cellini</code></pre>

#### LVM creation and configuration
<pre><code>$ pvcreate /dev/mapper/cellini
$ vgcreate linux /dev/mapper/cellini
$ lvcreate -L 50G -n root linux
$ lvcreate -L 8G -n swap linux
$ lvcreate -L 100G -n home linux
$ mkfs.ext4 /dev/mapper/linux-root
$ mkfs.ext4 /dev/mapper/linux-home
$ mkswap /dev/mapper/linux-swap
$ mount /dev/mapper/linux-root /mnt
$ mkdir /mnt/home
$ mount /dev/mapper/linux-home /mnt/home
$ swapon /dev/mapper/linux-swap
$ mkfs.ext2 /dev/sda1
$ mkdir /mnt/boot
$ mount /dev/sda1 /mnt/boot</code></pre>

#### Wifi Configuration
<pre><code>$ ip link set wlan0 up
$ wifi-menu [create profile to connect in network]
$ ip link set wlan0 down
$ netctl enable [PROFILE]
$ netctl start [PROFILE]</code></pre>

#### Installing the base system
<pre><code>$ pacstrap /mnt base base-devel wireless_tools wpa_supplicant wpa_actiond</code></pre>

#### Generate fstab
<pre><code>$ genfstab -p /mnt >> /mnt/etc/fstab</code></pre>

#### Chroot into the system
<pre><code>$ arch-chroot /mnt</code></pre>

#### Editing /etc/rc.conf
<pre><code>$ vi /etc/rc.conf
--------------------
USELVM="yes"</code></pre>

#### Configure keyboard for instalation
<pre><code>$ vi /etc/vconsole.conf
KEYMAP=br-abnt2</code></pre>

#### Configure Timezone
<pre><code>$ ln -s /usr/share/zoneinfo/America/Sao_Paulo /etc/localtime</code></pre>

#### Configure locale
<pre><code>$ vi /etc/locale.gen
# Uncomment these 2 lines in /etc/locale.gen
--------------------
en_US.UTF-8 UTF-8
pt_BR.UTF-8 UTF-8
--------------------
$ locale-gen</code></pre>

#### Configure locale
<pre><code>$ vi /etc/locale.conf
LANG=en_US.UTF-8</code></pre>

#### Set the LANG variable for the ramdisk creation
<pre><code>$ export LANG=en_US.UTF-8</code></pre>

#### Hardware clock time
<pre><code>$ hwclock --systohc --utc</code></pre>

#### Create an initial ramdisk environment
<pre><code>$ vi /etc/mkinitcpio.conf
--------------------
HOOKS="base udev autodetect modconf block keyboard encrypt lvm2 filesystems fsck"</code></pre>

#### Now generate a kernel image
<pre><code>$ cd /boot
$ mkinitcpio -p linux</code></pre>

#### Install and configure a bootloader
<pre><code>$ pacman -S grub-bios os-prober
$ grub-install --recheck /dev/sda</code></pre>

#### Create a grub configuration file
<pre><code>$ grub-mkconfig --output /boot/grub/grub.cfg</code></pre>

#### Change /boot/grub/grub.cfg
<pre><code>Add "cryptdevice=/dev/sda2:lvmvg" between "root=/dev/mapper/..." and "rw" in the line starts with linux. This needs to be
$ vi /boot/grub/grub.cfg
--------------------
linux /boot/vmlinuz-linux root=/dev/mapper/linux-root cryptdevice =/dev/sda2:linux rw quiet</code></pre>

#### Set root password
<pre><code>$ passwd</code></pre>

#### Exit and reboot
<pre><code>$ exit
$ reboot</code></pre>

Done!

