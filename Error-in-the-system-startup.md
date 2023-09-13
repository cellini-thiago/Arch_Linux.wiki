### ERROR AO INICIALIZAR O ARCHLINUX

* ERRO AO INICIALIZAR O SISTEMA

<pre><code>Loading Linux linux-lts ...
error: file `/vmlinuz-linux-lts' not found.
Loading initial ramdisk ...
error: you need to load the kernel first.

Press any key to continue...</code></pre>

**=== SOLVED ===**

##### 1. LIGAR O NOTEBOOK ATRAVÉS DE UM PENDRIVE BOOTAVEL, COM A IMAGEM DO ARCHLINUX.
##### 2. INICIAR UMA NOVA INSTALAÇÃO DO ARCHLINUX.
##### 3. CASO TENHA INSTALADO O ARCHLINUX COM **Encrypted**, LOGAR COM A SENHA QUE FOI DEFINIDA.

<pre><code>[root@archlinux ~]# cryptsetup open /dev/nvme1n1p3 cellini
Enter passphrase for /dev/nvme1n1p2: [DIGITE A SENHA]</code></pre>

OBSERVAÇÃO! NESSE PROCESSO PODE OCORRER DOS DEVICES TROCAREM DE NOME, VALIDAR O NOME CORRETO ATRAVÉS DO COMANDO "fdisk".

4. SCANEAR O(s) VG(s) CRIADO(s);
<pre><code>[root@archlinux ~]# vgscan</code></pre>

5. ATIVAR O(s) VG(s);
<pre><code>[root@archlinux ~]# vgchange -ay</code></pre>

6. MONTAR A PARTIÇÃO DO "root" DENTRO DO /MNT;
<pre><code>[root@archlinux ~]# mount /dev/volgroup_archlinux-lvol_root /mnt</code></pre>

7. LOGAR NA INSTALAÇÃO DO "ARCHLINUX";
<pre><code>[root@archlinux ~]# arch-chroot /mnt</code></pre>

8. REALIZAR AS ALTERAÇÕES NECESSÁRIAS DENTRO DO SO.

* INSTALAR NOVAMENTE O PACOTE DO "linux";
<pre><code>[root@archlinux ~]# pacman -S linux</code></pre>

* ATUALIZAR O SISTEMA;
<pre><code>[root@archlinux ~]# pacman -Syy
[root@archlinux ~]# pacman -Syu</code></pre>

APÓS REALIZAR AS DEVIDAS ALTERAÇÕES...

9. DESLOGUE DA INSTAÇÃO DO SO;
<pre><code>[root@archlinux ~]# exit</code></pre>

10. DESMONTE O FILESYSTEM [ root ];
<pre><code>[root@archlinux ~]# umount -R /mnt</code></pre>

11. REINICIE O NOTEBOOK.

DONE.