---
title: Hardware Projects Software Options
description: Description of DietPi software options related to hardware
---

# Hardware Projects

## Overview

- [**PiJuice - PiSupply UPS/battery power system**](#pijuice)
- [**RPi.GPIO - GPIO Interface library for RPi (python)**](#rpigpio)
- [**WiringPi - GPIO Interface library**](#wiringpi)
- [**WebIOPi - Web interface to control RPi GPIO**](#webiopi)
- [**Node-RED - Visual tool for wiring together hardware devices, APIs and online services**](#node-red)
- [**Mosquitto - Message broker that implements MQTT protocol**](#mosquitto)
- [**Blynk Server - Blynk server with web and MQTT interface for controlling IoT devices, written in Java**](#blynk-server)
- [**Audiophonics PI-SPC - Power control module for Raspberry Pi, allowing physical button power on/off**](#audiophonics-pi-spc)
- [**Grafana - The open platform for beautiful analytics and monitoring**](#grafana)

[//]: # (Include software expandable infoblock)
--8<---------- "snippet-includes/DietPi-Software_infoblock.md"

[Return to the **Optimised Software list**](../software.md)

## PiJuice

PiJuice is an all in one, battery based power supply HAT for the RPi, featuring UPS capabilities and battery run time.

![PiJuice logo](../assets/images/dietpi-software-hardwareprojects-pijuice.jpg){: width="400" height="300" loading="lazy"}

=== "Basic information"

    Our default installation does not include the desktop application. If required, please install a desktop first, then execute the following command to install the GUI afterwards:

    ```sh
    apt install pijuice-gui
    ```

    The PiJuice program can then be launched (LXDE) from LXDE start \> Preferences

    - SW1 = Power on unit
    - SW2 = Power off unit (runs a sample script which can be modified `/var/lib/dietpi/dietpi-software/installed/pijuice/pijuice_func1.sh`)
    - Additional configuration can be made via editing the following file (Full list of available config options):

        ```sh
        nano /var/lib/pijuice/pijuice_config.JSON
        ```

    Restart the service to apply any changes:

    ```sh
    systemctl restart pijuice
    ```

=== "Update firmware"

    At the time of writing, this will update firmware on the device to `V1.1_2018_01_15`, however, please replace the firmware link with the latest version:

    ```sh
    wget https://github.com/PiSupply/PiJuice/raw/master/Firmware/PiJuice-V1.1_2018_01_15.elf.binary -O package.binary
    chmod +x package.binary
    pijuiceboot 14 package.binary
    ```

## RPi.GPIO

The standard, well known GPIO interface library for the RPi (Python). Bring out the engineer in you!

![Raspberry Pi GPIO pictogram](../assets/images/dietpi-software-hardwareprojects-gpio.png){: width="250" height="186" loading="lazy"}

***

Website: <https://pypi.org/project/RPi.GPIO/>

## WiringPi

Alternative GPIO interface library based on C. Bring out the engineer in you!

![Raspberry Pi GPIO pictogram](../assets/images/dietpi-software-hardwareprojects-wiringpi.png){: width="250" height="186" loading="lazy"}

=== "View installed examples/documentation"

    ```sh
    cd /root/wiringPi*
    ls -l
    ```

=== "Test/view GPIO"

    ```sh
    gpio -v
    gpio readall
    ```

***

Website: <http://wiringpi.com>

## WebIOPi

WebIOPi allows you to control your Raspberry Pi's GPIO hardware using a web interface.

![Raspberry Pi GPIO scheme](../assets/images/dietpi-software-hardwareprojects-webiopi.png){: width="200" height="212" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via port **8002**:

    - URL = `http://<your.IP>:8002`
    - Username = `webiopi`
    - Password = `raspberry`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Change the login password"

    - Run `webiopi-passwd`
    - Enter the username `webiopi`
    - Enter your new password twice

    You must also restart the `webiopi` service for your new password to take effect:

    ```sh
    systemctl restart webiopi
    ```

=== "Access WebIOPi over the Internet"

    To be able to access your WebIOPi interface over the Internet, you may install [Remote.it (Weaved)](remote_desktop.md#remoteit).

***

Website: <https://webiopi.trouch.com>

## Node-RED

Node-RED is a visual tool for wiring together hardware devices, APIs and online services in new and interesting ways. Node-RED uses a standalone web server that can be accessed remotely.

![Node-RED web interface screenshot](../assets/images/dietpi-software-hardwareprojects-nodered.png "Node-RED web interface screen"){: width="400" height="286" loading="lazy"}

=== "Access to the programming IDE"

    The web interface is accessible via port **1880**:

    - URL = `https://<your.IP>:1880`
    - Username = `admin`
    - Password = `<your global software password>`

    Node-RED uses a self-signed certificate, hence your browser shows a warning on first access, which you need to accept. See the **HTTPS** tab for details.

    !!! info "Instances installed before DietPi v10.10"
        HTTPS and the password protection are set up on fresh installs since DietPi v10.10. Instances installed before are accessed via `http://<your.IP>:1880`. For those without password protection, the DietPi update offers to set it up with the same credentials.

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Change the password"

    The password is stored as hash in `/mnt/dietpi_userdata/node-red/settings.js`, in the `adminAuth` block at the top of the file. Changing the global software password does not change it. To set a new password:

    1. Generate a hash of the new password. The command asks for the password:

        ```sh
        node-red-admin hash-pw
        ```

    2. Replace the value of `password` in the `adminAuth` block with the shown hash, e.g. via:

        ```sh
        nano /mnt/dietpi_userdata/node-red/settings.js
        ```

    3. Restart Node-RED:

        ```sh
        systemctl restart node-red
        ```

    The `adminAuth` block also allows to add further users, e.g. with read-only permissions: <https://nodered.org/docs/user-guide/runtime/securing-node-red#editor--admin-api-security>

=== "HTTPS"

    On fresh installs, HTTPS is enabled with a self-signed certificate on port 1880. Plain HTTP is not served then, which applies to the programming IDE, dashboards and HTTP In endpoints alike.

    - **Use a trusted certificate:** Replace `cert.pem` and `privkey.pem` in `/mnt/dietpi_userdata/node-red` and restart Node-RED. The files must be readable by the `nodered` user.
    - **Switch back to plain HTTP:** Remove the `https` block at the top of `/mnt/dietpi_userdata/node-red/settings.js` and restart Node-RED. This is e.g. needed if devices call HTTP In endpoints and do not support HTTPS with a self-signed certificate, or when Node-RED is accessed via a reverse proxy.

    ```sh
    systemctl restart node-red
    ```

=== "Command line"

    The `node-red-admin` command allows to manage Node-RED from the console, e.g. to install nodes. It is set up to run as the `nodered` user, and to trust the self-signed certificate. Since the admin API is password protected, log in first, with the same credentials as for the programming IDE:

    ```sh
    node-red-admin login
    ```

    Then e.g. list the installed nodes:

    ```sh
    node-red-admin list
    ```

=== "Access to the dashboard"

    To install the Node-RED dashboard, a user interface for your flows, use "Manage palette" in the menu of the programming IDE, and install the `@flowfuse/node-red-dashboard` node. Alternatively, run the following commands from console:

    ```sh
    node-red-admin login
    node-red-admin install @flowfuse/node-red-dashboard
    ```

    Once you deployed a flow with dashboard nodes, use the following URL to connect to the dashboard from your browser:  
    `https://<your.IP>:1880/dashboard`

    The dashboard is not covered by the password protection of the programming IDE. See the Node-RED documentation on how to protect it: <https://nodered.org/docs/user-guide/runtime/securing-node-red#http-node-security>

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Permissions"

    Node-RED runs as the `nodered` user, which is a member of the `dialout`, `gpio`, `i2c` and `spi` groups, to access serial devices, GPIO pins and I2C/SPI-attached sensors.

    On fresh installs since DietPi v10.10, the `nodered` user is not allowed to run commands via `sudo` anymore, aligned with Node-RED and Raspberry Pi OS. If your flows need to run specific commands as root, allow them via a `/etc/sudoers.d/nodered` file, e.g. to reboot and power off the system:

    ```sh
    echo 'nodered ALL=NOPASSWD: /usr/sbin/reboot, /usr/sbin/poweroff' > /etc/sudoers.d/nodered
    chmod 0440 /etc/sudoers.d/nodered
    ```

    On instances installed before, the `nodered` user may run any command via `sudo`. If you do not need this, remove `/etc/sudoers.d/nodered`.

    Additionally, the systemd service prevents Node-RED from writing to `/usr`, `/boot` and `/etc`, including via `sudo`. This applies to fresh installs and reinstalls since DietPi v10.10. If a flow needs to write there, allow the specific path via:

    ```sh
    systemctl edit node-red
    ```

    ```ini
    [Service]
    ReadWritePaths=/path/to/file
    ```

=== "Data and config directory"

    Node-RED, all configs and data is stored in the following location:  
    `/mnt/dietpi_userdata/node-red`

    - Settings file: `/mnt/dietpi_userdata/node-red/settings.js`
    - HTTPS certificate and key: `/mnt/dietpi_userdata/node-red/cert.pem` and `privkey.pem`

=== "View logs"

    To view Node-RED service logs, run the following command from console:

    ```sh
    journalctl -u node-red
    ```

=== "Update to latest version"

    You can update Node-RED modules via programming IDE. To update the "node-red" core module, run the following command from console:

    ```sh
    systemctl stop node-red
    cd /mnt/dietpi_userdata/node-red
    sudo -u nodered npm i --no-audit node-red@latest
    systemctl start node-red
    ```

    The current Node-RED version can be read in the programming IDE in the *burger menu* at the right upper corner.

    Newer Node-RED versions might require a newer Node.js version. If this is the case, to update Node.js as well, easiest is to reinstall Node-RED. Your additional plugins, data and configs are preserved:

    ```sh
    dietpi-software reinstall nodered
    ```

***

Website: <https://nodered.org>  
Libraries resp. flows: <https://flows.nodered.org>

## Mosquitto

Eclipse Mosquitto™ is an open-source (EPL/EDL-licensed) message broker that implements the MQTT protocol versions 3.1 and 3.1.1.  
MQTT provides a lightweight method of carrying out messaging using a publish/subscribe model. This makes it suitable for IoT (Internet of Things) messaging such as with low power sensors or mobile devices such as phones, embedded computers or microcontrollers like the Arduino.

![Mosquitto logo](../assets/images/dietpi-software-hardwareprojects-mosquitto.png){: width="100" height="76" loading="lazy"}

=== "Client configuration"

    Mosquitto by default listens on network port **1883**. Clients need to authenticate with the following credentials:

    - Username: `mosquitto`
    - Password: `<your global password>` (default: `dietpi`)

    When [Zigbee2MQTT](home_automation.md#zigbee2mqtt) is installed, it is configured to use Mosquitto automatically, with the dedicated user `zigbee2mqtt` and a random password.

=== "Server configuration"

    - Config directory: `/etc/mosquitto`
    - Config file: `/etc/mosquitto/mosquitto.conf`
    - Password file: `/etc/mosquitto/passwd`

    To change the default authentication password for the `mosquitto` user, run the following command:

    ```sh
    mosquitto_passwd /etc/mosquitto/passwd mosquitto
    ```

    To create a new authentication user, run the following command:

    ```sh
    mosquitto_passwd /etc/mosquitto/passwd <new_user_name>
    ```

    !!! note "Password file owner"
        The password file is owned by the `mosquitto` user and group, with mode `0600`, as the broker reads it as this user. When running `mosquitto_passwd` as root, it warns that owner and group are not `root`. These warnings can be ignored. Do not change the owner, else the broker cannot read the file anymore.

    After changes have been done, you need to restart the service:

    ```sh
    systemctl restart mosquitto
    ```

    For further details, see the official documentation, linked below.

=== "View logs"

    To view Mosquitto server logs, run the following command:

    ```sh
    journalctl -u mosquitto
    ```

=== "Update"

    Mosquitto is installed via its official APT repository, hence the following commands can be used to update it to the latest version:

    ```sh
    apt update
    apt install mosquitto
    ```

***

Official website: <https://mosquitto.org/>  
Official documentation: <https://mosquitto.org/documentation/>  
Source code: <https://github.com/eclipse/mosquitto>

## Blynk Server

Platform with iOS and Android apps to control Arduino, ESP8266, Raspberry Pi and similar microcontroller boards over the Internet, written in Java. This is the server component to replace the Blynk Inc. cloud servers.

Also installs:

- Blynk JS library: <https://www.npmjs.com/package/blynk-library>

![Blynk app on a smartphone](../assets/images/dietpi-software-hardwareprojects-blynk.jpg){: width="375" height="400" loading="lazy"}

=== "Web interface"

    The web interface uses port **9443**:

    - URL: `https://<your.IP>:9443/admin` (You may ignore the browser warning, as a self-signed certificate is used by default.)
    - Email address: `admin@blynk.cc`
    - Password: `<your global password>` (default: `dietpi`)

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Setup details"

    DietPi installs Blynk (including user data and config file) to the following location:

    ```
    /mnt/dietpi_userdata/blynk
    ```

    Logs can be viewed via:

    ```sh
    journalctl -u blynkserver
    ```

    and more detailed log files in:

    ```
    /var/log/blynk
    ```

    We created a systemd service for Blynk, automatically started by DietPi at boot:

    ```sh
    systemctl status blynkserver
    ```

    DietPi will also install the ***Blynk JS library***, along with this installation. Please skip this section when you reach the Blynk user guide.

=== "Configuration"

    !!! warning "Config file changes via web UI do not have any effect."

    To change settings you need to edit

    ```
    /mnt/dietpi_userdata/blynk/server.properties
    ```

    and restart the Blynk server:

    ```sh
    systemctl restart blynkserver
    ```

=== "Getting started with Blynk app"

    !!! warning "The new "Blynk IoT" app does not support a self-hosted Blynk server!"

        The "legacy" Blynk app will prompt hints about the new "Blynk IoT" app at several places. You need to ignore these since the new app does not support self-hosted Blynk severs, but only the Blynk Inc. cloud.

    1. Download the Blynk app for Android: <https://play.google.com/store/apps/details?id=cc.blynk>
    2. To log into your own server, press `Log In`, then the three dots at the bottom and switch the slider to `CUSTOM`.
    3. There you can enter your own Blynk server's IP/domain and use the above login credentials.
    4. Create a new project by following this guide: <https://docs.blynk.io/en/getting-started/what-do-i-need-to-blynk>
    5. The authentication token for the new project can be obtained from the app and as well from the web interface at `Users` > `admin@blynk.cc` within the `Profile DashBoards` section. Use it to connect with your Blynk library Node scripts.

=== "Run test script"

    Once you created a project in the iOS/Android app, you may test the connection via `/mnt/dietpi_userdata/blynk/client-tcp-local.js`. You need to edit the file and replace `YOUR_AUTH_TOKEN` with the authentication token of your project. Then run it:

    ```sh
    /mnt/dietpi_userdata/blynk/client-tcp-local.js
    ```

    Within the script you can also define event listeners and handlers. By default the value of the virtual pin `V1` is printed to console when it changes, and the value of the virtual pin `V9` is set to system time seconds whenever the pin is read. For a more interactive test you could hence add the following widgets to your project via app:

    1. Add a `Button` and change its `OUTPUT` pin to `Virtual` > `V1`. Go back and hit the play button. Whenever you push the button in the app, the test script console should print the value changes as defined.
    2. Hit the stop button. Add a `Value Display`, change its `INPUT` pin to `Virtual` > `V9` and the `READING RATE` to `1 sec`. Go back and hit the start button. While the test script is running, the display widget will not show the server's system time seconds, updated every 1-2 seconds.

    Hit ++ctrl+c++ to exit the test script.

=== "Update"

    Update Blynk with:

    ```sh
    dietpi-software reinstall blynkserver
    ```

***

Official website: <https://blynk.io/>  
Official documentation: <https://docs.blynk.io/>  
Source code: <https://github.com/Peterkn2001/blynk-server>  
License: [GPLv3](https://github.com/Peterkn2001/blynk-server/blob/master/license.txt)

Blynk Android app: <https://play.google.com/store/apps/details?id=cc.blynk>

Blynk JS library `npm` page: <https://www.npmjs.com/package/blynk-library>  
Blynk JS library source code: <https://github.com/vshymanskyy/blynk-library-js>  
Blynk JS library license: [MIT](https://github.com/vshymanskyy/blynk-library-js/blob/master/LICENSE)

## Audiophonics PI-SPC

Power control module for Raspberry Pi which allows you to physically power on/off the system, without the need to run `poweroff`.
See <https://www.audiophonics.fr/en/raspberry-pi-and-other-sbc-accessories/audiophonics-pi-spc-v2-power-management-module-for-raspberry-pi-p-10912.html> for further details.

![Audiophonics PCB photo](../assets/images/dietpi-software-hardwareprojects-audiophonis-pcb.jpg){: width="400" height="400" loading="lazy"}

???+ notes "Ensure correct GPIO pins!"

    Please ensure the correct GPIO pins are used, when connecting Pi-SPC to RPi (see image below).

    ![Raspberry Pi GPIO scheme](../assets/images/dietpi-software-hardwareprojects-audiophonics-gpionumbers.png "Raspberry Pi GPIO scheme"){: width="400" height="119" loading="lazy"}

To power off the system begin the shutdown process: Hold the power button for < 0.5 seconds. If you don't have a button, you can also close the pins `BP PIN C` and `BP PIN NO`, with your favorite electrically conductive metal (e.g.: tweezers).  
Remark: Avoid holding the power button for longer than 2 seconds, as this will hard power off the system (same effect as pulling the power cord). Doing so will create file-system corruptions, during shutdown IO operations.

## Grafana

The open platform for beautiful analytics and monitoring.

This installation and documentation was possible, thanks to [@marcobrianza](https://github.com/MichaIng/DietPi/issues/1784#issuecomment-390778313).  
Remark: Grafana binaries are specific to the CPU architecture, therefore, swapping SD cards between RPi 1 <> 2+, is not recommended.

![Grafana web interface screenshot](../assets/images/dietpi-software-hardwareprojects-grafana.png "Grafana web interface screen"){: width="400" height="197" loading="lazy"}

=== "Prerequisites"

    A database server is required for Grafana. As Grafana offers many options (InfluxDB/MySQL), we have not automatically installed either as manual configuration may be preferred.  
    However, we highly recommend installing [InfluxDB](databases.md#influxdb).

    You can do this using the install steps provided by **DietPi-Software** tool or running the next command line in the terminal:

    ```sh  
    dietpi-software install influxdb
    ```

    After the InfluxDB is installed, please follow the database creation guide [here](databases.md#influxdb).

=== "Access to the web interface"

    The web interface is accessible via port **3001**:

    - URL: `http://<your.IP>:3001`
    - Username: `admin`
    - Password: `<your global password>` (default: `dietpi`)

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Usage information"

    If you have created a database as per the InfluxDB online documentation, please follow these instructions:

    - From the Home Dashboard click `Add data source`, then enter the following information:
        - Type = `InfluxDB`
        - URL = `http://localhost:8086`
        - Database = `mydb`
        - Username = `test_user`
        - Password = `test_password01`
        - Leave the remaining items with the default values.
    - Click `Save & Test`
    - From the Home Dashboard
        - click `New dashboard`
        - click `Graph`
        - click on the example graph
        - Press ++e++ to edit the Data Source and the custom query

=== "Installation information"

    The data location for Grafana is stored resp. linked with symbolic links to the DietPi userdata directory: `/mnt/dietpi_userdata/grafana`

[Return to the **Optimised Software list**](../software.md)
