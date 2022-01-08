**[ [Home](https://github.com/hotnuma/sysconfig/wiki/Home) | Manjaro | [Raspi](https://github.com/hotnuma/sysconfig/wiki/Raspi) | [Xubuntu](https://github.com/hotnuma/sysconfig/wiki/Xubuntu) ]**

#### Manjaro

* Install desktop
    
    https://wiki.manjaro.org/index.php/Install_Desktop_Environments

* Autologin
    
    https://forum.manjaro.org/t/raspberry-pi-autologin-in-sway/43039/5  
    https://serverfault.com/questions/840996/
    
    ```
    sudo systemctl edit getty@tty1
    ```

    After line 3 copy/paste, replace ‘user’ with your user name :
    ```
    [Service]
    ExecStart=
    ExecStart=-/usr/bin/agetty --autologin user --noclear %I $TERM
    ```

    Add to your ~/.bash_profile
    ```
    if [ -z $DISPLAY ] && [ “$(tty)” = “/dev/tty1” ]; then
        exec sway
    fi
    ```

#### Packages

* Switchings branches
    
    https://wiki.manjaro.org/index.php/Switching_Branches
    
    Testing
    ```
    sudo pacman-mirrors -aS testing && sudo pacman -Syyu
    ```
    
    Unstable
    ```
    sudo pacman-mirrors -aS unstable && sudo pacman -Syyu
    ```
    
* Get current branch
    
    ```
    pacman-mirrors --get-branch 
    ```

* Install without confirmation
    
    https://unix.stackexchange.com/questions/52277/
    
    ```
    pacman --noconfirm -S package-name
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
