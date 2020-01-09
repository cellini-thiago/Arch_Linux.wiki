#### Contents
>* **1 Update system**
>* **2 Create user**
>* **3 Enable dhcpcd**
>* **4 Install xorg**
>* **5 Install xorg additional**
>* **6 Install GNOME 3**
>* **7 Install true types fonts**
>* **8 Enable GDM and uncoment WaylandEnable**

#### Update system
<pre><code>$ pacman -Syu
# (or)
$ pacman --sync --refresh --sysupgrade</code></pre>

#### Create user
<pre><code>$ useradd -m -g users -G audio,games,log,lp,optical,power,scanner,storage,video,wheel -s /bin/bash cellini
$ passwd cellini
$ vi /etc/sudoers.d/cellini
## cellini ALL=(root) NOPASSWD:/bin/su</code></pre>

#### Enable dhcpcd
<pre><code>$ systemctl start dhcpcd</code></pre>

#### Install xorg
<pre><code>$ pacman -S xorg</code></pre>

#### Install xorg additional
<pre><code>$ pacman -S xterm xorg-xclock xorg-twm xorg-xinit xorg-server-utils</code></pre>

#### Install GNOME 3
<pre><code>$ pacman -Syy gnome gnome-extra gnome-tweak-tool</code></pre>

#### Install true types fonts
<pre><code>$ pacman -S ttf-dejavu</code></pre>

#### Enable GDM and uncoment WaylandEnable
<pre><code>$ systemctl enable gdm
$ vi /etc/gdm/custom.conf
-------------------
WaylandEnable =false</code></pre>

Done!