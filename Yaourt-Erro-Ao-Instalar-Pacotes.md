## Yaourt Erro Ao Instalar Pacotes

* AO INSTALAR UM PACOTE VIA [YAOURT] E RECEBER O ERRO DE **libalpm.so.13**, SEGUIR STEP ABAIXO:

<code><pre>[cellini@archlinux ~/git/yaourt]$ yaourt notepadqq
package-query: error while loading shared libraries: libalpm.so.13: cannot open shared object file: No such file or directory</pre></code>

### SOLVED:

* LISTE OS PACOTES "libalpm.so":

<code><pre>[cellini@archlinux ~/git/yaourt]$ ls -l /usr/lib/libalpm.so*
lrwxrwxrwx 1 root root     13 Mar 15 14:46 /usr/lib/libalpm.so -> libalpm.so.14
lrwxrwxrwx 1 root root     17 Mar 15 14:46 /usr/lib/libalpm.so.14 -> libalpm.so.14.0.0
-rwxr-xr-x 1 root root 247784 Mar 15 14:46 /usr/lib/libalpm.so.14.0.0</pre></code>

#### NOTE QUE NÃO EXISTE O PACOTE "libalpm.so" NA VERSÃO 13.

#### NESSE CASO, CRIAR UM LINK PARA A VERSÃO 13 DO PACOTE "libalpm.so":

<code><pre>[cellini@archlinux ~/git/yaourt]$ sudo ln -s /usr/lib/libalpm.so.14.0.0 /usr/lib/libalpm.so.13</pre></code>

* LISTE NOVAMENTE OS PACOTES "libalpm.so":

<code><pre>[cellini@archlinux ~/git/yaourt]$ sudo ln -s /usr/lib/libalpm.so.14.0.0 /usr/lib/libalpm.so.13
[sudo] password for cellini: 
[cellini@archlinux ~/git/yaourt]$ ls -l /usr/lib/libalpm.so*
lrwxrwxrwx 1 root root     13 Mar 15 14:46 /usr/lib/libalpm.so -> libalpm.so.14
lrwxrwxrwx 1 root root     26 Apr 25 21:21 /usr/lib/libalpm.so.13 -> /usr/lib/libalpm.so.14.0.0
lrwxrwxrwx 1 root root     17 Mar 15 14:46 /usr/lib/libalpm.so.14 -> libalpm.so.14.0.0
-rwxr-xr-x 1 root root 247784 Mar 15 14:46 /usr/lib/libalpm.so.14.0.0</pre></code>

#### NOTE QUE O LINK DO PACOTE "libalpm.so.13" FOI CRIADO:

#### TENTAR INSTALAR UM PACOTE NOVAMENTE:

<code><pre>[cellini@archlinux ~/git/yaourt]$ yaourt notepadqq
1 extra/notepadqq 2.0.0beta-1
    Notepad++-like text editor for Linux
==> Enter n° of packages to be installed (e.g., 1 2 3 or 1-3)
==> ---------------------------------------------------------
==> </pre></code>

DONE!