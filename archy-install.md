# cachyos install Guide

**Notes on installing VenenuX Arch Linux on AMD64 UEFI systems**

## Support and Feedback

**Issues**: https://codeberg.org/venenux/archresources/issues/new or also 
https://t.me/opentechnologies or https://t.me/latam_programadores or also 
if you want direct communication join to https://t.me/+W94Jx4A4AzdkMmYx

## Step 1 - Booting Preinstallation medium

1. **Download CachyOS Linux** from downloads page https://cachyos.org/download/
   but **if you already has a running CachyOs then skip and goto Step 02** below.

2. **Then find http downloadas and the archive** named 
   like `cachyos-desktop-linux-YYMMDD.iso` or
   any other file ended with `.iso` suffix.

3. **Use USB or CD/DVD image** medium as USB stick or as CD/DVD rom
   and then **Boot live medium** or into **Arch Linux live medium**

## Step 2 - Preconfiguring installer

4. **Software/hardware Requeriments** the machine must be at least a
   gen 6th procesor and must have at least 16Gb RAM size installed

5. **Running installer**, the boot process will copy all the iso of 
   CachyOS to RAM so that is why yo should have enought RAM (16G at least) 
   and then a welcome window will appears.. dont run installer yet. first setup partuitons:

## Step 3 - Disk partitioning

6. **Partitioning** all the partitioning is defined in config installer!
   
> **Warning**: the installer will erase the disk unfortunatelly!

## Step 4 - Create filesystems and mount target

7. **Format partitions**, run as root user those commands:

```
umount /dev/nvme0n1p*

mkfs.fat -F 32 -S 4096 -n EFI /dev/nvme0n1p1

mkfs.ext4 -b 4096 -L ROOTAR /dev/nvme0n1p2

mkfs.ext4 -b 4096 -L HOMEAR /dev/nvme0n1p4

mkswap -L SWAPAR /dev/nvme0n1p3
```

8. **Run the installer from cli** as root user:

```
rm -f /tmp/cach*install.log

cat > /root/installcfg.json << EOF
{
   "menus": 1,
   "headless_mode": true,
   "device": "/dev/nvme0n1",
   "fs_name": "ext4",
   "partitions": [
      {"name": "/dev/nvme0n1p1", "mountpoint": "/boot/efi", "size": "512M", "fs_name": "vfat", "type": "additional"},
      {"name": "/dev/nvme0n1p2", "mountpoint": "/", "size": "96G", "fs_name": "ext4", "type": "root"},
      {"name": "/dev/nvme0n1p3", "mountpoint": "/home", "size": "96G", "fs_name": "ext4", "type": "additional"}
   ],
   "mount_opts": "defaults,relatime",
   "hostname": "venenux",
   "locale": "en_US",
   "xkbmap": "us",
   "console_keymap": "us",
   "timezone": "America/Panama",
   "user_name": "general",
   "user_pass": "1234",
   "user_shell": "/bin/bash",
   "root_pass": "1234",
   "desktop": "mate",
   "bootloader": "grub",
   "kernel": "linux-cachyos-lts"
}
EOF

cachyos-installer --config /root/installcfg.json
```

## Step 5 - Installing the base system on cachyos

9.   **Setup base system** on the new future system, setup locales, 
   setup clock, setup timezone, configure hostname, run inside chroot:

```
systemctl enable --now sshd

ufw allow ssh

ufw reload 

systemctl restart ufw

pacman -Syu --noconfirm linux-cachyos-lts linux-cachyos-lts-headers \
 linux-firmware mkinitcpio linux-cachyos-lts-r8125 sed \
 wget less man-db iptables gawk perl psmisc arch-install-scripts acpid

sed -i 's|#en_US.UTF-8|en_US.UTF-8|g' /etc/locale.gen
sed -i 's|#es_MX.UTF-8|es_MX.UTF-8|g' /etc/locale.gen
sed -i 's|#es_VE.UTF-8|es_VE.UTF-8|g' /etc/locale.gen
sed -i 's|#es_ES.UTF-8|es_ES.UTF-8|g' /etc/locale.gen
sed -i 's|#ru_RU.UTF-8|ru_RU.UTF-8|g' /etc/locale.gen

locale-gen

ln -sf /usr/share/zoneinfo/America/Caracas /etc/localtime

hwclock --systohc

hostnamectl set-hostname venenux
```

