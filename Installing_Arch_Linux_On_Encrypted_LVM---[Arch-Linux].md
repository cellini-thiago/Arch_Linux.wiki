### Installing_Arch_Linux_On_Encrypted_LVM

* Enter [**PENDRIVE**] with Arch_Linux installed:
* Select the first option [**Boor Arch Linux (x86_64)**] as shown above selection:
![](http://sudoadmins.com/wp-content/uploads/2019/04/boot.png)

* When loading the system, check the disk available on the machine:
<pre><code>[root@archlinux ~]# fdisk -l
Disk /dev/sda: 298.1 GiB, 320072933376 bytes, 625142448 sectors
Disk model: TOSHIBA MK3261GS
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes</code></pre>

* Attention! Check the correct disc, if you use the wrong disc, you may lose all your data from the [**HD**].
* In the example above, we will use the **DEVICE** [**/dev/sda**]
* Formatting the disk and creating two partitions, [**/BOOT**] with [**512M**] and delivering the rest of the disk to the [**LVM**]:
<pre><code>[root@archlinux ~]# fdisk /dev/sda

Welcome to fdisk (util-linux 2.33.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Command (m for help): o
Created a new DOS disklabel with disk identifier 0x8f9c8ecb.

Command (m for help): p
Disk /dev/sda: 298.1 GiB, 320072933376 bytes, 625142448 sectors
Disk model: Card  Reader    
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x8f9c8ecb

Command (m for help): n
Partition type
   p   primary (0 primary, 0 extended, 4 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (1-4, default 1): 1
First sector (2048-30679039, default 2048): [DIGITE_ENTER]
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-30679039, default 30679039): +512M

Created a new partition 1 of type 'Linux' and of size 512 MiB.

Command (m for help): n
Partition type
   p   primary (1 primary, 0 extended, 3 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (2-4, default 2): 2
First sector (1050624-30679039, default 1050624): [DIGITE_ENTER]
Last sector, +/-sectors or +/-size{K,M,G,T,P} (1050624-30679039, default 30679039): [DIGITE_ENTER]

Created a new partition 2 of type 'Linux' and of size 14.1 GiB.

Command (m for help): t
Partition number (1,2, default 2): 2
Hex code (type L to list all codes): 8E

Changed type of partition 'Linux' to 'Linux LVM'.

Command (m for help): p
Disk /dev/sda: 298.1 GiB, 320072933376 bytes, 625142448 sectors
Disk model: TOSHIBA MK3261GS
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x4241bdcd

Device     Boot   Start       End   Sectors   Size Id Type
/dev/sda1          2048   2099199   2097152   512M 83 Linux
/dev/sda2       2099200 625142447 623043248 297.1G 8e Linux LVM

Command (m for help): w</code></pre>

* Format it as an [**Encrypted LUKS**] partition:
<pre><code>[root@archlinux ~]# cryptsetup luksFormat /dev/sda2
WARNING: Device /dev/sda2 already contains a 'crypto_LUKS' superblock signature.

WARNING!
========
This will overwrite data on /dev/sda2 irrevocably.

Are you sure? (Type uppercase yes): YES
Enter passphrase: [DIGITE A SENHA]
Verify passphrase: [CONFIRME A MESMA SENHA]
[root@archlinux ~]#</code></pre>

* Opening Encrypted Partition:
<pre><code>[root@archlinux ~]# cryptsetup open --type luks /dev/sda2 lvm
    Enter passphrase for /dev/sda2: [DIGITE A SENHA]
[root@archlinux ~]#</code></pre>

* Create Physical Volume:
<pre><code>[root@archlinux ~]# pvcreate --dataalignment 1m /dev/mapper/lvm
    Physical volume "/dev/mapper/lvm" successfully created.
[root@archlinux ~]#</code></pre>

* Create Volume Group:
<pre><code>[root@archlinux ~]# vgcreate Arch_Vg /dev/mapper/lvm
    Volume group "Arch_Vg" successfully created.
[root@archlinux ~]#</code></pre>

* Create Logical Volume [**ROOT | HOME | SWAP**]:
<pre><code>[root@archlinux ~]# lvcreate -L 30GB Arch_Vg -n lv_root
    Logical volume "lv_root" created.
[root@archlinux ~]# lvcreate -L 4GB Arch_Vg -n lv_swap
    Logical volume "lv_swap" created.

* ATENÇÃO! CASO QUEIRA ENTREGAR TODO ESPAÇO DISPONIVEL NO "VG" PARA O FILE SYSTEM "/HOME" EXECUTAR O SEGUINTE COMANDO:

[root@archlinux ~]# lvcreate -l 100%FREE Arch_Vg -n lv_home
   Logical volume "lv_home" created.
[root@archlinux ~]#

* ATENÇÃO! CASO QUEIRA DEIXAR ESPAÇO DISPONIVEL DENTRO DO "VG", EXECUTAR O SEGUINTE COMANDO PARA CRIAÇÃO DO FILE SYSTEM "/HOME":

[root@archlinux ~]# lvcreate -L 10GB Arch_Vg -n lv_home
    Logical volume "lv_home" created.
[root@archlinux ~]#</code></pre>

* Mapper kernel module is installed:
<pre><code>[root@archlinux ~]# modprobe dm_mod</code></pre>

* Scan all disks for volume groups and rebuild caches:
<pre><code>[root@archlinux ~]# vgscan
    Reading volume groups from cache.
    Found volume group "Arch_Vg" using metadata type lvm2</code></pre>

* Change attributes of a volume group:
<pre><code>[root@archlinux ~]# vgchange -ay
    3 logical volume(s) in volume group "Arch_Vg" now active</code></pre>

* Formatando partição do [**/BOOT**]:
<pre><code>[root@archlinux ~]# mkfs.ext2 /dev/sda1</code></pre>

* Formatando partiçoes <LVM> [**/ROOT, /HOME & SWAP**]:
<pre><code>[root@archlinux ~]# mkfs.xfs /dev/Arch_Vg/lv_root
[root@archlinux ~]# mkfs.xfs /dev/Arch_Vg/lv_home
[root@archlinux ~]# mkswap /dev/Arch_Vg/lv_swap</code></pre>

* Montando os [**LVOLS**] e criando os pontos de montagens:
<pre><code>[root@archlinux ~]# mount /dev/Arch_Vg/lv_root /mnt
[root@archlinux ~]# mkdir /mnt/boot
[root@archlinux ~]# mount /dev/sda1 /mnt/boot
[root@archlinux ~]# mkdir /mnt/home
[root@archlinux ~]# mount /dev/Arch_Vg/lv_home /mnt/home</code></pre>


* Configurando [**Network Wireless**]:
* Realizar uma copia do arquivo [**WIRELESS-WPA**] renomeando o mesmo para o nome do [**SSID-NETWORK**] da rede wireless:
<pre><code>[root@archlinux ~]# cp /etc/netctl/example/wireless-wpa /etc/netctl/wireless-[NAME-SSID-NETWORK]

APOS REALIZAR COPIA DO [WIRELESS-WPA] E RENOMEA-LO PARA [wireless-NAME-SSID-NETWORK], EDITE O MESMO:
DENTRO DO ARQUIVO, ALTERE A OPÇÃO [ESSID] PARA O NOME DA REDE WIRELESS E NA OPÇÃO [KEY] INSIRA A SENHA DA REDE:

[root@archlinux ~]# vi /etc/netctl/wireless-[NAME-SSID-NETWORK]

Description='A simple WPA encrypted wireless connection'
Interface=wlp5s0
Connection=wireless

Security=wpa
IP=dhcp

ESSID='[SSID-NETWORK]'
# Prepend hexadecimal keys with \"
# If your key starts with ", write it as '""[key]"'
# See also: the section on special quoting rules in netctl.profile(5)
Key='[PASSWD-NETWORK]'
# Uncomment this if your ssid is hidden
#Hidden=yes
# Set a priority for automatic profile selection
#Priority=10

APOS EDIÇÃO, SALVA O ARQUIVO E SAIA DO MESMO.</code></pre>

* INICIAR O SERVIÇO DE REDE:
<pre><code>[root@archlinux ~]# netctl start wireless-[NAME-SSID-NETWORK]</code></pre>

* VERIFICAR SE PEGOU [**IP**]:
<pre><code>[root@archlinux ~]# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp6s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
    link/ether b8:70:f4:33:c8:4c brd ff:ff:ff:ff:ff:ff
3: wlp5s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether ec:55:f9:a2:13:b4 brd ff:ff:ff:ff:ff:ff
    inet 000.000.0.00/00 brd 000.000.0.000 scope global dynamic noprefixroute wlp5s0
       valid_lft 166936sec preferred_lft 166936sec
    inet6 fe80::fb46:b932:3a16:9649/64 scope link noprefixroute
       valid_lft forever preferred_lft forever</code></pre>
##### SAIDA DO COMNADO ACIMA MOSTRA QUE A MAQUINA PEGOU [IP], PARA CERTIFICAR QUE A MAQUINA ESTA NA REDE, REALIZE UM PING NA [URL] DO ARCHLINUX:
<pre><code>[root@archlinux ~]# ping www.archlinux.org
PING www.archlinux.org (95.217.163.246) 56(84) bytes of data.
64 bytes from archlinux.org (95.217.163.246): icmp_seq=1 ttl=54 time=107 ms
64 bytes from archlinux.org (95.217.163.246): icmp_seq=2 ttl=54 time=107 ms
64 bytes from archlinux.org (95.217.163.246): icmp_seq=3 ttl=54 time=107 ms
64 bytes from archlinux.org (95.217.163.246): icmp_seq=4 ttl=54 time=107 ms</code></pre>
##### SE A [URL] DO ARCHLINUX.ORG PINGAR, SUA MAQUINA ESTA CONECTADA NA REDE, CASO CONTRARIO, VERIFICAR AS CONFIGURAÇÕES DE REDE ANTES DE PROSSEGUIR COM O PROCEDIMENTO ABAIXO.

*  Installing the base system:
<pre><code>[root@archlinux ~]# pacstrap -i /mnt base base-devel</code></pre>
TECLE [**ENTER**] PARA INSTALAR TODOS OS PACOTES E CONFIRME A INSTALAÇÃO COM [**YES**]

##### AGUARDAR O TERMINO DA INSTALAÇÃO DA BASE.

##### APOS INSTALAR BASE DO SISTEMA, SEGUIR PROCEDIMENTO ABAIXO:

* Generate fstab:
<pre><code>[root@archlinux ~]# genfstab -U -p /mnt >> /mnt/etc/fstab</code></pre>

* Chroot into the system:
<pre><code>[root@archlinux ~]# arch-chroot /mnt</code></pre>

* Installation packages [**USEFUL**]:
<pre><code>[root@archlinux ~]# pacman -S openssh grub-bios os-prober linux-headers linux-lts linux-lts-headers wpa_supplicant wireless_tools dialog networkmanager network-manager-applet gnome-keyring vim git ntfs-3g ntfsprogs</code></pre>
TECLE [**ENTER**] PARA INSTALAR TODOS OS PACOTES E CONFIRME A INSTALAÇÃO COM [**YES**]

##### AGUARDAR O TERMINO DA INSTALAÇÃO DOS PACOTES ACIMA.
 
##### APOS TODOS PACOTES SEREM INSTALADOS, SEGUIR PROCEDIMENTO ABAIXO:

* Create an initial ramdisk environment:
<pre><code>[root@archlinux ~]# vi /etc/mkinitcpio.conf
HOOKS="base udev autodetect modconf block keyboard encrypt lvm2 filesystems"

DENTRO DO ARQUIVO ACIMA, INCLUIR NA LINHA [HOOKS] AS OPÇÕES [ENCRYPT] [LVM2] EM MINUSCULO, COMO MOSTRA EXEMPLO ACIMA:</code></pre>

* Now generate a kernel image:
<pre><code>[root@archlinux ~]# mkinitcpio -p linux
[root@archlinux ~]# mkinitcpio -p linux-lts</code></pre>

* Configure locale.gen:
<pre><code>[root@archlinux ~]# vi /etc/locale.gen
# Uncomment these 2 lines in /etc/locale.gen

en_US.UTF-8 UTF-8  
pt_BR.UTF-8 UTF-8

SALVAR E FECHAR O ARQUIVO.
EM SEGUIDA EXECUTE O COMANDO ABAIXO:

[root@archlinux ~]# locale-gen
Generating locales...
  en_US.UTF-8... done
  pt_BR.UTF-8... done
Generation complete.</code></pre>

* Configure locale:
<pre><code>[root@archlinux ~]# vi /etc/locale.conf
LANG=en_US.UTF-8

ADICIONAR LINHA ACIMA NO ARQUIVO [LOCALE.CONF]</code></pre>

* Set the [**LANG**] variable for the ramdisk creation:
<pre><code>[root@archlinux ~]# export LANG=en_US.UTF-8</code></pre>

* Hardware clock time:
<pre><code>[root@archlinux ~]# hwclock --systohc --utc</code></pre>

* Enable [**SSHD**]:
<pre><code>[root@archlinux ~]# systemctl enable sshd.service</code></pre>

* Set [**root**] password:
<pre><code>[root@archlinux ~]# passwd</code></pre>

* Change [**/etc/default/grub**]:
<pre><code>[root@archlinux ~]# vi /etc/default/grub
INSERIR INFORMAÇÕES ABAIXO NA LINHA [GRUB_CMDLINE_LINUX_DEFAULT]

GRUB_CMDLINE_LINUX_DEFAULT="cryptdevice=/dev/sda2:Vg_Arch quiet"

SALVAR E FECHAR O ARQUIVO.</code></pre>

* Configure a [**BOOTLOADER**]:
<pre><code>[root@archlinux ~]# grub-install --target=i386-pc --recheck /dev/sda</code></pre>

* Copy [**LOCALE GRUB**]:
<pre><code>[root@archlinux ~]# cp /usr/share/locale/en\@quot/LC_MESSAGES/grub.mo /boot/grub/locale/en.mo</code></pre>

* Create a grub configuration file:
<pre><code>[root@archlinux ~]# grub-mkconfig -o /boot/grub/grub.cfg</code></pre>

* Exit [**arch-chroot**]:
<pre><code>[root@archlinux ~]# exit</code></pre>

* Umount assembly point [**/MNT**] and restart the machine:
<pre><code>[root@archlinux ~]# umount /mnt/boot
[root@archlinux ~]# umount /mnt/home
[root@archlinux ~]# umount /mnt

[root@archlinux ~]# reboot</code></pre>

##### Arch_Linux Successfully Installed!
##### Procedure Created By Cellini!

Done!


