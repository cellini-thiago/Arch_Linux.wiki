### ERROR AO ESTENDER LVOLS NO ARCH LINUX

#### SEGUE ERROS QUE PODEM OCORRER NA EXTENSÃO DE UM FILESYSTEM NO ARCHLINUX COMO SISTEMA DE ARQUIVO "XFS"...

* mkfs.xfs ...
<pre><code>[root@archlinux ~]# mkfs.xfs /dev/mapper/volgroup_archlinux-lvol_root
/usr/sbin/fsadm line 514 xfs_info command not found archlinux</code></pre>

* resize2fs ...
<pre><code>[root@archlinux ~]# resize2fs /dev/mapper/volgroup_archlinux-lvol_root
couldn't find valid filesystem superblock</code></pre>


**=== [ SOLVED ] ===**

1. INSTALAR O PACOTE "xfsprogs"
<pre><code>[root@archlinux ~]# pacman -S xfsprogs</code></pre>

2. POS ISNTALAÇÃO, ESTENDER O "LVOL" ATRAVÉS DO SEGUINTE COMANDO;
<pre><code>[root@archlinux ~]# xfs_growfs /dev/mapper/volgroup_archlinux-lvol_root -D size</code></pre>

3. VALIDE SE O FILESYSTEM FOI ESTENDIDO;
<pre><code>[root@archlinux ~]# df -hTP /
Filesystem                               Type  Size  Used Avail Use% Mounted on
/dev/mapper/volgroup_archlinux-lvol_root xfs    40G   31G  9.6G  77% /</code></pre>

#### FILESYSTEM ESTENDIDO COM ÊXITO!

### xfs_growfs
> Utilitários para gerenciar o sistema de arquivos XFS

 <pre><code> Arch Linux --->>>  pacman -S xfsprogs
 Debian --->>>      apt-get install xfsprogs
 Ubuntu --->>>      apt-get install xfsprogs
 Alpine --->>>      apk add xfsprogs
 Kali Linux --->>>  apt-get install xfsprogs
 CentOS --->>>      yum install xfsprogs
 Fedora --->>>      dnf install xfsprogs
 Raspbian --->>>    apt-get install xfsprogs
 Dockerfile --->>>  dockerfile.run/xfs_growfs
 Docker --->>>      docker run cmd.cat/xfs_growfs xfs_growfs</code></pre>

DONE!