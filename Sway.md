**[ [Home](https://github.com/hotnuma/sysconfig/wiki/Home) | [Raspi](https://github.com/hotnuma/sysconfig/wiki/Raspi) | Sway | [Xubuntu](https://github.com/hotnuma/sysconfig/wiki/Xubuntu) ]**

#### Manjaro

* Install desktop
    
    https://wiki.manjaro.org/index.php/Install_Desktop_Environments

* Autologin
    
    https://forum.manjaro.org/t/raspberry-pi-autologin-in-sway/43039/5  
    https://serverfault.com/questions/840996/
    
    ```
    sudo systemctl edit getty@tty1
    ```

    after line 3 copy/paste, replace ‘user’ with your user name:
    ```
    [Service]
    ExecStart=
    ExecStart=-/usr/bin/agetty --autologin user --noclear %I $TERM
    ```

    add to your ~/.bash_profile
    ```
    if [ -z $DISPLAY ] && [ “$(tty)” = “/dev/tty1” ]; then
    exec sway
    fi
    ```

* Switchings branches
    
    https://wiki.manjaro.org/index.php/Switching_Branches

    ```
    sudo pacman-mirrors -aS testing && sudo pacman -Syyu
    ```
    or 

    ```
    sudo pacman-mirrors --api --set-branch testing
    sudo pacman-mirrors --fasttrack 5 && sudo pacman -Syyu
    ```

* Get current branch
    
    ```
    pacman-mirrors --get-branch 
    ```

#### Sway

https://forum.manjaro.org/t/sway-community-edition-preview/48044

* Minimal setup
    
    https://forum.manjaro.org/t/vanilla-sway-install-login-manager/76476/5  
    https://gitlab.manjaro.org/manjaro-arm/applications/arm-profiles/-/blob/master/editions/sway  
    https://gitlab.manjaro.org/manjaro-arm/applications/arm-profiles/-/tree/master/overlays/sway/etc

* Change keyboard layout in `~/.config/sway/config`
    
    ```
    input * {xkb_layout "fr"}
    ```
