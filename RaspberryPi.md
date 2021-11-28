#### References

https://forums.raspberrypi.com/search.php?search_id=newposts \
https://github.com/orgs/raspberrypi/repositories \
https://github.com/orgs/raspberrypi-ui/repositories \
https://github.com/orgs/RPi-Distro/repositories \
https://downloads.raspberrypi.org/raspios_arm64/images/ \
https://wiki.debian.org/RaspberryPi/

#### System informations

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

#### Startup Sequence
```
/sbin/ini

  graphical.target

  lightdm
    Xorg
    lightdm --session-child 14 17
      lxsession -s LXDE-pi -e LXDE
    
    systemd/systemd --user
```
#### System configuration

lightdm : /etc/lightdm/lightdm.conf \
session : /usr/share/xsessions/lightdm-xsession.desktop \
/etc/xdg \
/etc/xdg/lxsession/LXDE-pi/autostart \
/etc/xdg/lxsession/LXDE-pi/desktop.conf \
~/.config \
~/.config/lxsession/LXDE-pi/autostart \
~/.config/lxsession/LXDE-pi/desktop.conf \
~./config/openbox \
/usr/share/xgreeters \
/etc/X11/Xsession.d

#### Openbox

* switch back to openbox
    ```
    change mutter into openbox
    ~/config/lxsession/LXDE-pi/desktop.conf
    ```
* Reload openbox config : 
    ```
    openbox --reconfigure
    ```
#### Raspi configuration

* Change hostname, disable xcompmgr
```
sudo raspi-config
```
* Revert to specific firmware using git commit hash
```
sudo rpi-update 6e61ab523f0a9d2fbb4319f6f6430d4c13203c0e
```
#### Firefox

about:config
```
browser.sessionstore.resume_from_crash false
layers.acceleration.force-enabled true
layers.gpu-process.enabled true
media.gpu-process-decoder true
```
https://forums.raspberrypi.com/viewtopic.php?t=313246 \
https://forums.raspberrypi.com/viewtopic.php?t=321212