10. **Userspace and privilegie escalation** so add new users 
   and setup privilegies by run inside chroot:

```
pacman -Syu --noconfirm bash xdg-user-dirs

usermod -a -G audio,video,disk,games,users,network,input,optical -s /bin/bash general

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

11. **Networking, coreutils, archivers, editors** to install inside chroot:

```
pacman -Syu --noconfirm --needed dhcpcd networkmanager systemd-resolvconf openssh libfido2

systemctl enable NetworkManager systemd-resolved sshd

timedatectl set-ntp true

pacman -Syu --noconfirm --needed mc nano coreutils elfutils \
 arj binutils bzip2 cpio gzip lhasa lrzip lz4 7zip tar zip \
 xz zstd unzip unrar libunrar atool lzop unace file \
 exfatprogs dosfstools f2fs-tools e2fsprogs ntfs-3g \
 squashfs-tools udftools xfsprogs \
 cdrtools dvd+rw-tools cabextract gawk
```

12. **wordlist and dictionary** support on system

```
pacman -Syu --noconfirm aspell hunspell ispell enchant gspell \
 aspell-en aspell-de aspell-it aspell-es aspell-ru \
 hunspell-en_us hunspell-de hunspell-es_any hunspell-ru \
 hyphen-en hyphen-de hyphen-es mythes-en mythes-de mythes-es
```

## Step 7 - Extents software package : AUR and makepkg

13. **Configure AUR and makepkg.conf** Pacman handles pre-built packages
AUR packages **needs an AUR helper (yay)** and must be build on install!

```
pacman -Syu --noconfirm --needed base-devel git go yay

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

14. **Extend wireless support** bluetooyh support and improve devices:

```
doas -u general yay -Syu --noconfirm --needed dkms ncurses procps-ng \
 wpa_supplicant net-tools netdiscover nmap vulscan rkhunter \
 lshw acpi htop tree socat lsof unhide psmisc usb_modeswitch alsa-utils \
 libgudev udisks2 bluez bluez-utils blueman arandr upower sane

systemctl enable bluetooth
```

15. **Log2ram and cache tmpfs to save life of SSD** also if HDD then will improve 
   disk speed using ram to write into RAM that files and not into disk!

```
doas -u general yay -Syu --noconfirm log2ram 

sed -i 's/^SIZE=.*/SIZE=1024M/' /etc/log2ram.conf

journalctl --vacuum-size=16M

sed -i -E 's/^[# ]*SystemMaxUse=.*/SystemMaxUse=64M/' /etc/systemd/journald.conf

systemctl disable log2ram-daily.timer

systemctl enable log2ram

mkdir -pv /var/cache/pacman/pkg
rm -rf /var/cache/pacman/pkg/*

doas -u general yay -Scc --noconfirm

mount -t tmpfs -o rw,nodev,nosuid,size=4G,noatime tmpfs /var/cache/pacman/pkg

genfstab -P -U -f /var/cache / >> /etc/fstab
```

16. **Improve CPU performance** by scaling frecuency processor but 
    of course will drain more battery, to change a more conservative 
    just check `cpupower frequency-info --governors` and change it:

```
doas -u general yay -Syu --noconfirm cpupower

echo passive > /sys/devices/system/cpu/intel_pstate/status

sed -i s/.*GOVERNOR=.*/GOVERNOR=performance/ /etc/default/cpupower-service.conf

sed -i s/.*PERF_BIAS=.*/PERF_BIAS=4/ /etc/default/cpupower-service.conf

sed -i s/.*EPP=.*/EPP=balance_performance/ /etc/default/cpupower-service.conf

systemctl enable cpupower

systemctl start cpupower

cpupower -c all set -b 4 -e performance -t 1

systemctl stop power-profiles-daemon.service

systemctl mask power-profiles-daemon.service
```

17. **Extend monitor support** to control your monitor:

```
doas -u general yay -Syu brightnessctl ddcci-probe-git ddcutil

doas -u general mkdir -p /home/general/Devel

doas -u general git clone https://codeberg.org/venenux/archpackages /home/general/Devel/archpackages

doas -u general makepkg -i -D /home/general/Devel//archpackages/ddcci-driver-linux-dkms-git

modprobe ddcci_backlight

echo ddcci_backlight > /etc/modules-load.d/ddcibacklight

ddcci_probe.sh

gpasswd -a general i2c

ddcutil detect
```

