### Arch_Linux|ARM - [RASPBERRY_PI]

> Replace [**sdX**] in the following instructions with the device name for the [**SD**] card as it appears on your computer.

#### 1. Start fdisk to partition the SD card:
<pre><code>fdisk /dev/sdX</code></pre>

#### 2. At the fdisk prompt, delete old partitions and create a new one:
<pre><code>a - Type [o]. This will clear out any partitions on the drive.
b - Type [p] to list partitions. There should be no partitions left.
c - Type [n], then [p] for primary, [1] for the first partition on the drive, press [ENTER] to accept the default first sector, then type [+100M] for the last sector.
d - Type [t], then [c] to set the first partition to type [W95 FAT32 (LBA)].
e - Type [n], then [p] for primary, [2] for the second partition on the drive, and then press [ENTER] twice to accept the default first and last sector.
f - Write the partition table and exit by typing [w].</code></pre>

#### 3. Create and mount the FAT filesystem:
<pre><code>mkfs.vfat /dev/sdX1
mkdir boot
mount /dev/sdX1 boot</code></pre>

#### 4. Create and mount the ext4 filesystem:
<pre><code>mkfs.ext4 /dev/sdX2
mkdir root
mount /dev/sdX2 root</code></pre>

#### 5. Download and extract the root filesystem (as root, not via sudo):
<pre><code>wget http://os.archlinuxarm.org/os/ArchLinuxARM-rpi-latest.tar.gz
bsdtar -xpf ArchLinuxARM-rpi-latest.tar.gz -C root
sync</code></pre>

#### 6. Move boot files to the first partition:
<pre><code>mv root/boot/* boot</code></pre>

#### 7. Unmount the two partitions:
<pre><code>umount boot root</code></pre>

#### 8. Insert the SD card into the Raspberry Pi, connect ethernet, and apply 5V power.
#### 9. Use the serial console or SSH to the IP address given to the board by your router.
* Login as the default user alarm with the password alarm.
* The default root password is [**root**].

#### 10. Initialize the pacman keyring and populate the Arch Linux ARM package signing keys:
<pre><code>pacman-key --init
pacman-key --populate archlinuxarm</code></pre>