**[ [Home](https://github.com/hotnuma/sysconfig/wiki/Home) | [Manjaro](https://github.com/hotnuma/sysconfig/wiki/Manjaro) | [Raspi](https://github.com/hotnuma/sysconfig/wiki/Raspi) | Xubuntu ]**

#### Startup Sequence

* Xubuntu / Xorg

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
#### Install

* Ubuntu install codecs and fonts

    ```
    sudo apt install ubuntu-restricted-extras
    ```

* Install NVidia Drivers

    https://phoenixnap.com/kb/install-nvidia-drivers-ubuntu

    ```
    apt search nvidia-driver
    ```

    or

    ```
    ubuntu-drivers devices
    ```

    ```
    sudo apt install nvidia-driver-470
    ```

* Ubuntu Firefox ESR

    ```
    sudo add-apt-repository ppa:mozillateam/ppa
    sudo apt update
    sudo apt install firefox-esr
    ```

* xfce4-session settings

    /etc/xdg/xfce4/xfconf/xfce-perchannel-xml/xfce4-session.xml

    ```xml
    <property name="Count" type="int" value="5"/>
    <property name="Client0_Command" type="array">
    <value type="string" value="xfwm4"/>
    </property>
    <property name="Client0_Priority" type="int" value="15"/>
    <property name="Client0_PerScreen" type="bool" value="false"/>
    <property name="Client1_Command" type="array">
    <value type="string" value="xfsettingsd"/>
    </property>
    <property name="Client1_Priority" type="int" value="20"/>
    <property name="Client1_PerScreen" type="bool" value="false"/>
    <property name="Client2_Command" type="array">
    <value type="string" value="xfce4-panel"/>
    </property>
    <property name="Client2_Priority" type="int" value="25"/>
    <property name="Client2_PerScreen" type="bool" value="false"/>
    <property name="Client3_Command" type="array">
    <value type="string" value="Thunar"/>
    <value type="string" value="--daemon"/>
    </property>
    <property name="Client3_Priority" type="int" value="30"/>
    <property name="Client3_PerScreen" type="bool" value="false"/>
    <property name="Client4_Command" type="array">
    <value type="string" value="xfdesktop"/>
    </property>
    <property name="Client4_Priority" type="int" value="35"/>
    <property name="Client4_PerScreen" type="bool" value="false"/>
    ```