18. **Enable printing support**: also optionally install hp plugins 
   for firmware updates by using `doas hpsetup -i`

```
pacman -S --noconfirm cups cups-filters cups-pdf system-config-printer

systemctl enable cups.service

pacman -S --noconfirm foomatic-db-gutenprint-ppds \
 foomatic-db-engine foomatic-db-nonfree-ppds foomatic-db-nonfree \
 hplip gutenprint

cups-genppdupdate
```

19. **Use avahi services to auto discover new devices**, you 
   can browse manually by run `avahi-browse --all`:

```
pacman -S --noconfirm avahi nss-mdns

sed -i s/.*disallow-other-stacks.*/disallow-other-stacks=yes/ /etc/avahi/avahi-daemon.conf

systemctl enable avahi-daemon.service

systemctl start avahi-daemon.service
```

20. **[Optional] Improve laptop battery usage with TLP** - 
   only use this if you are on laptop, or will decrease performance..

```
systemctl mask systemd-rfkill.service

systemctl mask systemd-rfkill.socket

pacman -S --noconfirm tlp tlp-rdw tlp-pd

systemctl enable tlp

systemctl enable NetworkManager-dispatcher.service
```

## Step 9 - Finish installation and enable booting

21. **Improve font reading at VT console boot**:

```
pacman -S --noconfirm terminus-font

setfont --double ter-124n

cat > /etc/vconsole.conf << EOF
FONT=ter-124n
FONT_MAP=8859-1
EOF

systemctl restart systemd-vconsole-setup
```

22. **Refine boot initrd and hibernation support** using the first partition 
   only, detect first SWAP partition and then.. all of this is outside 
   of secure boot, so disable it! No encripted fs neither raid setups!

```
pacman -Syu --noconfirm efibootmgr grub os-prober

ROOTID=$(grep -E '/ +|\t/ +' /etc/fstab | sed 's/   */:/g' | cut -d: -f1 | cut -f1 | cut -d' ' -f1 | grep -v "#" | head -n1)

CMDLIN="splash quiet zswap.enabled=0 loglevel=3 nowatchdog efi=runtime vsyscall=emulated iommu=on acpi_enforce_resources=lax iomem=relaxed"

sed -i s/^HOOKS.*/"HOOKS=(base udev systemd keyboard autodetect microcode modconf kms sd-vconsole plymouth block filesystems consolefont)"/ /etc/mkinitcpio.conf

mkinitcpio -P

sed -i s/GRUB_CMDLINE_LINUX_DEFAULT.*/"GRUB_CMDLINE_LINUX_DEFAULT=\"$CMDLIN\""/ /etc/default/grub

sed -i s/GRUB_SAVEDEFAULT.*/"GRUB_SAVEDEFAULT=false"/ /etc/default/grub

sed -i s/GRUB_GFXPAYLOAD_LINUX.*/"GRUB_GFXPAYLOAD_LINUX=keep"/ /etc/default/grub

sed -i s/.*GRUB_DISABLE_LINUX_UUID.*/"GRUB_DISABLE_LINUX_UUID=false"/ /etc/default/grub

sed -i s/.*GRUB_DISABLE_OS_PROBER.*/"GRUB_DISABLE_OS_PROBER=false"/ /etc/default/grub

grub-install --target=x86_64-efi --efi-directory=/boot/efi/ --bootloader-id=ArchLinux --removable

grub-mkconfig -o /boot/grub/grub.cfg

reboot
```

## Step 10 base desktop packages

23.  **install base desktop packages**

```
pacman -Rnsc --noconfirm $(pacman -Qsq thunar)

pacman -Rnsc --noconfirm $(pacman -Qsq xfce)

pacman -Scc --noconfirm

pacman -Syu --noconfirm --needed gtk4 gtk3 qt6 qt5 \
 galculator tint2 arandr upower accountsservice desktop-file-utils \
 gtk-update-icon-cache gtkmm3 gtkmm-4.0 xdg-user-dirs-gtk \
 ttf-dejavu ttf-croscore ttf-ibm-plex noto-fonts noto-fonts-cjk \
 menu-cache gvfs sane simple-scan gvfs-gphoto2 gvfs-mtp \
 gvfs-afc ifuse gvfs-goa gvfs-onedrive gvfs-wsdd gvfs-smb libx11 \
 jgmenu tint2 viewnior python-pyxdg xdg-utils shared-mime-info
```

