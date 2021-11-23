#### Links

https://forums.raspberrypi.com/search.php?search_id=newposts \
https://github.com/orgs/raspberrypi/repositories \
https://github.com/orgs/raspberrypi-ui/repositories \
https://github.com/orgs/RPi-Distro/repositories \
https://downloads.raspberrypi.org/raspios_arm64/images/ \
https://wiki.debian.org/RaspberryPi/

#### Startup Sequence
```
/sbin/ini
    
   graphical.target
     lightdm
        Xorg
        lightdm --session-child
            xfce4-session
    
    agetty
    systemd/systemd --user
```
config files : /etc/lightdm/lightdm.conf \
sessions : /usr/share/xsessions

#### Backup SD card
```
dd if=/dev/sdc of=/path/to/my_backup.img bs=4M
```

* Read kernel version : 
    ```
    uname -a
    ```
* Read firmware version : 
    ```
    vcgencmd version
    ```
* Release notes : 

    https://downloads.raspberrypi.org/raspios_armhf/release_notes.txt

#### Configuration

Change hostname, disable xcompmgr...
```
sudo raspi-config
```

#### LXDE configuration

~./config/lxsession \
~./config/openbox

Reload openbox config : 
```
openbox --reconfigure
```
#### Firefox configuration

about:config
```
browser.sessionstore.resume_from_crash false
layers.acceleration.force-enabled true
gpu process
gpu enabled
```
References : 

https://forums.raspberrypi.com/viewtopic.php?t=313246 \
https://forums.raspberrypi.com/viewtopic.php?t=321212 \
https://forum.manjaro.org/t/new-mesa-drivers/39735 \
https://forum.manjaro.org/t/firefox-webrender-pi4-400/63702

#### Bugs

There's screen tearing with recent firmwares.

* Tearing free firmware
```
Jun 24 2021 17:24:58 
Copyright (c) 2012 Broadcom
version 65aff9e0bea5b64c530db52aa4497e809fdf22c8 (clean) (release) (start)
Linux raspberrypi 5.10.44-v8+ #1429 SMP PREEMPT Fri Jun 25 10:03:37 BST 2021 aarch64 GNU/Linux
```

* Revert to working firmware
```
sudo rpi-update 6e61ab523f0a9d2fbb4319f6f6430d4c13203c0e
```