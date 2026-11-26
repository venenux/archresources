# artix install Guide

**Notes on installing VenenuX Arch Linux on AMD64 UEFI systems**

## Support and Feedback

**Issues**: https://codeberg.org/venenux/archresources/issues/new or also 
https://t.me/opentechnologies or https://t.me/latam_programadores or also 
if you want direct communication join to https://t.me/+W94Jx4A4AzdkMmYx

## Step 1 - Booting Preinstallation medium

1. **Download Artix Linux** from https://mirror3.artixlinux.org/iso/artix-base-openrc-20261102-x86_64.iso
   but **if you already has a running linux then skip and goto Step 02** below.

2. **Then find http downloadas and the archive** named 
   like `artix-base-openrc-2026MMDD-x86_64.iso` 
   or any other file ended with `.iso` suffix.

3. **Use USB or CD/DVD image** medium as USB stick or as CD/DVD rom
   and then **Boot live medium** into **Artix from CD-ROM** menu item

## Step 2 - Preconfiguring installer

4. **Software Requeriments** in the preinstalation running linux/live medium:

   * artools >= 0.38 https://gitea.artixlinux.org/artix/artools
   * coreutils >= v8.15 https://www.gnu.org/software/coreutils/#download
   * util-linux >= 2.39 https://www.kernel.org/pub/linux/utils/util-linux/
   * gawk or awk https://ftp.gnu.org/gnu/gawk/
   * bash >= 4.1 http://tiswww.case.edu/php/chet/bash/bashtop.html#Availability
   * dosfstools (EFI mounting partition) https://github.com/dosfstools/dosfstools/releases
   * pacman-package-manager > 5 https://gitlab.archlinux.org/pacman/pacman/-/releases
   * internet connection working and running

5. **Pacman setup bootstrap, login as root** as the live medium points 
   and then run as root (only if you boot non Artix live medium):

```
pacman-key --init

pacman-key --populate artix

cat > /etc/pacman.conf << EOF
[options]
HoldPkg = pacman glibc
Architecture = auto
DownloadUser = alpm
SigLevel    = Never
LocalFileSigLevel = Never
[system]
Include = /etc/pacman.d/mirrorlist
[world]
Include = /etc/pacman.d/mirrorlist
[galaxy]
Include = /etc/pacman.d/mirrorlist
[extra]
Include = /etc/pacman.d/mirrorlist-arch
EOF

mkdir -p /etc/pacman.d

cat > /etc/pacman.d/mirrorlist << EOF
Server = https://mirrors.rit.edu/artixlinux/\$repo/os/\$arch
Server = https://mirrors.cicku.me/artix/\$repo/os/\$arch
EOF
cat > /etc/pacman.d/mirrorlist-arch << EOF
Server = http://mirror.csclub.uwaterloo.ca/archlinux/\$repo/os/\$arch
Server = http://mirrors.sonic.net/archlinux/\$repo/os/\$arch
EOF

pacman -Sy
```

> **Warning** do not performs `-Syu` or kernel will be erased!

## Step 3 - Disk partitioning

6. **Partitioning** the main storage device using `fdisk` utility. 
   You can find storage device name using `lsblk -o NAME,MODEL,SIZE` command.
   Here the `/dev/sda` disk will be used and there are the process:

```
$ fdisk /dev/sda
                [this command will erase all partition to clean the disk]
Command (m for help): g

                [create partition 1: efi]
Command (m for help): n
Partition number (1-128, default 1): Enter ↵
First sector (..., default 2048): Enter ↵
Last sector ...: +512M

                [create partition 2: main]
Command (m for help): n
Partition number (2-128, default 2): Enter ↵
First sector (..., default ...): Enter ↵
Last sector ...: +128G The root directory of OS

                [create partition 3: swap]
Command (m for help): n
Partition number (3-128, default 3): Enter ↵
First sector (..., default ...): Enter ↵
Last sector ...: +8G At leas double your ram or minimal 8G swap;

                [create partition 4: home]
Command (m for help): n
Partition number (4-128, default 4): Enter ↵
First sector (..., default ...): Enter ↵
Last sector ...: Enter ↵

                [change partition types]
Command (m for help): t
Partition number (1-4, default 1): 1
Partion type or alias (type L to list all): 1
Command (m for help): t
Partition number (1-4, default 2): 2
Partion type or alias (type L to list all): 20
Command (m for help): t
Partition number (1-4, default 3): 3
Partion type or alias (type L to list all): 19
Command (m for help): t
Partition number (1-4, default 4): 4
Partion type or alias (type L to list all): 20

                [write partitioning to disk]
Command (m for help): w
```