24.  **install x11 xorg base packages**


```
pacman -Syu --noconfirm --needed linux-firmware-other mesa \
 linux-firmware-intel linux-firmware-radeon vulkan-radeon vulkan-intel \
 radeontop xf86-video-amdgpu xf86-video-ati xf86-input-libinput xf86-video-intel \
 xf86-input-libinput xf86-input-evdev libinput xorg-xinput \
 xdotool xautomation xorg-xkill gdk-pixbuf2 gdk-pixbuf-xlib \
 libxrandr libxinerama libxcursor libxtst libxss mesa-utils \
 xorg-fonts-75dpi xorg-fonts-100dpi xorg-xdpyinfo xorg-xinit \
 lightdm lightdm-gtk-greeter openbox lxappearance lxappearance-obconf \
 dbus pcmanfm sakura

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

systemctl enable --now lightdm.service
```

## Step 11 general user

```
useradd -m -s /bin/bash general

usermod -a -G audio,video,disk,games,input,optical,power,storage general

usermod -a -G adm,log,users,lp,kvm,network general
```

## Step 12 Advanced networking and remote management

```
pacman -Syu --needed nm-connection-editor \
 mobile-broadband-provider-info modemmanager usb_modeswitch ppp wpa_supplicant \
 dhcpcd networkmanager-pptp networkmanager-openconnect network-manager-applet \
 networkmanager-vpnc networkmanager-openvpn bluez iso-codes dkms \
 net-tools nmap vulscan zenmap mtr-gtk gnome-nettool

doas -u general yay -Syu --noconfirm --needed anydesk-bin elfutils lsb-release

systemctl enable --now anydesk.service
```


## Step 13 fonts for extra lang reading

```
doas -u general yay -Syu --noconfirm --needed ttf-dejavu-nerd \
 ttf-cousine-nerd ttf-ubuntu-nerd ttf-ubuntu-mono-nerd ttf-roboto \
 noto-fonts noto-fonts-cjk noto-fonts-emoji noto-fonts-extra

doas -u general yay -Rdd --noconfirm terminus-font

doas -u general yay -Syu --noconfirm terminus-font-td1

doas -u general yay -Syu --noconfirm --needed ttf-bitstream-vera \
 ttf-croscore ttf-dejavu ttf-droid cantarell-fonts ttf-terminus-nerd \
 otf-commit-mono-nerd otf-droid-nerd ttf-monoid-nerd ttf-gentium \
 ttf-gentium-book ttf-dejavu

doas -u general yay -Syu --noconfirm --needed ttf-ancient-fonts \
 ttf-hannom ttf-paratype otf-russkopis ttf-hanazono otf-ipaexfont \
 ttf-baekmuk  noto-fonts-sc noto-fonts-tc 

doas -u general yay -Syu --noconfirm --needed ttf-liberation
```


## Step 14 X11 multimedia packages

```
doas -u general yay -Syu --noconfirm --needed gstreamer ffmpeg \
 gst-plugins-bad gst-plugin-gtk gst-plugin-gtk4 gst-plugin-isobmff \
 gst-plugins-good gst-plugins-ugly gst-plugin-gif gst-plugins-base-libs \
 gst-libav sox alsa-plugins libavtp libsamplerate libcamera-tools \
 pipewire-pulse pavucontrol pipewire-libcamera pipewire-audio pipewire-alsa \
 graphviz mediainfo perl-image-exiftool ciano djvulibre mpv \
 cdrtools dvd+rw-tools libisoburn unionfs-fuse pipewire-v4l2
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

# Follows

* Install some king of desktop:
   * Wayland + Labwc Windowmanager as desktop : [arch-desktop-labwc.md](arch-desktop-labwc.md)
   * Xorg + Openbox Windowmanager as desktop : [arch-desktop-openbox.md](arch-desktop-openbox.md)
   * Wayland + Omarchi ShellDesktop as desktop : [arch-desktop-omarchi.md](arch-desktop-omarchi.md)
* Install Qemu and manage virtuals : [arch-emulation.md](arch-emulation.md)
* Install IDE and development base environtment : [arch-devel.md](arch-devel.md)

# LICENSE

CC-BY-SA-NC
