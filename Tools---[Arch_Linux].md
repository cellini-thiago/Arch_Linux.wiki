* **Contents**
> * **1 Tools to work**
> * **2 Skype for linux**
> * **3 Google Chrome**
> * **4 Chrome GNOME shell Extensions**
> * **5 GNOME extensions**
> * **6 NetworkManager instalation and configuration**
> * **7 Keyboard configuration in GNOME**

#### Tools to work
<pre><code>$ pacman -S terminator atom git vim rapidSVN krdc
$ yaourt -S slack spotify
client e-mail
pycharm
java visualvm
inteliJ
sky</code></pre>

#### Skype for linux
<pre><code>$ cd ~
$ git clone https://aur.archlinux.org/skypeforlinux.git
$ cd skypeforlinux
$ makepkg -s
$ pacman -U *.pkg.tar.xz
## AUR URL ##
https://aur.archlinux.org/packages/skypeforlinux/</code></pre>

#### Google Chrome
<pre><code>$ cd ~
$ git clone https://aur.archlinux.org/google-chrome.git
$ cd google-chrome
$ makepkg -s
$ pacman -U *.pkg.tar.xz
## AUR URL ##
https://aur.archlinux.org/packages/google-chrome/</code></pre>

#### Chrome GNOME shell Extensions
<pre><code>$ cd ~
$ git clone https://aur.archlinux.org/chrome-gnome-shell-git.git
$ cd chrome-gnome-shell-git
$ makepkg -s
$ pacman -U *.pkg.tar.xz
## AUR URL ##
https://aur.archlinux.org/packages/chrome-gnome-shell-git</code></pre>

#### GNOME extensions
<pre><code>Dash to Dock
User Themes</code></pre>

#### NetworkManager instalation and configuration
<pre><code>$ pacman -S wpa_supplicant wireless_tools networkmanager network-manager-applet gnome-keyring
$ systemctl enable NetworkManager ; systemctl start NetworkManager
$ netctl disable <profile> ; netctl stop <profile>
$ reboot</code></pre>

#### Keyboard configuration in GNOME
<pre><code>$ vi /etc/locale.gen
# Uncomment these 2 lines in /etc/locale.gen
--------------------
en_US.UTF-8 UTF-8
pt_BR.UTF-8 UTF-8
--------------------
$ sudo locale-gen
# Open "Region & Language"
# Add Portuguese (Brazil) in "Input Sources" and remove "United States"
# Configure keyboard for the xsession
$ setxkbmap -model abnt2 -layout br -variant abnt2</code></pre>

Done!