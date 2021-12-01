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
#### LightDM

`lightdm --show-config`

lightdm : /etc/lightdm/lightdm.conf
```ini
[LightDM]

[Seat:*]
greeter-session=pi-greeter
greeter-hide-users=false
display-setup-script=/usr/share/dispsetup.sh
autologin-user=pi

[XDMCPServer]
[VNCServer]
```

default session : 

~/.dmrc
```ini
[Desktop]
Session=lightdm-xsession
```
/usr/share/xsessions/lightdm-xsession.desktop
```ini
[Desktop Entry]
Version=1.0
Name=Default Xsession
Exec=default
Icon=
Type=Application
```
default session :

https://askubuntu.com/questions/77191/how-can-i-use-lightdm-for-user-defined-sessions

_The Name entry is what lightdm would display for this session. The Exec entry is the important thing, and it should be the name of the program that starts the actual session. When you log in, lightdm calls the /etc/X11/Xsession script, passing it the value of Exec as an argument, and Xsession will, eventually, execute this program (for example, it could be startxfce4 for starting a xfce4 session). If the Exec entry is the special string default, then Xsession will execute the user's ~/.xsession file. (Xsession would also execute ~/.xsession if it's called without arguments.)_

DESKTOP_SESSION=LXDE-pi

startup script : /usr/bin/startlxde-pi

#### Application menu

```/etc/xdg/menus/lxde-pi-applications.menu```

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
#### Raspi Bugs

* Mutter
```
(mutter:2044): Clutter-WARNING **: 07:06:58.281: Bogus presentation time 0 travelled back in time, using current time.

(mutter:2044): Clutter-WARNING **: 07:07:28.733: Can't update stage views actor MetaStage is on because it needs an allocation.

(mutter:2044): Clutter-WARNING **: 07:07:28.734: Can't update stage views actor MetaWindowGroup is on because it needs an allocation.

(mutter:2044): Clutter-WARNING **: 07:07:28.734: Can't update stage views actor MetaWindowActorX11 is on because it needs an allocation.
```
There's screen tearing with recent firmwares.

* Pixel wrap bug fix
```
Jun 24 2021 17:24:58 
Copyright (c) 2012 Broadcom
version 65aff9e0bea5b64c530db52aa4497e809fdf22c8 (clean) (release) (start)
Linux raspberrypi 5.10.44-v8+ #1429 SMP PREEMPT Fri Jun 25 10:03:37 BST 2021 aarch64 GNU/Linux
```



