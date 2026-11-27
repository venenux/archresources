# arch desktop tune Guide

## Getting Started

**Notes on installing VenenuX Arch Linux GTK based Desktop**

## Section 01 desktop base and Openbox

Old school with normal server window decorations, the GTK-NOCSD git repo 
will be setup to remove stupid Gnomepuach decorations and obtain traditional 
desktop windos. The **user general** will be **assumed and must exits**.

### Step 01 base desktop packages

```
pacman -Syu --noconfirm --needed gtk4 gtk3 qt6 qt5 \
 galculator tint2 arandr mesa archlinux-xdg-menu upower \
 gtk-update-icon-cache gtkmm3 gtkmm-4.0 xdg-user-dirs-gtk \
 accountsservice desktop-file-utils polkit-gnome polkit xarchiver \
 ttf-dejavu ttf-croscore ttf-ibm-plex noto-fonts noto-fonts-cjk \
 pcmanfm libfm-extra menu-cache gvfs sane simple-scan gvfs-gphoto2 gvfs-mtp \
 zathura zathura-pdf-poppler zathura-djvu zathura-cb \
 gvfs-afc ifuse gvfs-goa gvfs-onedrive gvfs-wsdd gvfs-smb libx11 \
 jgmenu tint2 viewnior python-pyxdg xdg-utils shared-mime-info
```

### Step 02 base X11 packages

```
pacman -Syu --noconfirm --needed linux-firmware-other \
 linux-firmware-intel linux-firmware-nvidia linux-firmware-radeon \
 radeontop xf86-video-amdgpu xf86-video-ati xf86-input-libinput xf86-video-intel \
 xf86-video-nouveau mesa vulkan-radeon vulkan-intel mesa-utils \
 xf86-input-libinput xf86-input-evdev libinput xorg-xinput \
 xdotool xorg-xkill gdk-pixbuf2 gdk-pixbuf-xlib autorandr \
 libxrandr libxinerama libxcursor libxtst libxss sakura \
 xorg-fonts-75dpi xorg-fonts-100dpi xorg-xdpyinfo xorg-xinit \
 lightdm lightdm-gtk-greeter openbox lxappearance lxappearance-obconf

cat > /etc/X11/Xwrapper.config << EOF
needs_root_rights = yes
EOF

cat > /etc/X11/xorg.conf.d/10-screen.conf << EOF
    Section "Screen"
           Identifier     "Screen"
           DefaultDepth    24
           SubSection      "Display"
                   Depth   24
           EndSubSection
    EndSection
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

systemctl enable lightdm.service

systemctl start lightdm.service
```

### Step 03 general user

```
useradd -m -s /bin/bash general

usermod -a -G audio,video,disk,games,input,optical,power,storage general

usermod -a -G adm,log,users,lp,kvm,network general
```

### Step 04 networking and remote management

```
pacman -Syu --noconfirm --needed nm-connection-editor \
 mobile-broadband-provider-info modemmanager usb_modeswitch ppp wpa_supplicant \
 dhcpcd networkmanager-pptp networkmanager-openconnect network-manager-applet \
 networkmanager-vpnc networkmanager-openvpn bluez iso-codes dkms \
 net-tools nmap vulscan zenmap mtr-gtk gnome-nettool

systemctl enable ModemManager

systemctl start ModemManager

systemctl enable NetworkManager

systemctl start NetworkManager

doas -u general yay -Syu --noconfirm --needed anydesk-bin elfutils lsb-release

systemctl enable anydesk.service

systemctl start anydesk
```

### Step 05 fonts for extra lang reading

```
doas -u general yay -Syu --noconfirm --needed ttf-dejavu-nerd \
 ttf-cousine-nerd ttf-ubuntu-nerd ttf-ubuntu-mono-nerd ttf-roboto \
 noto-fonts noto-fonts-cjk noto-fonts-emoji noto-fonts-extra

pacman -Rdd  terminus-font

doas -u general yay -Syu  terminus-font-td1

doas -u general yay -Syu --noconfirm --needed ttf-bitstream-vera \
 ttf-croscore ttf-dejavu ttf-droid cantarell-fonts ttf-terminus-nerd \
 otf-commit-mono-nerd otf-droid-nerd ttf-monoid-nerd ttf-gentium \
 ttf-gentium-book ttf-dejavu

doas -u general yay -Syu --noconfirm --needed ttf-ancient-fonts \
 ttf-hannom ttf-paratype otf-russkopis ttf-hanazono otf-ipaexfont \
 ttf-baekmuk  noto-fonts-sc noto-fonts-tc 

doas -u general yay -Syu --noconfirm --needed ttf-liberation
```

