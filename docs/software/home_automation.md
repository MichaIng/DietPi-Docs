---
title: Home Automation Software Options
description: Description of DietPi software options related to home automation
---

# Home Automation

## Overview

- [**Home Assistant - Open-source home automation platform running on Python 3**](#home-assistant)
- [**Domoticz - Multi platform Home Automation System**](#domoticz)
- [**TasmoAdmin - Administrative website for Tasmota devices**](#tasmoadmin)
- [**openHAB - Open Home Automation Bus, an open source home automation platform**](#openhab)
- [**Homebridge - Bringing HomeKit support where there is none**](#homebridge)
- [**Scrypted - High performance video integration and automation platform**](#scrypted)
- [**Zigbee2MQTT - Zigbee to MQTT bridge, get rid of your proprietary Zigbee bridges**](#zigbee2mqtt)

[//]: # (Include software expandable infoblock)
--8<---------- "snippet-includes/DietPi-Software_infoblock.md"

[Return to the **Optimised Software list**](../software.md)

## Home Assistant

Home Assistant is an open-source home automation platform running on Python 3. Track and control all devices at home and automate control. Perfect to run on a Raspberry Pi.

![Home Assistant pictogram](../assets/images/dietpi-software-homeautomation-homeassistant.png){: width="500" height="184" loading="lazy"}

=== "Initial install and access"

    !!! info "Automate install of additional dependencies"
        Some integrations may require additional APT and/or Python dependencies. The latter are usually installed ondemand by the Home Assistant core, when installing or accessing the integration, but APT packages need to be installed manually.  
        This can be automated with two `dietpi.txt` settings: `SOFTWARE_HOMEASSISTANT_APT_DEPS` and `SOFTWARE_HOMEASSISTANT_PIP_DEPS`

    After `dietpi-software` has finished and the service starts the first time, please go through the following steps manually:

    - Run `htop` and wait until the CPU usage of the `homeassistant` processes goes down to nearly zero.
    - Run `systemctl restart home-assistant`
    - Run `htop` and wait until the CPU usage of the `homeassistant` processes goes down to nearly zero.
    - Open the HA web UI (see "Access to the web interface" tab). It will again install some Python modules on first access, which can again take a little while. Always check `htop` if you are unsure, which reveals any currently running Python/pip module install process.

    !!! tip "Optional usage of the Home Assistant Community Store (HACS)"
        The Home Assistant Community Store (HACS) provides further community driven integrations, themes, etc.  
        To activate it, follow this guide: <https://hacs.xyz/docs/use/configuration/basic/#to-set-up-the-hacs-integration>

=== "Access to the web interface"

    The web interface is accessible via port **8123**:

    URL: `http://<your.IP>:8123`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Configuration files"

    The configuration files are stored system-wide within:  
    `/mnt/dietpi_userdata/homeassistant`

    Please see the online documentation: <https://home-assistant.io/docs/>

=== "Customize Python environment"

    Home Assistant is installed within a dedicated Python virtual environment at `/opt/homeassistant/.venv`, managed by [uv](../software/programming.md#uv).  
    This places a standalone Python instance which runs completely independent from any other installed Python instance or modules. If you need to install additional Python modules into this environment, run:

    ```sh
    sudo -u homeassistant uv pip install --directory /opt/homeassistant <module>
    ```

=== "Known additional dependencies for device integration"

    IKEA TRÅDFRI: `apt install autoconf`

=== "View logs"

    To view Home Assistant logs, run the following command from console:

    ```sh
    journalctl -u home-assistant
    ```

=== "Update"

    To quickly update Home Assistant to the current version, run:

    ```sh
    /opt/homeassistant/homeassistant-update.sh
    ```

    Home Assistant updates may drop support for old Python versions. The release notes would inform about this: <https://github.com/home-assistant/core/releases>  
    To update the Python version along with Home Assistant, reinstall it:

    ```sh
    dietpi-software reinstall homeassistant
    ```

***

Official website: <https://www.home-assistant.io/>  
Official documentation: <https://home-assistant.io/docs>  
Source code: <https://github.com/home-assistant/core>  
License: [Apache-2.0](https://github.com/home-assistant/core/blob/dev/LICENSE.md)

## Domoticz

Domoticz is a Home Automation System that lets you monitor and configure various devices like lights, switches, various sensors/meters like for temperature, rain, wind, UV radiation, electric fields, gas, water and much more. Notifications/Alerts can be sent to any mobile device.

![Domoticz web interface screenshot](../assets/images/dietpi-software-homeautomation-domoticz.jpg "Domoticz web interface screen"){: width="600" height="226" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via HTTPS on port **8424**:

    - URL: `https://<your.IP>:8424`
    - Username/Password: Are set at first web interface access

    On first access, Domoticz asks you to create an admin account ("Create your admin account to get started"). There is no default user or password.

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Install directory"

    `/opt/domoticz`

=== "Data directory"

    `/mnt/dietpi_userdata/domoticz`

=== "Service control"

    Use the following commands to control the Domoticz system service:

    ```sh
    systemctl status domoticz
    ```

    ```sh
    systemctl stop domoticz
    ```

    ```sh
    systemctl start domoticz
    ```

    ```sh
    systemctl restart domoticz
    ```

=== "View logs"

    ```sh
    journalctl -u domoticz
    ```

***

Official website: <https://www.domoticz.com/>
Official docs: <https://www.domoticz.com/wiki/Main_Page>
Official forum: <https://www.domoticz.com/forum/>
Source code: <https://github.com/domoticz/domoticz>

## TasmoAdmin

TasmoAdmin is an administrative website for devices flashed with Tasmota to be used for smart home systems.

Also installs:

- Webserver (based on your preference)
- PHP

![TasmoAdmin logo](../assets/images/dietpi-software-homeautomation-tasmoadmin.png){: width="302" height="184" loading="lazy"}

=== "Access to the web interface"

    The web interface of *TasmoAdmin* can be accessed via:

    - `http://<your.IP>/tasmoadmin`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

***

Source code: <https://github.com/reloxx13/TasmoAdmin>  
Credits: Implemented by @svh1985

## openHAB

openHAB (open Home Automation Bus) is an open source home automation platform. The *keywords* are *Bindings*, *Things*, *Channels*, *Items*, *Rules*, *Pages*.

![openHAB web interface screenshot](../assets/images/dietpi-software-homeautomation-openhab.jpg "openHAB web interface screen"){: width="600" height="393" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via port **8444**:

    - URL: `https://<your.IP>:8444`
    - Username/Password: Are set at first web interface login

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Directories"

    - Install directory: `/usr/share/openhab`
    - Site configuration directory: `/etc/openhab`
    - Config file: `/etc/default/openhab`
    - Data directory: `/var/lib/openhab`

    See also [openHAB file locations](https://www.openhab.org/docs/installation/linux.html#file-locations).

=== "View logs"

    ```sh
    journalctl -u openhab
    ```

=== "HTTP access"

    Per default, HTTPS is active and HTTP is inactive (DietPi recommendation).  
    In cases, that HTTP shall be used, it can be activated in the file `/etc/default/openhab` by setting `OPENHAB_HTTP_PORT=` to your desired port.

***

Official website: <https://www.openhab.org/>  
Official docs: <https://www.openhab.org/docs/>  
Official community: <https://community.openhab.org/>

## Homebridge

Homebridge allows you to integrate with smart home devices that do not natively support HomeKit. There are over 2,000 Homebridge plugins supporting thousands of different smart accessories.

![Homebridge logo](../assets/images/dietpi-software-homeautomation-homebridge.svg){: width="300" height="300" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via port **8581**:

    - URL: `http://<your.IP>:8581`
    - Username/Password: Are set at first web interface login

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Directories"

    - Install directory: `/opt/homebridge`
    - Config, Log & Backup folder: `/var/lib/homebridge`

=== "Service control"

    Use the following commands to control the Homebridge system service:

    ```sh
    hb-service status
    ```

    ```sh
    hb-service start
    ```

    ```sh
    hb-service stop
    ```

    ```sh
    hb-service restart
    ```

=== "View logs"

    ```sh
    journalctl -u homebridge
    cat /var/lib/homebridge/homebridge.log
    ```

=== "Update Node.js"

    Use the following command to update the bundled Node.js runtime (do not use `sudo` if running from the Homebridge UI Terminal):

    ```sh
    sudo hb-service update-node 
    ```

***

Official website: <https://homebridge.io/>  
Official docs: <https://github.com/homebridge/homebridge/wiki>  

## Scrypted

Scrypted is a high performance home video integration platform and NVR with smart detections. Using various Plugins, Scrypted can receive streams from a range of cameras and send them to other platforms (HomeKit, Google Home, Alexa, Home Assistant).

![Scrypted logo](../assets/images/dietpi-software-homeautomation-scrypted.png){: width="300" height="300" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via port **10443**:

    - URL: `https://<your.IP>:10443`
    - Username/Password: Are set at first web interface login

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Directories"

    - Install directory: `/opt/scrypted`
    - Data directory: `/mnt/dietpi_userdata/scrypted`
    - Environment file: `/mnt/dietpi_userdata/scrypted/scrypted.env`
    - NVR directory: Set `SCRYPTED_NVR_VOLUME` in the environment file

=== "Update"

    To update Scrypted to the latest version, reinstall it. The data directory will be preserved.

    ```sh
    dietpi-software reinstall scrypted
    ```

***

Official website: <https://www.scrypted.app/>  
Official docs: <https://docs.scrypted.app/>  
Official docs (advanced): <https://github.com/koush/scrypted/wiki>
Source code: <https://github.com/koush/scrypted>

## Zigbee2MQTT

Zigbee2MQTT allows to use Zigbee devices of many vendors without their proprietary bridges and apps. It controls the devices via a Zigbee adapter, the so-called coordinator, and makes them available via MQTT, so that they can be integrated into home automation software like Home Assistant, Domoticz, openHAB, Node-RED or Homebridge. Its own web interface allows to pair, control and manage devices and groups, and shows a map of the Zigbee network.

!!! info "Requirements"
    - A Zigbee adapter: [List of supported adapters](https://www.zigbee2mqtt.io/guide/adapters/)
    - An MQTT broker: When selecting Zigbee2MQTT in the `dietpi-software` menu, [Mosquitto](hardware_projects.md#mosquitto) is offered as local MQTT broker, if it is not installed yet. If Mosquitto is installed, Zigbee2MQTT is configured to use it automatically.

    Check whether your devices are supported: [List of supported devices](https://www.zigbee2mqtt.io/supported-devices/)

!!! warning "32-bit systems"
    Zigbee2MQTT has deprecated support for 32-bit systems. It will end when Node.js v22 reaches its end of life in April 2027. After that, it will likely not be possible to update Zigbee2MQTT on ARMv6 and ARMv7 systems anymore.

![Zigbee2MQTT logo](../assets/images/dietpi-software-homeautomation-zigbee2mqtt.png){: width="150" height="150" loading="lazy"}

=== "First setup"

    After the installation, Zigbee2MQTT serves its onboarding page at port **8092**:

    - URL: `http://<your.IP>:8092`

    Select your Zigbee adapter from the list of detected devices, or enter its path and type manually, review the other settings, and submit them. Zigbee2MQTT then starts, and serves its web interface at the same port. Reload the page after a few seconds to access it.

    If the start fails, e.g. because of a wrong adapter path, the onboarding page is served again a few seconds later, with the previously submitted settings, so that you can correct them. Check the logs to find the reason.

    !!! warning "Complete the onboarding right after the installation"
        The onboarding page has no login, and it shows all settings, including the MQTT password.

    !!! tip "Protect the web interface"
        By default, the web interface has no login either. Set an **Auth token** in the **Frontend** tab of the onboarding page, or later in the settings of the web interface. It then needs to be entered when accessing the web interface.

    DietPi applies the following settings on fresh installs, which can be reviewed and changed on the onboarding page:

    | Setting | Value |
    |---|---|
    | MQTT server | `mqtt://127.0.0.1:1883` |
    | MQTT user and password | If [Mosquitto](hardware_projects.md#mosquitto) is installed, the user `zigbee2mqtt` is added to its password file, with a random password. Else none are set. |
    | Web interface | Enabled at port `8092` |
    | Home Assistant integration | Enabled, if Home Assistant, Domoticz or openHAB is installed, see the **Integrations** tab |
    | Logs | Systemd journal only, no log files |
    | External converters and extensions | Disabled, as JavaScript code uploaded via web interface would be executed |
    | Network key, PAN ID and extended PAN ID | Generated randomly on first start |

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Zigbee adapters"

    Zigbee2MQTT runs as user `zigbee2mqtt`, which is member of the `dialout` group, to access serial devices.

    - **USB adapters** of known vendors are detected automatically, and shown on the onboarding page with their adapter type. The device path `/dev/serial/by-id/...` is recommended over e.g. `/dev/ttyUSB0`, since it does not change when other USB serial devices are attached.
    - **Network adapters**, which are connected via Ethernet or WiFi, are detected via mDNS, if they announce themselves. Otherwise enter their address manually, e.g. `tcp://192.168.1.123:6638`.
    - **Adapters attached via UART**, e.g. to the GPIO header of a Raspberry Pi, require the serial console on that UART to be disabled, which can be done via [`dietpi-config`](../dietpi_tools/system_configuration.md#dietpi-config) > *Advanced Options*. On Raspberry Pi models with onboard Bluetooth, the primary UART is used for Bluetooth by default, which can be disabled there as well.

    More information: <https://www.zigbee2mqtt.io/guide/configuration/adapter-settings.html>

=== "Integrations"

    Zigbee2MQTT publishes device states to the MQTT topics `zigbee2mqtt/<device>`, and receives commands at `zigbee2mqtt/<device>/set`. Connect your home automation software to the same MQTT broker. With [Mosquitto](hardware_projects.md#mosquitto) on the same system, use the server `127.0.0.1`, port `1883`, and the `mosquitto` user with your global software password, or add a dedicated user.

    Home Assistant, Domoticz and openHAB support the Home Assistant MQTT discovery, which lets Zigbee2MQTT devices appear in these automatically. It is enabled on fresh installs, if one of them is installed. Otherwise enable it in the web interface: *Settings* > *Home Assistant integration*.

    - **Home Assistant**: Add the MQTT integration via *Settings* > *Devices & services* > *Add integration* > *MQTT*, and enter the broker address and credentials.
    - **Domoticz**: Add the hardware type *MQTT Auto Discovery Client Gateway with LAN interface* via *Setup* > *Hardware*, and enter the broker address and credentials.
    - **openHAB**: Install the MQTT binding, and add an MQTT broker thing with address and credentials. The Zigbee2MQTT devices then appear in the inbox.
    - **Node-RED**: Use the built-in MQTT nodes, or install the [`node-red-contrib-zigbee2mqtt`](https://flows.nodered.org/node/node-red-contrib-zigbee2mqtt) nodes via palette manager.
    - **Homebridge**: Install the [`homebridge-z2m`](https://z2m.dev/) plugin via plugins tab.

    More information: <https://www.zigbee2mqtt.io/guide/usage/>

=== "Configuration and data"

    All data is stored in `/mnt/dietpi_userdata/zigbee2mqtt`, which is accessible by the service user and root only:

    - `configuration.yaml`: All settings, including friendly names and options of devices and groups, the MQTT password and the Zigbee network key. Most settings can be changed via web interface. Stop the service before editing the file manually, since Zigbee2MQTT overwrites changes otherwise.
    - `database.db`: Paired devices and groups, with what they reported when paired, like model, endpoints and clusters
    - `coordinator_backup.json`: Backup of the Zigbee network, including the network key
    - `state.json`: Last known device states, to restore them on restart

    !!! tip "Keep a backup"
        Without this data, all devices need to be paired again. It is hence recommended to back it up, e.g. via [dietpi-backup](../dietpi_tools/system_maintenance.md#dietpi-backup-backuprestore){:class="nospellcheck"}.

    The application itself is installed to `/opt/zigbee2mqtt`.

=== "Service control"

    Use the following commands to control the Zigbee2MQTT service:

    ```sh
    systemctl status zigbee2mqtt
    ```

    ```sh
    systemctl start zigbee2mqtt
    ```

    ```sh
    systemctl stop zigbee2mqtt
    ```

    ```sh
    systemctl restart zigbee2mqtt
    ```

=== "View logs"

    Logs are written to the systemd journal, and can be viewed with the following command:

    ```sh
    journalctl -u zigbee2mqtt
    ```

    They can be viewed in the web interface as well, via *Logs*.

=== "Update"

    To update Zigbee2MQTT to the latest version, reinstall it. Configuration and data are preserved, and migrated by Zigbee2MQTT if required.

    ```sh
    dietpi-software reinstall zigbee2mqtt
    ```

=== "Migrate a manual installation"

    If you installed Zigbee2MQTT manually, following the [official guide](https://www.zigbee2mqtt.io/guide/installation/01_linux.html), the data can be migrated to our installation:

    - If the default location `/opt/zigbee2mqtt` with the `data` directory inside was used, `dietpi-software install zigbee2mqtt` migrates the data automatically to `/mnt/dietpi_userdata/zigbee2mqtt`. If a configuration exists there already, the old data is preserved at `/mnt/dietpi_userdata/zigbee2mqtt/opt_data_backup` instead.
    - If a different data directory was used, e.g. via `ZIGBEE2MQTT_DATA` environment variable, copy its content before the installation:

        ```sh
        systemctl stop zigbee2mqtt
        mkdir -p /mnt/dietpi_userdata/zigbee2mqtt
        cp -a /path/to/data/. /mnt/dietpi_userdata/zigbee2mqtt
        chown 0:0 /mnt/dietpi_userdata/zigbee2mqtt
        dietpi-software install zigbee2mqtt
        ```

        `cp -a` applies the owner of the old data directory to `/mnt/dietpi_userdata/zigbee2mqtt`. If it is owned by another user, `dietpi-software` would ask how to proceed, or abort in non-interactive mode, hence the `chown`. The installation then applies the `zigbee2mqtt` user as owner to the directory and all its content.

    The whole `/opt/zigbee2mqtt` directory is replaced by our installation, including any other files you might have stored there. Our systemd service replaces a `zigbee2mqtt.service` with the same name.

    Since the configuration exists already, no onboarding is done, and all settings, including MQTT broker and web interface port, are kept.

    - Paths in `configuration.yaml` which point into the old directory, e.g. for log files or certificates, need to be adjusted. Zigbee2MQTT has write access to `/mnt/dietpi_userdata/zigbee2mqtt` only.
    - Zigbee2MQTT does not migrate configuration and database to older versions. If you used the development branch, wait for the next release.
    - Updates via `git pull` or `update.sh` are replaced by `dietpi-software reinstall zigbee2mqtt`.

***

Official website: <https://www.zigbee2mqtt.io/>  
Official docs: <https://www.zigbee2mqtt.io/guide/getting-started/>  
Source code: <https://github.com/Koenkk/zigbee2mqtt>  
License: [GPL-3.0](https://github.com/Koenkk/zigbee2mqtt/blob/master/LICENSE)

[Return to the **Optimised Software list**](../software.md)
