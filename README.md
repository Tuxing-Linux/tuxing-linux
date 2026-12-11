#Tuxing Linux

This is the Tuxing Linux distribution's manual
*Features:

-Lightweight

-Uses Musl Libc

-Busybox-based rootfs

-Uses Fluxbox(with Dracula Theme optimized)

-Includes Tiny C Compiler

 
-Designed for low-end hardware

-QEMU testable

*FAQ:

*What's Tuxing Linux?: Tuxing Linux is a Linux distro that aims to support legacy hardware 
and still being a leading-edge distro, providing a good user-experience and supporting as 
old computers as new and powerful computers;

*How light is it?: I did a lot of tests in QEMU and in this version without a graphical Interface, 
it consumes 45-75 mb ram(on free -m command);

*What LIBC it uses?: The Tuxing Linux distro uses the musl libc, 
which provides good performance at low-end devices;

*How did you mount the rootfs: I constructed the rootfs with busybox binaries compiled static, it's a
lightweight choice and can run all binaries in just one.(OBS: It runs ASH instead of BASH);
r.

*Why can't you resolve all now?: To clarify I  am  a 15/16 years old boy that has a busy schedule
(like school, this distro, music and other things). I'm making this distro because I really like
linux and the idea of making something open-source that anyone could use.


--------------------------------------------------------------------------------------------------


**News**:


*We have new members!

Now the system contains MESA3D with softpipe suport!

Now it runs in an img file and initramfs.cpio.zst



--------------------------------------------------------------------------------------------------



Here I'll show how to compile the system and provide the source code:

*Source code that I had to compile/use:

Kernel 7.3.5 LTS
(the kernel used in Tuxing Linux)

Busybox:https://www.busybox.net/downloads/busybox-1.36.1.tar.bz2
(provide the binaries in the rootfs)

Musl:https://musl.libc.org/releases/musl-1.2.6.tar.gz
(lightweight libc)


*Dependencies(need for compile):
(build-essential/base-devel/"Development Tools" include gcc,make, binutils and other essential compilation tools)

Ubuntu/Debian:
sudo apt install build-essential libelf-dev libncurses-dev cpio gzip 

Fedora/RedHat:
sudo dnf groupinstall "Development Tools"
sudo dnf install libelf-devel ncurses-devel cpio gzip

Arch Linux:
sudo pacman -S base-devel elfutils ncurses cpio gzip


*TUXING LINUX .config: I provided that in the project page in github in releases.

*FOR TESTING!*

-QEMU(if you want to test this virtually): 
Fedora/RedHat: sudo dnf install qemu-system-x86

Ubuntu/Debian: sudo apt install qemu-system-x86 qemu-gui-x86

Arch: sudo pacman -S qemu-system-x86



-Initramfs.cpio.gz(if you want to test virtually): it is basically the '/rootfs' folder compressed if you want to test in qemu 

[AFTER DOWNLOADING ALL ABOVE]
You have to go to the folder that you downloaded all(like: distro-downloads) and extract the kernel image:

cd /home/linux/distro-downloads
tar -xf linux-7.3.5.tar.xz  

After this you copy my .config:

cp .config linux-7.3.5/
cd linux 7.3.5

Now you compile the kernel:

make -j$(nproc) bzImage

After that you can go to the original folder:

cd /home/linux/distro-downloads

And run this command in terminal:

qemu-system-x86_64 -m 2500M -drive file=~/yourdirectory/imagem.img,format=raw -kernel ~/yourdirectory/bzImage -append "root=/dev/sda rw

Congratulations! Now you are testing the Tuxing Linux distro

(Optional):

So this was some steps to you build my system using the files that i have provided in GitHub to get the same result in less time
but if you want to do it more manual just following the steps that i did to make my rootfs you can:

sudo mkdir -p /home/linux/distro-downloads/rootfs

cd /home/linux/distro-downloads/rootfs

sudo mkdir bin usr var etc sbin proc dev lib sys

After this you already have the same structure of the rootfs that i have made. Now if you want 
you can extract my initramfs.cpio.gz and copy the binaries or you can download and compile by your own
and change what you want. Be free to do what you want to do, this project is aiming to help.


If someone can contribute to this project would help a lot



I would really appreciate.
Sorry for being so tiny this is just the 0.1 version and i'll improve up and add graphical things.

Linux® is the registered trademark by Linus Torvalds
This projects uses software under the GNU General Public License v2(GPLv2)
Musl Libc is licensed under the MIT License
BusyBox is licensed under the GNU General Public License v2(GPLV2)


-Ricardo Otávio Mariano da Silva [07/05/2026]

