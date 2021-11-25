Random temporary notes awaiting for clean-up.

#### Bugs

There's screen tearing with recent firmwares.

* Tearing free firmware
```
Jun 24 2021 17:24:58 
Copyright (c) 2012 Broadcom
version 65aff9e0bea5b64c530db52aa4497e809fdf22c8 (clean) (release) (start)
Linux raspberrypi 5.10.44-v8+ #1429 SMP PREEMPT Fri Jun 25 10:03:37 BST 2021 aarch64 GNU/Linux

#### Links 

https://forums.raspberrypi.com/viewtopic.php?t=313246 \
https://forums.raspberrypi.com/viewtopic.php?t=321212 \
https://forum.manjaro.org/t/new-mesa-drivers/39735 \
https://forum.manjaro.org/t/firefox-webrender-pi4-400/63702

#### Backup SD card
```
dd if=/dev/sdc of=/path/to/my_backup.img bs=4M
```

[freedesktop](https://specifications.freedesktop.org/)

[XDG_CONFIG_DIRS](https://askubuntu.com/questions/1179729/where-is-xdg-config-dirs-set)

#### Themes

* CSS pre-processor

    sassc

theme based on Adwaita
[Theme Adwaita based](https://askubuntu.com/questions/1170151/help-creating-a-new-theme-based-on-adwaita)

Gtk-Theming-Guide
[Theme Guide](https://github.com/surajmandalcell/Gtk-Theming-Guide/blob/master/creating_gtk_themes.md)

#### Xorg

[X11 - Xorg set the screen background or wallpaper](https://revadig.blogspot.com/2017/09/x11-xorg-set-screen-background-or.html)

[Set wallpaper without a program? / Newbie Corner / Arch Linux Forums](https://bbs.archlinux.org/viewtopic.php?id=119049)

[set wallpaper on X11 | documentacoes.wordpess.com](https://documentacoes.wordpress.com/2015/06/05/set-wallpaper-on-x11/)

[How to uninstall or remove at-spi2-core software package from Ubuntu 17.04 (Zesty Zapus)](https://www.thelinuxfaq.com/ubuntu/ubuntu-17-04-zesty-/at-spi2-core?type=uninstall)

[Comment désactiver at-spi2 (a11y) proprement ? (Contourné) / Autres logiciels et problèmes généraux / Forum Ubuntu-fr.org](https://forum.ubuntu-fr.org/viewtopic.php?id=2004988)

[Can I turn off the auto-hiding of scrollbars ? / Desktop / Xfce Forums](https://forum.xfce.org/viewtopic.php?id=9540)

[How do I disable overlay scrollbars? - Ask Ubuntu](https://askubuntu.com/questions/34214/how-do-i-disable-overlay-scrollbars)

#### Install

* Ubuntu install codecs and fonts

    sudo apt install ubuntu-restricted-extras

* Install NVidia Drivers

    https://phoenixnap.com/kb/install-nvidia-drivers-ubuntu

    apt search nvidia-driver

    or

    ubuntu-drivers devices

    sudo apt install nvidia-driver-470

* Ubuntu Firefox ESR

    sudo add-apt-repository ppa:mozillateam/ppa
    sudo apt update
    sudo apt install firefox-esr

[XBindKeys](https://www.nongnu.org/xbindkeys/xbindkeys.fr.html)