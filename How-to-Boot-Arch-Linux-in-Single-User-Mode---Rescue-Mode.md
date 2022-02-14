## How to Boot Arch Linux in Single User Mode / Rescue Mode

> ### Booting any Linux distribution into single user mode (or rescue mode) is one of the important troubleshooting methods that every Linux geek should know. In this guide we will demonstrate how to boot Arch Linux into a single user mode or rescue mode. There can be different scenarios where we need to boot arch linux into single user mode, some of these scenarios are listed below:

* Reset Forgotten user’s password including root
* Update /etc/fstab file
* Repair corrupted file system
* Release space from the file system which is 100 % utilized.
* Start & stop any application service at boot time

Let’s dive into the single user mode booting steps.

**Step 1. Reboot Arch Linux & Interrupt booting**

* Reboot the Arch Linux and go the the grub boot loader screen, choose the first option ‘Arch Linux’ as shown below:

![https://www.linuxtechi.com/wp-content/uploads/2020/12/Choose-Arch-Linux-Single-User-Mode.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2020/12/Choose-Arch-Linux-Single-User-Mode.png?ezimgfmt=ng:webp/ngcb22)

**Step 2. Append an argument ‘init=/bin/bash’ to boot in single user mode**

* Press ‘e’ to enter in the edit mode and add ‘init=/bin/bash’ at the end of the line which starts with ‘linux’ word. Example is shown below

![https://www.linuxtechi.com/wp-content/uploads/2020/12/Single-UserMode-Entry-Grub-Arch-Linux.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2020/12/Single-UserMode-Entry-Grub-Arch-Linux.png?ezimgfmt=ng:webp/ngcb22)

Now press ‘Ctrl-x‘ or F10 to boot Arch Linux in single user mode. Below window confirms that we have entered in single user mode or rescue mode.

![https://www.linuxtechi.com/wp-content/uploads/2020/12/Rescue-shell-arch-linux.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2020/12/Rescue-shell-arch-linux.png?ezimgfmt=ng:webp/ngcb22)

**Step 3. Mount root file system & perform troubleshooting**

* To run commands and perform troubleshooting steps, we have to first mount root file system (/) in read write mode.

* Run following command to mount / file system in read write mode.

<pre><code># mount -n -o remount,rw /</code></pre>

![https://www.linuxtechi.com/wp-content/uploads/2020/12/Mount-slash-filesystem-read-write-mode-archlinux.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2020/12/Mount-slash-filesystem-read-write-mode-archlinux.png?ezimgfmt=ng:webp/ngcb22)

* Now perform troubleshooting steps like resetting the forgotten root password and edit /etc/fstab file.

![https://www.linuxtechi.com/wp-content/uploads/2020/12/Reset-Root-Password-ArchLinux-Rescue-Mode.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2020/12/Reset-Root-Password-ArchLinux-Rescue-Mode.png?ezimgfmt=ng:webp/ngcb22)

* Once you are done with all the troubleshooting steps then execute the command ‘exec /sbin/init’ to save changes & start Arch Linux.

![https://www.linuxtechi.com/wp-content/uploads/2020/12/Save-Changes-Reboot-ArchLinux.png?ezimgfmt=ng:webp/ngcb22](https://www.linuxtechi.com/wp-content/uploads/2020/12/Save-Changes-Reboot-ArchLinux.png?ezimgfmt=ng:webp/ngcb22)

**That’s all from this guide. I hope, now you have better understanding on how to boot arch linux in single user mode or rescue mode.**

Done!