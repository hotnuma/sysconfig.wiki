#### Links

https://forums.raspberrypi.com/search.php?search_id=newposts \
https://github.com/orgs/raspberrypi/repositories \
https://github.com/orgs/raspberrypi-ui/repositories \
https://github.com/orgs/RPi-Distro/repositories \
https://downloads.raspberrypi.org/raspios_arm64/images/ \
https://wiki.debian.org/RaspberryPi/

* Read kernel version : 
    ```
    uname -a
    ```
* Read firmware version : 
    ```
    sudo /opt/vc/bin/vcgencmd version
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