> **Warning**: The block show you the process .. commands are just the single letters, output is show to you as better oriented process.. this is a step that cannot be automated, unless you use `parted`

> **Warning**: Partition 4 will use the rest of the disk; it is **recommended** that you do not use all of it but **leave at least 8 megabytes free at the end** of the disk.

## Step 4 - Create filesystems and mount target

7. **Format partitions**, run as root user those commands:

```
mkfs.fat -F 32 -S 512 -n EFI /dev/sda1

mkfs.ext4 -b 1024 -L ROOTAR /dev/sda2

mkfs.ext4 -b 1024 -L HOMEAR /dev/sda4

mkswap -L SWAPAR /dev/sda3
```

8. **Mount filesystems** to the `/mnt/lx` in running linux as root user:

```
mkdir -p /mnt/lx

mount -t ext4 -o rw,relatime,exec,dev,suid,barrier=0,errors=remount-ro,commit=900,nofail /dev/sda2 /mnt/lx

mkdir -p /mnt/lx/boot/efi /mnt/lx/home

mount -t vfat -o rw,umask=0077,iocharset=ascii,shortname=mixed,nofail /dev/sda1 /mnt/lx/boot/efi

mount -t ext4 -o rw,relatime,exec,nodev,nosuid,barrier=0,errors=remount-ro,commit=1800,nofail /dev/sda4 /mnt/lx/home

swapon -o pri=1,nofail /dev/sda3
```

## Step 5 - Installing the base system with basestrap

9. **basestrap and chroot system** on mounted filesystem, tke care becouse 
   **untill Step 10 all the commands will be made into the chroot**, but 
   the command will put in prompt **the word `CHROOT`, if you dont see it** 
   that word, **must again do the `chroot` command**, so run as root then:

```
basestrap -i /mnt/lx base nano iptables openrc elogind-openrc

fstabgen -U -p /mnt/lx > /mnt/lx/etc/fstab

artix-chroot /mnt/lx /bin/bash --login
```

1.   **Setup base system** on the new future system, setup locales, 
   setup clock, setup timezone, configure hostname, run inside chroot:

```
export PS1='[CHROOT] \w\$'

pacman -Syu --noconfirm linux-lts linux-lts-headers linux-firmware mkinitcpio \
 wget less man-db iptables gawk perl psmisc artools acpid sed

sed -i 's|#en_US.UTF-8|en_US.UTF-8|g' /etc/locale.gen
sed -i 's|#es_MX.UTF-8|es_MX.UTF-8|g' /etc/locale.gen
sed -i 's|#es_VE.UTF-8|es_VE.UTF-8|g' /etc/locale.gen
sed -i 's|#es_ES.UTF-8|es_ES.UTF-8|g' /etc/locale.gen
sed -i 's|#ru_RU.UTF-8|ru_RU.UTF-8|g' /etc/locale.gen

locale-gen

echo "LANG=en_US.UTF-8" > /etc/locale.conf

ln -sf /usr/share/zoneinfo/America/Caracas /etc/localtime

hwclock --systohc

echo venenux > /etc/hostname

cat > /etc/hosts << EOF
127.0.0.1 localhost
::1       localhost
127.0.1.1 venenux
EOF

hostname venenux
```

11. **Userspace and privilegie escalation** so add new users 
   and setup privilegies by run inside chroot:

```
pacman -Syu --noconfirm bash xdg-user-dirs

useradd -m -G audio,video,disk,games,users,network,input,optical -s /bin/bash general

echo "root:newpass" | chpasswd

echo "general:newpass" | chpasswd

pacman -Syu --noconfirm doas

cat > /etc/doas.conf << EOF
permit nopass root
permit :wheel
permit general
EOF

doas -u general xdg-user-dirs-update
```