### Step 06 X11 multimedia packages

```
doas -u general yay -Syu --noconfirm --needed gstreamer ffmpeg \
 gst-plugins-bad gst-plugin-gtk gst-plugin-gtk4 gst-plugin-isobmff \
 gst-plugins-good gst-plugins-ugly gst-plugin-gif gst-plugins-base-libs \
 gst-libav sox alsa-plugins libavtp libsamplerate libcamera-tools \
 pulseaudio pavucontrol pulseaudio-equalizer pulseaudio-bluetooth pulseaudio-alsa \
 graphviz mediainfo perl-image-exiftool ciano djvulibre mpv \
 cdrtools dvd+rw-tools libisoburn unionfs-fuse

sed -i -E 's/;.*exit-idle-time.*/exit-idle-time = -1/' /etc/pulse/daemon.conf 

doas -u general yay -Syu --noconfirm --needed openshot libopenshot-audio
```

### Step 07 Theme and GTK to QT integration

```
doas -u general yay -Syu --noconfirm --needed gtk2-ng-git \
 yad-gtk2 gtkglext gtkmm gtkrc-reload gtkspell

doas -u general yay -Syu --noconfirm --needed gtk-nocsd-git gmrun xinit-xsession

cat > /etc/X11/xinit/xinitrc.d/51-gtk-nocsd.sh << EOF
#!/bin/sh
              export LD_PRELOAD="/usr/lib/libgtk-nocsd.so.0\${LD_PRELOAD:+:\$LD_PRELOAD}"
EOF
chmod 755 /etc/X11/xinit/xinitrc.d/51-gtk-nocsd.sh

doas -u general yay -Syu --noconfirm --needed gnome-themes-extra gnome-themes-extra-gtk2 gtk-engines gtk-nocsd-git qt5gtk2 qt6gtk2

cat > /etc/xdg/openbox/environment << EOF
QT_STYLE_OVERRIDE=gtk2
QT_QPA_PLATFORMTHEME=gtk2
SAL_GTK_USE_PIXMAPPAINT=1
SAL_USE_VCLPLUGIN=gtk
MUFFIN_NO_SHADOWS=1
GTK_OVERLAY_SCROLLING=0
GSK_RENDERER=gl
CLUTTER_BACKEND="x11"
GDK_BACKEND=x11,wayland
QT_QPA_PLATFORM="xcb;wayland"
SDL_VIDEODRIVER="x11,wayland"
GTK_THEME=FlatSurfacesOnTheNight
XDG_SESSION_DESKTOP=Openbox
XDG_CURRENT_DESKTOP="LXDE"
_JAVA_AWT_WM_NONREPARENTING=1
EOF

cat > /etc/xdg/openbox/autostart << EOF
if which tint2 >/dev/null; then
    tint2 &
fi
if which pcmanfm >/dev/null; then
    pcmanfm --desktop --wallpaper-mode=color &
fi
EOF

wget https://github.com/cat-in-136/FlatSurfacesTheme/archive/refs/tags/v0.9.tar.gz -O /root/FlatSurfacesTheme.tar.gz

tar -xzf /root/FlatSurfacesTheme.tar.gz  -C /root/

mv /root/FlatSurfacesTheme-0.9/FlatSurfaces* /usr/share/themes/

git clone https://github.com/yeyushengfan258/win11-icon-theme

cd win11-icon-theme && ./install.sh -d /usr/share/icons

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

pacman -S --needed dconf glib2

doas -u general gsettings set org.mate.interface gtk-theme 'FlatSurfacesOnTheNight'

doas -u general gsettings set org.mate.interface icon-theme 'Win11-dark'

doas -u general gsettings set org.gnome.desktop.interface gtk-theme 'FlatSurfacesOnTheNight'

doas -u general gsettings set org.gnome.desktop.interface icon-theme 'Win11-dark'

doas -u general gsettings set org.gnome.desktop.interface color-scheme 'prefer-dark'

doas -u general dbus-run-session -- dconf write /org/gnome/desktop/interface/gtk-theme "'FlatSurfacesOnTheNight'"

doas -u general dbus-run-session -- dconf write /org/gnome/desktop/interface/icon-theme "'Win11-dark'"

doas -u general dbus-run-session -- dconf write /org/gnome/desktop/interface/color-scheme "'prefer-dark'"
```

### Step 08 internet browsing

```
doas -u general yay -Syu --noconfirm --needed brave-bin vivaldi telegram-desktop
```

## Section 02 configure openbox

### Openbox Menu

Using xdg_open as a pipe menu gives you the added benefit of having a menu that automatically updates when you install new applications.

Add the following line below the `<menu id="root-menu">` element in `~/.config/openbox/menu.xml`:

`<menu id="applications" label="Applications" execute="xdg_menu --format openbox3-pipe" />`

A very basic example:

```
<?xml version="1.0" encoding="UTF-8"?>

<openbox_menu xmlns="http://openbox.org/3.4/menu">

<menu id="root-menu" label="Openbox 3">
  <menu id="applications" label="Applications" execute="xdg_menu --format openbox3-pipe" />
  <separator />
  <item label="Log Out">
    <action name="Exit">
      <prompt>yes</prompt>
    </action>
  </item>
</menu>

</openbox_menu>
```

With update-menus
Uncomment openbox in `/etc/update-menus.conf`.
Run update-menus as root.
Add the following line below the `<menu id="root-menu">` element in `~/.config/openbox/menu.xml`:

```
<menu id="applications" label="Applications" execute="cat /var/cache/xdg-menu/openbox/menu.xml"/>
```

## Section 03 extended multimedia gui

### Step 08 extended multimedia base

```
su general

yay -Syu --noconfirm --needed gst-plugin-rsclosedcaption tesseract-data-eng \
 qt5gtk2 qt6gtk2 qt6-base qt6-multimedia-gstreamer qt6-multimedia-ffmpeg \
 gnome-mplayer gnome-disk-utility strawberry hardinfo2 tilix gtkd liblphobos \
 ffmpeg ffmpeg-converter-gtk ciano gscan2pdf mkvextract-gtk mkvtoolnix-gui \
 gtk2-ng-git light-locker-settings fatattr

exit
```

### Step 09 minimal development tools for desktops

```
yay -Syu base-devel code code-marketplace meld
```

## Section 04 Fine tune X11 hardware

##### Optional Fine tune modern Intel XE

```
cat > /etc/X11/xorg.conf.d/20-intel.conf << EOF
      Section "Device"
        Identifier  "Intel Graphics HD-GMA"
        Driver      "intel"
        Option      "DRI" "3"
        Option      "AccelMethod"  "sna"
        Option      "TearFree"        "false"
        Option      "TripleBuffer"    "false"
        Option      "SwapbuffersWait" "false"
        Option      "VSync" "false"
        Option      "RelaxedFencing" "false"
      EndSection
EOF
systemctl restart lightdm
```

##### Optional Fine tune modern AMD ATI cards

> **Warning**: amd graphics may need `radeon.dpm=0 amdgpu.runpm=0 amdgpu.abmlevel=0` in kernel boot options

```
cat > /etc/X11/xorg.conf.d/20-amdgpu.conf << EOF
      Section "Device"
        Identifier  "AMD"
        Driver      "amdgpu"
        Option      "DRI" "2"
        Option      "TearFree"        "false"
        Option      "EnablePageFlip" "off"
      EndSection
EOF

systemctl restart lightdm
```

##### Optional Fine tune Intel olders

```
pacman -S mesa-amber xf86-video-intel

cat > /etc/X11/xorg.conf.d/10-screen.conf << EOF
    Section "Screen"
           Identifier     "Screen"
           DefaultDepth    16
           SubSection      "Display"
                   Depth   16
           EndSubSection
    EndSection
EOF
cat > /etc/X11/xorg.conf.d/20-intel.conf << EOF
      Section "Device"
        Identifier  "Intel Graphics HD-GMA"
        Driver      "intel"
        Option      "DRI" "2"
        Option      "AccelMethod"  "sna"
        Option      "TearFree"        "false"
        Option      "TripleBuffer"    "false"
        Option      "SwapbuffersWait" "false"
        Option      "VSync" "false"
        Option      "RelaxedFencing" "false"
      EndSection
EOF

LIBGL_DRI3_DISABLE=1

systemctl restart lightdm
```

##### Optional Fine tune AMD Radeon olders

> **Warning** you can manually set VRAM with `sysctl -w radeon.gartsize=32` for 32M by example

> **Warning** may need disable PCI gen 2 older machines with  `radeon.pcie_gen2=0` kernel parameter at boot time

```
pacman -S mesa-amber xf86-video-ati

cat > /etc/X11/xorg.conf.d/20-radeon.conf << EOF
      Section "Device"
        Identifier  "Radeon Class"
        Driver      "radeon"
        Option      "DRI" "2"
        Option      "AccelMethod"  "exa"
        Option      "TearFree"        "false"
        Option      "RelaxedFencing" "false"
        Option      "ColorTiling"    "off"
        Option      "ColorTiling2D"  "off"
        Option      "EXAVSync" "no"
      EndSection
EOF

systemctl restart lightdm
```

#### Fine tune need for modern Nvidia cards

TODO

```
TODO
```