## Step 6 - Base system software userspace and networking

12. **Networking, coreutils, archivers, editors** to install inside chroot:

```
pacman -Syu --noconfirm dhcpcd networkmanager networkmanager-openrc openssh openssh-openrc

rc-update add NetworkManager default

rc-update add sshd

pacman -Syu --noconfirm chrony chrony-openrc

rc-update add chrony

pacman -Syu --noconfirm --needed mc nano coreutils elfutils \
 arj binutils bzip2 cpio gzip lhasa lrzip lz4 7zip tar zip \
 xz zstd unzip unrar libunrar atool lzop unace file \
 exfatprogs dosfstools f2fs-tools e2fsprogs ntfs-3g \
 squashfs-tools udftools xfsprogs \
 cdrtools dvd+rw-tools cabextract gawk
```

13. **wordlist and dictionary** support on system

```
pacman -Syu --noconfirm aspell hunspell ispell enchant gspell \
 aspell-en aspell-de aspell-it aspell-es aspell-ru \
 hunspell-en_us hunspell-de hunspell-es_any hunspell-ru \
 hyphen-en hyphen-es mythes-es
```

## Step 7 - Extents software package : AUR and makepkg

14. **Configure AUR and makepkg.conf** Pacman handles pre-built packages
AUR packages **needs an AUR helper (yay)** and must be build on install!

```
pacman -Syu --noconfirm --needed base-devel git go

doas -u general mkdir -p /home/general/Devel

doas -u general git clone https://aur.archlinux.org/yay.git /home/general/Devel/yay

doas -u general makepkg -D /home/general/Devel/yay

rm yay-debug*zst

pacman -U --noconfirm /home/general/Devel/yay/yay*.zst

pacman -Rdd --noconfirm sudo

doas -u general yay -Syu --noconfirm --needed doas-sudo-shim

mkdir -p /usr/src/makepkg

chown general:wheel /usr/src/makepkg

chmod 775 /usr/src/makepkg

GARCH=$(gcc -march=native -Q --help=target | grep -- '-march=' | cut -f3 | head -n1)

GTUNE=$(gcc -mtune=native -Q --help=target | grep -- '-mtune=' | cut -f3 | head -n1)

sed -i "s|-march=[^[:space:]]*|-march=$GARCH|" /etc/makepkg.conf

sed -i "s|-mtune=[^[:space:]]*|-mtune=$GTUNE|" /etc/makepkg.conf

sed -i "s|.*PACMAN_AUTH=.*|PACMAN_AUTH=(doas)|" /etc/makepkg.conf
```

## Step 8 - Extents hardware support : RAM usage and more devices

15. **Extend wireless support** bluetooth support and improve devices:

```
doas -u general yay -Syu --noconfirm --needed dkms ncurses procps-ng \
 wpa_supplicant net-tools netdiscover nmap vulscan rkhunter \
 lshw acpi htop tree socat lsof unhide psmisc usb_modeswitch alsa-utils \
 libgudev udisks2 bluez bluez-utils blueman arandr upower sane

pacman -S bluez-openrc

rc-update add bluetoothd
```

16. **Log2ram and cache tmpfs to save life of SSD** also if HDD then will improve 
   disk speed using ram to write into RAM that files and not into disk!

```
doas -u general yay -Syu --noconfirm log2ram 

sed -i 's/^SIZE=.*/SIZE=1024M/' /etc/log2ram.conf

journalctl --vacuum-size=16M

rc-update add log2ram

mkdir -pv /var/cache/pacman/pkg
rm -rf /var/cache/pacman/pkg/*

doas -u general yay -Scc --noconfirm

mount -t tmpfs -o rw,nodev,nosuid,size=4G,noatime tmpfs /var/cache/pacman/pkg

genfstab -P -U -f /var/cache / >> /etc/fstab
```

17. **Improve CPU performance** by scaling frecuency processor but 
    of course will drain more battery, to change a more conservative 
    just check `cpupower frequency-info --governors` and change it:

```
doas -u general yay -Syu --noconfirm cpupower cpupower-openrc

echo passive > /sys/devices/system/cpu/intel_pstate/status

sed -i s/.*GOVERNOR=.*/GOVERNOR=performance/ /etc/default/cpupower-service.conf

sed -i s/.*PERF_BIAS=.*/PERF_BIAS=4/ /etc/default/cpupower-service.conf

sed -i s/.*EPP=.*/EPP=balance_performance/ /etc/default/cpupower-service.conf

rc-update add cpupower

rc-service cpupower start

cpupower -c all set -b 4 -e performance -t 1

rc-service power-profiles-daemon stop

rc-update rm power-profiles-daemon
```

18. **Extend monitor support** to control your monitor:

```
doas -u general yay -Syu --noconfirm brightnessctl ddcci-probe-git ddcutil

doas -u general mkdir -p /home/general/Devel

doas -u general git clone https://codeberg.org/venenux/archpackages /home/general/Devel/archpackages

doas -u general makepkg -i -D /home/general/Devel//archpackages/ddcci-driver-linux-dkms-git

modprobe ddcci_backlight

echo ddcci_backlight > /etc/modules-load.d/ddcibacklight

ddcci_probe.sh

gpasswd -a general i2c

ddcutil detect
```

19. **Enable printing support**: also optionally install hp plugins 
   for firmware updates by using `doas hpsetup -i`

```
pacman -S --noconfirm cups cups-filters cups-pdf system-config-printer cups-openrc

rc-update add cupsd

pacman -S --noconfirm foomatic-db-gutenprint-ppds \
 foomatic-db-engine foomatic-db-nonfree-ppds foomatic-db-nonfree \
 hplip gutenprint

cups-genppdupdate
```

20. **Use avahi services to auto discover new devices**, you 
   can browse manually by run `avahi-browse --all`:

```
pacman -S --noconfirm avahi nss-mdns avahi-openrc

sed -i s/.*disallow-other-stacks.*/disallow-other-stacks=yes/ /etc/avahi/avahi-daemon.conf

rc-update add avahi-daemon

rc-service avahi-daemon start
```

21. **[Optional] Improve laptop battery usage with TLP** - 
   only use this if you are on laptop, or will decrease performance..

```
pacman -S --noconfirm tlp tlp-rdw tlp-pd tlp-openrc

rc-update add tlp
```

## Step 9 - Finish installation and enable booting

22. **Improve font reading at VT console boot**:

```
pacman -S --noconfirm terminus-font

setfont ter-124n

cat > /etc/conf.d/consolefont << EOF
consolefont="ter-124n"
EOF

rc-update add consolefont boot

rc-service consolefont restart
```

23. **Refine boot initrd and hibernation support** using the first partition 
   only, detect first SWAP partition and then.. all of this is outside 
   of secure boot, so disable it! No encripted fs neither raid setups!

```
pacman -Syu --noconfirm efibootmgr grub os-prober

SWAPID=$(grep swap /etc/fstab | sed 's/   */:/g' | cut -d: -f1 | cut -f1 | cut -d' ' -f1 | grep -v "#" | head -n1)

ROOTID=$(grep -E '/ +|\t/ +' /etc/fstab | sed 's/   */:/g' | cut -d: -f1 | cut -f1 | cut -d' ' -f1 | grep -v "#" | head -n1)

CMDLIN="loglevel=3 efi=runtime elevator=noop vsyscall=emulated iommu=on acpi_enforce_resources=lax iomem=relaxed resume=$SWAPID"

sed -i s/^HOOKS.*/"HOOKS=(base udev keyboard autodetect microcode resume modconf kms block filesystems)"/ /etc/mkinitcpio.conf

mkinitcpio -P

sed -i s/GRUB_CMDLINE_LINUX_DEFAULT.*/"GRUB_CMDLINE_LINUX_DEFAULT=\"$CMDLIN\""/ /etc/default/grub

sed -i s/GRUB_SAVEDEFAULT.*/"GRUB_SAVEDEFAULT=false"/ /etc/default/grub

sed -i s/GRUB_GFXPAYLOAD_LINUX.*/"GRUB_GFXPAYLOAD_LINUX=keep"/ /etc/default/grub

sed -i s/.*GRUB_DISABLE_LINUX_UUID.*/"GRUB_DISABLE_LINUX_UUID=false"/ /etc/default/grub

sed -i s/.*GRUB_DISABLE_OS_PROBER.*/"GRUB_DISABLE_OS_PROBER=false"/ /etc/default/grub

grub-install --target=x86_64-efi --efi-directory=/boot/efi/ --bootloader-id=ArchLinux --removable

grub-mkconfig -o /boot/grub/grub.cfg
```

## Step 10 base desktop packages

24.  **install base desktop packages**

```
pacman -Rnsc --noconfirm $(pacman -Qsq thunar)

pacman -Rnsc --noconfirm $(pacman -Qsq xfce)

pacman -Scc --noconfirm

pacman -Syu artix-archlinux-support

pacman -Syu --noconfirm --needed gtk4 gtk3 qt6 qt5 \
 galculator tint2 arandr upower accountsservice desktop-file-utils \
 gtk-update-icon-cache gtkmm3 gtkmm-4.0 xdg-user-dirs-gtk \
 ttf-dejavu ttf-croscore ttf-ibm-plex noto-fonts noto-fonts-cjk \
 menu-cache gvfs sane simple-scan gvfs-gphoto2 gvfs-mtp \
 gvfs-afc ifuse gvfs-goa gvfs-onedrive gvfs-wsdd gvfs-smb libx11 \
 jgmenu tint2 viewnior python-pyxdg xdg-utils shared-mime-info
```

25.  **install x11 xorg base packages and extend networking**


```
pacman -Syu --noconfirm --needed linux-firmware-other mesa \
 linux-firmware-intel linux-firmware-radeon vulkan-radeon vulkan-intel \
 radeontop xf86-video-amdgpu xf86-video-ati xf86-input-libinput xf86-video-intel \
 xf86-input-libinput xf86-input-evdev libinput xorg-xinput \
 xdotool xorg-xkill gdk-pixbuf2 gdk-pixbuf-xlib \
 libxrandr libxinerama libxcursor libxtst libxss mesa-utils \
 xorg-fonts-75dpi xorg-fonts-100dpi xorg-xdpyinfo xorg-xinit \
 lightdm lightdm-gtk-greeter openbox lxappearance lxappearance-obconf \
 dbus dbus-openrc lightdm-openrc sakura pcmanfm

cat > /etc/X11/Xwrapper.config << EOF
needs_root_rights = yes
EOF

cat > /etc/X11/xorg.conf.d/40-screen.conf << EOF
  Section "InputClass"
      Identifier "libinput touchpad catchall"
      MatchIsTouchpad "on"
      MatchDevicePath "/dev/input/event*"
      Driver "libinput"
      Option "Tapping" "on"
  EndSection
EOF

rc-update add lightdm

rc-service lightdm start
```

## Step 15 Theme and GTK to QT integration

```
doas -u general yay -Syu --noconfirm --needed gtk2-ng-git gtkglext gtkmm gtkspell gtk-nocsd-git

cat > /etc/X11/xinit/xinitrc.d/51-gtk-nocsd.sh << EOF
#!/bin/sh
              export LD_PRELOAD="/usr/lib/libgtk-nocsd.so.0\${LD_PRELOAD:+:\$LD_PRELOAD}"
EOF
chmod 755 /etc/X11/xinit/xinitrc.d/51-gtk-nocsd.sh

doas -u general yay -Syu gnome-themes-extra gnome-themes-extra-gtk2 gtk-engines qt5gtk2 qt6gtk2

cat > /etc/xdg/openbox/environment << EOF
QT_STYLE_OVERRIDE=gtk2
QT_QPA_PLATFORMTHEME=gtk2
SAL_GTK_USE_PIXMAPPAINT=1
SAL_USE_VCLPLUGIN=gtk
MUFFIN_NO_SHADOWS=1
GTK_OVERLAY_SCROLLING=0
GSK_RENDERER=gl
CLUTTER_BACKEND="x11,*"
EOF

wget https://github.com/cat-in-136/FlatSurfacesTheme/archive/refs/tags/v0.9.tar.gz -O /root/FlatSurfacesTheme.tar.gz
tar -xzf /root/FlatSurfacesTheme.tar.gz  -C /root/
mv /root/FlatSurfacesTheme-0.9/FlatSurfaces* /usr/share/themes/

git clone https://github.com/yeyushengfan258/win11-icon-theme
cd win11-icon-theme
./install.sh -d /usr/share/icons

mkdir -p /etc/gtk-4.0 /etc/gtk-3.0 /etc/gtk-2.0

cat > /etc/gtk-2.0/gtkrc << EOF
gtk-theme-name=FlatSurfacesOnTheNight
gtk-icon-theme-name=Win11-dark
gtk-toolbar-style=GTK_TOOLBAR_ICONS
gtk-toolbar-icon-size=GTK_ICON_SIZE_SMALL_TOOLBAR
gtk-application-prefer-dark-theme = true
gtk-button-images=1
gtk-menu-images=1
gtk-enable-event-sounds=1
gtk-enable-input-feedback-sounds=0
gtk-xft-antialias=1
gtk-xft-hinting=1
EOF

cat > /etc/gtk-3.0/settings.ini << EOF
[Settings]
gtk-theme-name=FlatSurfacesOnTheNight
gtk-icon-theme-name=Win11-dark
gtk-font-name=DejaVu Sans 12
gtk-cursor-theme-name=Adwaita
gtk-cursor-theme-size=24
gtk-toolbar-style=GTK_TOOLBAR_ICONS
gtk-toolbar-icon-size=GTK_ICON_SIZE_SMALL_TOOLBAR
gtk-button-images=1
gtk-menu-images=1
gtk-enable-event-sounds=1
gtk-enable-input-feedback-sounds=1
gtk-xft-antialias=1
gtk-xft-hinting=1
gtk-xft-hintstyle=hintslight
gtk-xft-rgba=rgb
gtk-application-prefer-dark-theme = true
EOF

cat > /etc/gtk-4.0/settings.ini << EOF
[Settings]
gtk-theme-name=FlatSurfacesOnTheNight
gtk-icon-theme-name=Win11-dark
gtk-font-name=DejaVu Sans 12
gtk-cursor-theme-name=Adwaita
gtk-cursor-theme-size=24
gtk-toolbar-style=GTK_TOOLBAR_ICONS
gtk-toolbar-icon-size=GTK_ICON_SIZE_SMALL_TOOLBAR
gtk-button-images=1
gtk-menu-images=1
gtk-enable-event-sounds=1
gtk-enable-input-feedback-sounds=1
gtk-xft-antialias=1
gtk-xft-hinting=1
gtk-xft-hintstyle=hintslight
gtk-xft-rgba=rgb
gtk-application-prefer-dark-theme = true
gtk-hint-font-metrics=1
EOF

```

## Step 16 internet browsing and gaming

```
doas -u general yay -Syu --noconfirm --needed brave-bin vivaldi telegram-desktop

doas -u general wget pxg-linux.zip

doas -u general unzip -d /home/general/Opt/pokexgame pxe-linux.zip

doas -u general mkdir -p /home/general/.local/share/applications

doas chmod +x /home/general/Opt/pokexgame/pxgme-linux

/home/general/Opt/pokexgame/pxgme-linux

cp /home/general/Opt/pokexgame/pxgme.desktop /home/general/.local/share/applications
```


26. **Exit the chroot installation  and restart**, take note that 
   all the commands were made into the chroot and be carefully becouse
   all the time **the word CHROOT must appears always, if you dont see it** 
   then, **must again do the `chroot` command and repeat all**, so 
   exits and reboot as root run:


```
exit

umount /mnt/lx/boot/efi

umount /mnt/lx/home

umount /mnt/lx

reboot
```

# Follows

* Install some king of desktop:
   * Wayland + Labwc Windowmanager as desktop : [arch-desktop-labwc.md](arch-desktop-labwc.md)
   * Xorg + Openbox Windowmanager as desktop : [arch-desktop-openbox.md](arch-desktop-openbox.md)
   * Wayland + Omarchi ShellDesktop as desktop : [arch-desktop-omarchi.md](arch-desktop-omarchi.md)
* Install Qemu and manage virtuals : [arch-emulation.md](arch-emulation.md)
* Install IDE and development base environtment : [arch-devel.md](arch-devel.md)

# LICENSE

CC-BY-SA-NC
