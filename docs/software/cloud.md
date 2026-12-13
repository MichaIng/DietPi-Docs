---
title: Cloud and Backup Systems Software Options
description: Description of DietPi software options related to cloud and backup systems
---

# Cloud & Backup systems

## Overview

<!-- markdownlint-disable-next-line MD051 -->
- [**ownCloud Infinite Scale - File sync & share platform (Go)**](#owncloud)
- [**Nextcloud - Self-hosted productivity platform**](#nextcloud)
- [**Nextcloud Talk - Video calls via Nextcloud, including TURN server**](#nextcloud-talk)
- [**UrBackup Server - Full backups for systems on your network**](#urbackup)
- [**Gogs - GitHub style server, with web interface**](#gogs)
- [**Gitea - GitHub style server, with web interface**](#gitea)
- [**Forgejo - GitHub style server, with web interface**](#forgejo)
- [**Syncthing - Backup and sync server with web interface**](#syncthing)
- [**MinIO - S3 compatible distributed object server**](#minio)
- [**vaultwarden - Unofficial Bitwarden password manager server written in Rust**](#vaultwarden)
- [**FuguHub - Your Own Personal Cloud Server**](#fuguhub)
- [**File Browser - Light web based file manager with sharing features**](#file-browser)
- [**NextExplorer - Modern, self-hosted web file explorer with sharing, previews and access rules**](#nextexplorer)
- [**HomeBox - Self-hosted home inventory and organisation system**](#homebox)
- [**Yuvomi - Self-hosted family planner with calendar, tasks, meals, shopping and budget**](#yuvomi)
- [**Rclone - Utility to sync your files to cloud storages**](#rclone)
- [**Restic - Fast, efficient and secure command-line backup program**](#restic)
- [**Immich - Self-hosted photo and video management solution**](#immich)
- [**Immich Machine Learning - Machine learning server for Immich facial recognition and smart search**](#immich-machine-learning)
- [**Paperless-ngx - Document management system with OCR and full-text search**](#paperless-ngx)

[//]: # (Include software expandable infoblock)
--8<---------- "snippet-includes/DietPi-Software_infoblock.md"

[Return to the **Optimised Software list**](../software.md)

## ownCloud Infinite Scale {: #owncloud }

ownCloud Infinite Scale (oCIS) is the new file sync & share platform that will be the foundation of your data management platform.

![ownCloud Infinite Scale web interface screenshot](../assets/images/ocis.webp "ownCloud web Infinite Scale interface screen"){: width="1920" height="1080" loading="lazy"}

=== "Access to the web interface"

    ownCloud is accessible via HTTPS on TCP ports **9200**:

    - URL: `https://<your.IP>:9200`
    - Username: `admin`
    - Password: `<your global password>` (default: `dietpi`)

    !!! attention "Initial access possible only via HTTPS and LAN IP address!"
        oCIS has a strict security concept, allows access via HTTPS only (using a self-signed default certificate initially), and only with a single hostname or IP. It is initially configured to permit access with the local IP of the system only, i.e. the one you can print with `G_GET_NET ip` on DietPi.

        If access with a different IP or hostname is needed, change `OCIS_URL` in `/mnt/dietpi_userdata/ocis/ocis.env`, and restart the service.

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Configuration"

    oCIS has two config files:

    1. The environment file `/mnt/dietpi_userdata/ocis/ocis.env` needs to be edited manually as needed, and requires a service restart to become effective. More variables can be found in the [official documentation](https://doc.owncloud.com/ocis/latest/deployment/general/general-info.html#default-paths).
    2. Other settings are stored in `/mnt/dietpi_userdata/ocis/ocis.yaml`, which however can be usually done via web interface. oCIS internally starts features as so called "services", which can be configured with individual config files as well. See the [official docs](https://doc.owncloud.com/ocis/latest/deployment/general/general-info.html#configuration-rules) for further details.

=== "Directories"

    - Install directory: `/opt/ocis`
    - Config and data directory: `/mnt/dietpi_userdata/ocis`

=== "Service control"

    Since ownCloud Infinite Scale runs as systemd service, it can be controlled with the following commands:

    ```sh
    systemctl status ocis
    ```

    ```sh
    systemctl stop ocis
    ```

    ```sh
    systemctl start ocis
    ```

    ```sh
    systemctl restart ocis
    ```

=== "View logs"

    ```sh
    journalctl -u ocis
    ```

=== "Update"

    Update ownCloud Infinite Scale with a reinstall, which preserves existing data and configs:

    ```sh
    dietpi-software reinstall ocis
    ```

    Manual migration steps might be needed between major version upgrades. See the related official migration docs before upgrading: <https://doc.owncloud.com/ocis/latest/migration/upgrading-ocis.html#introduction>

***

Official website: <https://owncloud.com/infinite-scale/>  
Official documentation: <https://doc.owncloud.com/ocis/latest/>  
Official forum: <https://central.owncloud.org/>  
Source code: <https://github.com/owncloud/ocis>  
License: [Apache 2.0](https://github.com/owncloud/ocis/blob/master/LICENSE)

## Nextcloud

Nextcloud gives you access to all your files wherever you are. Store your documents, calendar, contacts and photos on a server at home, at one of our providers or in a data center you trust.

![Nextcloud web interface screenshot](../assets/images/dietpi-software-cloud-nextcloud.jpg "Nextcloud web interface screen"){: width="2048" height="1280" loading="lazy"}

=== "Access to the web interface"

    Nextcloud is accessible via regular HTTP/HTTPS ports **80**/**443** below the `/nextcloud` path:

    - URL: `http://<your.IP>/nextcloud`
    - Username: `admin` (or the one you set in `dietpi.txt`)
    - Password: `<your global password>` (default: `dietpi`)

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Configuration"

    You can configure Nextcloud via CLI from command line. To simplify this, DietPi has added a shortcut to the otherwise necessary `sudo -u www-data php /var/www/nextcloud/occ`.  
    Simply run `ncc` from your console:

    ```sh
    ncc list
    ```

    More details about available commands can be found in the [Nextcloud admin manual](https://docs.nextcloud.com/server/latest/admin_manual/occ_command.html).

=== "Brute-force protection"

    Nextcloud offers built-in brute-force protection, which will delay your login rate in case of several failed login attempts.

    See also:

    - <https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/bruteforce_configuration.html>

    This protection can be extended with Fail2Ban (see following tab).

=== "Fail2Ban integration"

    Using Fail2Ban your can block users after failed login attempts, which can further harden the brute-force protection of your Nextcloud instance.  
    To achieve this hardening, execute the following steps:

    1. If not done yet, install Fail2Ban:

        ```sh
        dietpi-software install fail2ban
        ```

    1. Set options in the ***Nextcloud configuration file***, typically `/var/www/nextcloud/config/config.php`:

        - Assure that all domains and IPs you use to access your Nextcloud instance were added to the `'trusted_domains'` entry.

            ```ini
            'trusted_domains' =>
             array (
               0 => 'localhost',
               1 => 'your.domain/IP.org',
             ),
            ```

            The entry of the trusted domains is important, because one of the Fail2Ban filters deals with trusted domain errors ("Trusted domain error", see below). By default, if you try to access with an untrusted domain, Nextcloud will show an error message.  

            !!! attention
                Take care, if you use this "Trusted domain error" `failregex` option and you then reload the page several times (more often than `maxretry` value in the Fail2Ban jail file) you lockout yourself also for logging in via a trusted domain from the IP address you are using.

    1. Create new ***Fail2Ban filter***, e.g. `/etc/fail2ban/filter.d/nextcloud.conf`:

        ```ini
        # Fail2Ban filter for Nextcloud

        [Definition]
        _groupsre = (?:(?:,?\s*"\w+":(?:"[^"]+"|\w+))*)
        failregex = ^\{%(_groupsre)s,?\s*"remoteAddr":"<HOST>"%(_groupsre)s,?\s*"message":"Login failed:
                    ^\{%(_groupsre)s,?\s*"remoteAddr":"<HOST>"%(_groupsre)s,?\s*"message":"Trusted domain error.
        datepattern = ,?\s*"time"\s*:\s*"%%Y-%%m-%%d[T ]%%H:%%M:%%S(%%z)?"
        ```

    1. Create new ***Fail2Ban jail file*** `/etc/fail2ban/jail.d/nextcloud.local`:

        ```ini
        [nextcloud]
        enabled = true
        backend = auto
        logpath = /mnt/dietpi_userdata/nextcloud_data/nextcloud.log
        port = 80,443
        protocol = tcp
        filter = nextcloud
        maxretry = 5
        bantime = 600
        ```

        Assure that the `logpath` matches the `'datadirectory'` value in the Nextcloud configuration file (`config.php`, see above), or the `'logfile'` value if defined.

        Properties not defined here are taken from the `[DEFAULT]` block in `/etc/fail2ban/jail.conf`, or `/etc/fail2ban/jail.local` if present.  
        Note the setting `backend = auto`: By default, `backend` is set to `systemd` in `/etc/fail2ban/jail.conf`. As a result, Fail2Ban would ignore the `logpath` entry here in the jail `nextcloud.local`, with the consequence that Fail2Ban does not recognize an attack on Nextcloud (port 80, 443), even though attacks are logged in `/mnt/dietpi_userdata/nextcloud_data/nextcloud.log`.

    1. Restart Fail2Ban:

        ```sh
        systemctl restart fail2ban
        ```

    1. Test your settings by trying to sign in multiple times from a remote PC with a wrong user or password. After `maxretry` attempts your IP should be banned for `bantime` seconds (DietPi does not respond anymore) as the default action by Fail2Ban is `route`, specified in `/etc/fail2ban/jail.conf` and defined in `/etc/fail2ban/action.d/route.conf`.

    1. Check the current status on your DietPi:

        ```sh
        fail2ban-client status nextcloud
        ```

        IPs can be unbanned via:

        ```sh
        fail2ban-client unban 123.123.123.123
        ```

    See also:

    - [Fail2Ban](system_security.md#fail2ban)
    - <https://help.nextcloud.com/t/repeated-login-attempts-from-china/6510/11?u=michaing>
    - <https://www.c-rieger.de/nextcloud-installationsanleitung/#c06>

=== "Update"

    1. Option: Use the web-based updater from within the Nextcloud web UI settings.
    2. Option: Use the updater script from console (recommended):

        ```sh
        phpenmod phar # The PHP Phar module is required
        sudo -u www-data php /var/www/nextcloud/updater/updater.phar
        y # Starts download and install of files
        y # Starts the internal database upgrade and migration steps
        N # Do not keep maintenance mode active
        ```

    3. Follow the official documentation for a manual upgrade process: <https://docs.nextcloud.com/server/latest/admin_manual/maintenance/manual_upgrade.html>

=== "FAQ"

    **Where is my data stored?**

    `/mnt/dietpi_userdata/nextcloud_data` (or `dietpi.txt` choice)

    **Why am I limited to 2 GiB file size uploads?**

    DietPi will automatically apply the max supported upload size to the PHP and Nextcloud configs.

    - 32-bit systems can handle 2 GiB
    - 64-bit systems can handle 8796 PiB, yep, in petabyte
    - `echo -e "$(( $(php -r 'print(PHP_INT_MAX);') / 1024 / 1024)) MiB"`

    **Will my data be saved after deinstallation?**

    Your user data directory will stay after deinstallation. As well a database backup will be saved to your user data directory. Thus you can easily restore your instance by reinstalling Nextcloud and restore the database dump.

    **How can I check my OPcache status?**

    PHP uses a so called *OPcache* to store PHP scripts in optimised *opcode* format in RAM, which speeds up browser access as the raw PHP scripts do not need to be read from disk and parsed first.  
    The Nextcloud admin panel includes a check for sufficient OPcache settings and in case shows a recommendation for settings to apply. If such appears, we recommend to apply them with an own configuration file, e.g.:

    ```sh
    php_version=$(php -r 'echo PHP_MAJOR_VERSION.".".PHP_MINOR_VERSION;')
    echo -e '; Custom Nextcloud OPcache settings\n; priority=99\nopcache.memory_consumption=128' > "/etc/php/$php_version/mods-available/custom.ini"
    phpenmod custom
    systemctl restart "php$php_version-fpm"
    ```

    The first line detects the PHP version, which is 8.2 on Debian Bookworm and 8.4 on Debian Trixie and newer. The last line restarts PHP-FPM, so that the new settings are applied. Afterwards, the Nextcloud admin panel shows whether the OPcache settings are sufficient.

    **What shall I do about the missing `imagick` PHP module?**

    After a fresh install via `dietpi-software`, the Nextcloud admin panel shows a warning about the missing `imagick` PHP module. We propose to ignore it: `imagick` is not needed at all and a subject of discussion about security issues.  
    If you must mute this warning, you can install the module manually:

    - Debian Trixie and newer:

        ```sh
        sudo apt install php-imagick libmagickcore-7.q16-10-extra
        ```

    - Debian Bookworm:

        ```sh
        sudo apt install php-imagick libmagickcore-6.q16-6-extra
        ```

    The `imagick` related warning can be solved alternatively by disabling the `Theming` app (in the Nextcloud apps settings), if no manual theming is done to the Nextcloud instance anyway.

***

Website: <https://nextcloud.com/>  
Official documentation: <https://docs.nextcloud.com/server/latest/admin_manual/contents.html>  
YouTube video tutorial #1: [DietPi Nextcloud Setup on Raspberry Pi 3 B Plus](https://www.youtube.com/watch?v=Q3R2RqFSyE4)  
YouTube video tutorial #2: [DietPi Docker Nextcloud External Storage Setup with SAMBA SERVER on RPI3B](https://www.youtube.com/watch?v=NOb12BuNpZ8)

## Nextcloud Talk

Host video calls on your own Nextcloud instance. The TURN server ***Coturn*** will be installed and configured as well to allow reliable video calls through outside the local network, NAT and firewall setups.

Also installs:

- [**Nextcloud**](#nextcloud)
- **Coturn**

![Nextcloud Talk app screenshot](../assets/images/dietpi-software-cloud-nextcloudtalk.png "Nextcloud Talk app screen"){: width="2560" height="1440" loading="lazy"}

=== "Installation notes"

    For video call throughout your local network, a so called [TURN server](https://en.wikipedia.org/wiki/Traversal_Using_Relays_around_NAT) is required. *Coturn* is a common implementation and hence installed by default together with our Nextcloud Talk option.

    During installation you will be asked to enter your server's external domain and a port, that you want to use for the Coturn TURN server. Note that you need to forward the chosen port and/or open it in your firewall.

    Coturn will be configured with authentication via shared secret and some additional security measures. For details, see this HowTo: <https://help.nextcloud.com/t/howto-setup-nextcloud-talk-with-turn-server/30794>

***

Website: <https://nextcloud.com/talk/>  
Source code: <https://github.com/nextcloud/spreed>  
Coturn source code: <https://github.com/coturn/coturn>

## UrBackup

UrBackup Server is an Open Source client/server backup system, that through a combination of image and file backups accomplishes both data safety and a fast restoration time.  
Basically, it allows you to create a complete system backup for systems on your network, using a simple web interface.  
Clients are available for Windows, macOS, Linux and FreeBSD.

![UrBackup interface screenshot](../assets/images/dietpi-software-cloud-urbackup.png "UrBackup interface screen"){: width="400" height="103" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via TCP port **55414**:

    - URL: `http://<your.IP>:55414`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Configuration"

    The **configuration of UrBackup** is within these options:

    - UrBackup web interface, tab `Settings`
    - UrBackup configuration file, `/etc/default/urbackupsrv`  

        After editing the config file, the service needs to be restart for changes to take effect:

        ```sh
        systemctl restart urbackupsrv
        ```

    **Best practice: Disable "Allow client-side pausing of backups"**  
    Backup procedures sometimes are paused by the client side which leads to a long backup duration. To avoid this the pausing can be deactivated via the UrBackup web interface:

    - Select `Settings`
    - Select tab `General` -> `Permissions`
    - Uncheck option `Allow client-side pausing of backups`
    - Alternatively this can also be set via the client resp. group based settings in the `Settings` area

=== "Backup storage path"

    The location of the backups can be set **prior to installing UrBackup** via `SOFTWARE_URBACKUP_BACKUPPATH` setting in `/boot/dietpi.txt`. It defaults to `/mnt/dietpi_userdata/urbackup`.

    After the installation, the path can be changed via web interface:

    - Select `Settings`
    - Select tab `General` -> `Server`
    - Change `Backup Storage Path`
    - Click `Save`

    ???+ note "Backup storage directory and access rights"
        It is necessary that the new backup directory exists, as UrBackup usually has no permissions to pre-create it.  
        Additionally, you need to grant UrBackup write access. It can be achieved via

        ```sh
        mkdir /path/to/backup/storage
        chown -R urbackup:urbackup /path/to/backup/storage
        ```

=== "Download the client"

    Install the appropriate client on the systems you wish to backup from <https://www.urbackup.org/download.html#client_windows>.  
    Remark: For Windows 7 (outdated), the [client version 2.4.11](https://www.urbackup.org/downloads/Client/2.4.11/) has to be used.

=== "Download cache"

    Via web interface `Settings` > `Advanced` section, a temporary download buffer can be enabled, where backups are stored to during download, before being moved to the final backup path. See the [corresponding UrBackup documentation chapter](https://www.urbackup.org/administration_manual.html#x1-700008.5.1) for details.  
    By default the `/tmp` tmpfs (RAM disk) is used for this, which causes issues if you do not have several free GiB of RAM. The directory can be changed via:

    ```sh
    nano /etc/default/urbackupsrv
    ```

    The relevant entry is `DAEMON_TMPDIR`:

    ```sh
    #Temporary file directory
    # -- this may get very large depending on the advanced settings
    DAEMON_TMPDIR='/tmp'
    ```

    Note that this means doubled file writes and has no benefits as long as the backup duration from clients' side is not time critical, or your backup drive is not very slow. It makes sense only if you have a much faster drive available, or plenty GiB of free RAM to use as backup download buffer.

=== "View logs"

    UrBackup logs to `/var/log/urbackup.log` by default. The path to the log file can be changed via `/etc/default/urbackupsrv`. See "Configuration" tab for details.

=== "Update"

    You can easily update UrBackup by reinstalling it. Your settings and data are preserved:

    ```sh
    dietpi-software reinstall urbackupserver
    ```

***

Official website: <https://www.urbackup.org/>  
Official documentation: <https://www.urbackup.org/administration_manual.html>  
Official forums: <https://forums.urbackup.org/>

## Gogs

Your very own GitHub style server, with web interface.

![Gogs web interface screenshot](../assets/images/dietpi-software-cloud-gogs.png "Gogs web interface screen"){: width="400" height="175" loading="lazy"}

See also the [**Git**](programming.md#git) client which is available in `dietpi-software` as an installation package.

=== "Access to the web interface"

    The web interface is accessible via TCP port **3000**:

    - URL: `http://<your.IP>:3000`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "First run setup"

    Has to be done once, when connected to the web interface:

    - Change the following values only:
        - Database Type: `MySQL`
        - Host: `/run/mysqld/mysqld.sock`
        - Password: `<your global password>` (default: `dietpi`)
        - Repository Root Path: `/mnt/dietpi_userdata/gogs-repo`
        - Run User: `gogs`
        - Domain: `<your.domain/IP>`
        - Application URL: `http://<your.domain/IP>:3000/`
        - Log Path: `/var/log/gogs`
    - Scroll to the bottom of page and select "Install Gogs".
    - Depending on whether the application URL above was entered correctly/is accessible by the connected browser, you may need to reconnect to the web page using the IP address, e.g.: `http://<your.IP>:3000`
    - Once the page has reloaded, you will need to click `Register` to create the admin account.

=== "External access"

    If you wish to allow external access to your Gogs server, you will need to setup port forwarding on your router, pointing to the IP address of your DietPi device.

    - Port: 3000
    - Protocol: TCP

    If an external access is used, HTTPS is strongly recommended to increase your system security. You can get a free certificate e.g. via [dietpi-letsencrypt](../dietpi_tools.md#dietpi-letsencrypt){:class="nospellcheck"}.

=== "View logs"

    Initial service logs can be viewed via:

    ```sh
    journalctl -u gogs
    ```

    Daemon logs can be found in the following directory:

    ```
    /var/log/gogs
    ```

=== "Update"

    You can easily update Gogs by reinstalling it. Your settings and data are preserved by this:

    ```sh
    dietpi-software reinstall gogs
    ```

***

Official documentation: <https://gogs.io/getting-started/introduction>  
Source code: <https://github.com/gogs/gogs>  
License: [MIT](https://github.com/gogs/gogs/blob/main/LICENSE)

## Gitea

Your very own GitHub style server, with web interface.

![Gitea logo](../assets/images/dietpi-software-cloud-gitea.jpg){: width="320" height="200" loading="lazy"}

See also the [**Git**](programming.md#git) client which is available in `dietpi-software` as an installation package.

=== "Access to the web interface"

    The web interface is accessible via port **3000**:

    - URL: `http://<your.IP>:3000`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "First run setup"

    Has to be done once, when connected to the web interface:

    - Change the following values only:
        - Host: `/run/mysqld/mysqld.sock`
        - Password: `<your global password>` (default: `dietpi`)
        - Server Domain: `<your.domain/IP>`
        - Gitea Base URL: `http://<your.domain/IP>:3000/`
        - Log Path: `/var/log/gitea` (However, file logging is disabled by default.)
    - Scroll to the bottom of page and select "Install Gitea".
    - Depending on whether the base URL above was entered correctly/is accessible by the connected browser, you may need to reconnect to the web page using the IP address, e.g.: `http://<your.IP>:3000`
    - Once the page has reloaded, you will need to click `Register` to create the admin account.

=== "External access"

    If you wish to allow external access to your Gitea server, you will need to setup port forwarding on your router, pointing to the IP address of your DietPi device.

    - Port: 3000
    - Protocol: TCP

    If an external access is used, HTTPS is strongly recommended to increase your system security. You can get a free certificate e.g. via [dietpi-letsencrypt](../dietpi_tools.md#dietpi-letsencrypt){:class="nospellcheck"}.

=== "Fail2Ban integration"

    Using Fail2Ban your can block IP addresses after failed login attempts. This hardens your system against e.g. brute-force attacks.

    === "When using journal logging (default)"

        By default Gitea logs to the systemd journal (see "View logs" tab), in which case Fail2Ban protection can be enabled with the following steps:

        Create a new filter `/etc/fail2ban/filter.d/gitea.conf`:

        ```ini
        [Definition]
        journalmatch = _SYSTEMD_UNIT=gitea.service
        failregex = Failed authentication attempt for \x1b\[1m.+\x1b\[0m from \x1b\[1m<HOST>:\d+\x1b\[0m:
        ```

        Create a new jail `/etc/fail2ban/jail.d/gitea.conf`:

        ```ini
        [gitea]
        enabled = true
        backend = systemd
        ```

    === "When using file logging"

        When file logging is enabled (see "View logs" tab), Fail2Ban protection can be enabled with the following steps:

        Create a new filter `/etc/fail2ban/filter.d/gitea.conf`:

        ```ini
        [Definition]
        failregex = Failed authentication attempt for .+ from <HOST>:\d+:
        ```

        Create a new jail `/etc/fail2ban/jail.d/gitea.conf`:

        ```ini
        [gitea]
        enabled = true
        backend = auto
        logpath = /var/log/gitea/gitea.log
        ```

    You can specify other properties like `maxretry` or `bantime` to overwrite the defaults in `/etc/fail2ban/jail.conf` or `/etc/fail2ban/jail.local` if present. When done:

    - Restart Fail2Ban: `systemctl restart fail2ban`
    - Try to login to the Gitea web interface with a wrong password.
    - Check whether the failed login has been detected: `fail2ban-client status gitea`
    - When you further try to login `maxretry` times, your IP should be banned for `bantime` seconds, so that neither the Gitea web interface, nor SSH or any other network application will respond to requests from your client. When Fail2Ban was installed via `dietpi-software`, by default `route`/`blackhole` blocking is used, so that `ip r` on the server should show a `blackhole` route for your client's IP.
    - See also:
        - [Fail2Ban](system_security.md#fail2ban)
        - <https://docs.gitea.com/administration/fail2ban-setup>

=== "View logs"

    By default, logs can be viewed with the following command:

    ```sh
    journalctl -u gitea
    ```

    File logging to `/var/log/gitea/gitea.log` can be enabled by editing `/mnt/dietpi_userdata/gitea/custom/conf/app.ini` and changing `MODE = console` in the `[log]` section to `MODE = file`.

=== "Update"

    You can easily update Gitea by reinstalling it. Your settings and data are preserved by this:

    ```sh
    dietpi-software reinstall gitea
    ```

***

Official website: <https://about.gitea.com/>  
Official documentation: <https://docs.gitea.com/>  
Official forum: <https://forum.gitea.com/>  
Source code: <https://github.com/go-gitea/gitea>  
License: [MIT](https://github.com/go-gitea/gitea/blob/main/LICENSE)

## Forgejo

Your very own GitHub style server, with web interface.

![Forgejo logo](../assets/images/dietpi-software-cloud-forgejo.svg){: width="300" height="113" loading="lazy"}

See also the [**Git**](programming.md#git) client which is available in `dietpi-software` as an installation package.

=== "Access to the web interface"

    The web interface is accessible via port **3000**:

    - URL: `http://<your.IP>:3000`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "First run setup"

    Has to be done once, when connected to the web interface:

    - Change the following values only:
        - Host: `/run/mysqld/mysqld.sock`
        - Password: `<your global password>` (default: `dietpi`)
        - Server Domain: `<your.domain/IP>`
        - Forgejo Base URL: `http://<your.domain/IP>:3000/`
        - Log Path: `/var/log/forgejo` (However, file logging is disabled by default.)
    - Scroll to the bottom of page and select "Install Forgejo".
    - Depending on whether the base URL above was entered correctly/is accessible by the connected browser, you may need to reconnect to the web page using the IP address, e.g.: `http://<your.IP>:3000`
    - Once the page has reloaded, you will need to click `Register` to create the admin account.

=== "External access"

    If you wish to allow external access to your Forgejo server, there are some options, here are two of them:
    
    1. You can setup port forwarding on your router, pointing to the IP address of your DietPi device.

        - Port: 3000
        - Protocol: TCP

    2. Without port forwarding, you can setup a tunnel or reverse proxy with services like [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/).

    If an external access is used, HTTPS is strongly recommended to increase your system security. You can get a free certificate e.g. via [dietpi-letsencrypt](../dietpi_tools.md#dietpi-letsencrypt){:class="nospellcheck"}.

=== "Fail2Ban integration"

    Using Fail2Ban your can block IP addresses after failed login attempts. This hardens your system against e.g. brute-force attacks.

    === "When using journal logging (default)"

        By default Forgejo logs to the systemd journal (see "View logs" tab), in which case Fail2Ban protection can be enabled with the following steps:

        Create a new filter `/etc/fail2ban/filter.d/forgejo.conf`:

        ```ini
        [Definition]
        journalmatch = _SYSTEMD_UNIT=forgejo.service
        failregex = Failed authentication attempt for .+ from <HOST>:\d+:
        ```

        Create a new jail `/etc/fail2ban/jail.d/forgejo.conf`:

        ```ini
        [forgejo]
        enabled = true
        backend = systemd
        ```

    === "When using file logging"

        When file logging is enabled (see "View logs" tab), Fail2Ban protection can be enabled with the following steps:

        Create a new filter `/etc/fail2ban/filter.d/forgejo.conf`:

        ```ini
        [Definition]
        failregex = Failed authentication attempt for .+ from <HOST>:\d+:
        ```

        Create a new jail `/etc/fail2ban/jail.d/forgejo.conf`:

        ```ini
        [forgejo]
        enabled = true
        backend = auto
        logpath = /var/log/forgejo/forgejo.log
        ```

    You can specify other properties like `maxretry` or `bantime` to overwrite the defaults in `/etc/fail2ban/jail.conf` or `/etc/fail2ban/jail.local` if present. When done:

    - Restart Fail2Ban: `systemctl restart fail2ban`
    - Try to login to the Forgejo web interface with a wrong password.
    - Check whether the failed login has been detected: `fail2ban-client status forgejo`
    - When you further try to login `maxretry` times, your IP should be banned for `bantime` seconds, so that neither the Forgejo web interface, nor SSH or any other network application will respond to requests from your client. When Fail2Ban was installed via `dietpi-software`, by default `route`/`blackhole` blocking is used, so that `ip r` on the server should show a `blackhole` route for your client's IP.
    - See also: [Fail2Ban](system_security.md#fail2ban)

=== "View logs"

    By default, logs can be viewed with the following command:

    ```sh
    journalctl -u forgejo
    ```

    File logging to `/var/log/forgejo/forgejo.log` can be enabled by editing `/mnt/dietpi_userdata/forgejo/custom/conf/app.ini` and changing `MODE = console` in the `[log]` section to `MODE = file`.

=== "Update"

    You can easily update Forgejo by reinstalling it. Your settings and data are preserved by this:

    ```sh
    dietpi-software reinstall forgejo
    ```

***

Official website: <https://forgejo.org/>  
Official documentation: <https://forgejo.org/docs/latest/>  
Source code: <https://codeberg.org/forgejo/forgejo>  
License: [MIT](https://codeberg.org/forgejo/forgejo/src/branch/forgejo/LICENSE)

## Syncthing

Backup and sync server with web interface. Extremely lightweight and efficient as no webserver is required.

![Syncthing web interface screenshot](../assets/images/dietpi-software-cloud-syncthing.png "Syncthing web interface screen"){: width="400" height="195" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via port **8384**:

    URL = `http://<your.IP>:8384`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "First run setup"

    Has to be done once, when connected to the web interface.

    - When the `Danger! Please set a GUI Authentication User and Password in the Settings dialog.` box appears, click the `settings` button inside the box.
    - Under `GUI Authentication User` and `GUI Authentication Password`: Enter new login details you would like to use for access to the web interface. Then click `save`.

    DietPi will automatically setup your default folder share to `/mnt/dietpi_userdata`.

=== "Setup a second system to sync with"

    In this example we will use a Windows system. The goal is to "sync" the user data from your DietPi device with another system.

    - Download, extract and run the Windows application `syncthing.exe`: <https://syncthing.net/downloads/>.
    - Syncthing web interface will load automatically, if not, you can access it via `http://127.0.0.1:8384/`.
        - Click `Actions` at the top right, then select `Show ID`. Copy the UUID code.
    - On the DietPi device, open the web interface and click `Add remote device` (bottom right).
        - Under `Device ID`, paste in the UUID we copied earlier.
        - Under `Device name`, enter any name. e.g.: *My Windows PC*.
        - Under `Share Folders With Device` tick/select DietPi user data, then click `save`.
    - After a few seconds, go back to the Windows web interface `http://127.0.0.1:8384/`. You should receive a message asking you to confirm the new device, click `Add Device`.
        - Under `Share Folders With Device` tick/select DietPi user data, then click `save`.

    You devices should now duplicate the user data from your DietPi device to your Windows PC.

=== "Update"

    **Normally, the built-in update should be used from the web UI.**

    If Syncthing needs to be reinstalled or repaired (e.g. broken instance), use the DietPi software reinstall command:

    ```sh
    rm -R /opt/syncthing
    dietpi-software reinstall syncthing
    ```

***

Website: <https://syncthing.net>

## MinIO

It is an open source Kubernetes Native, High Performance Object Storage (S3 Compatible). It helps building cloud-native data infrastructure for machine learning, analytics and application data workloads.

![MinIO setup diagram](../assets/images/dietpi-software-cloud-minio.jpg){: width="417" height="443" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via TCP port **9001** and S3 clients need to connect via TCP port **9004**:

    - Web UI URL: `http://<your.IP>:9001`
    - S3 API URL: `http://<your.IP>:9004`
    - Username: `dietpi`
    - Password: `<your global software password>` (default: `dietpi`). Note: MinIO requires passwords of at least 8 characters. If your global software password is shorter, it will be automatically repeated until reaching 8 characters (e.g. `dietpi` becomes `dietpidietpi`).

    !!! warning "Passwords stored unencrypted"
        The admin password is stored unencrypted in two locations, readable by `root` and the `minio-user` group:

        - `/etc/default/minio` for the MinIO server
        - `/mnt/dietpi_userdata/minio-data/.mc/config.json` for the console client `mc`

        Change the password ASAP after initial setup, and keep access to these files restricted.

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Console client (`mc`)"

    The MinIO console client `mc` is installed alongside the server and pre-configured with a `local` alias pointing to the local MinIO instance. A shell alias is set up so that `mc` can be invoked directly from the command line, running as the `minio-user` system user:

    ```sh
    mc admin info local
    ```

    ```sh
    mc ls local
    ```

    ```sh
    mc mb local/mybucket
    ```

    !!! note "Conflict with GNU Midnight Commander"
        The command `mc` is also used by [GNU Midnight Commander](system_stats.md#gnu-midnight-commander), a visual console file manager. If both are installed, the MinIO client takes precedence, hence either call Midnight Commander with full path `/usr/bin/mc`, or setup an additional alias:

        ```sh
        echo 'alias mnc=/usr/bin/mc' | sudo tee /etc/bashrc.d/midnight-commander.sh
        source /etc/bashrc.d/midnight-commander.sh
        mnc
        ```

    The client config, including the `local` server alias, is stored at `/mnt/dietpi_userdata/minio-data/.mc/config.json`.

    Official docs: <https://minio.community/community/minio-object-store/reference/minio-mc.html>

***

Official website: <https://min.io/product/overview>  
Official documentation: <https://minio.community/community/minio-object-store/>  
Source code: <https://github.com/minio/minio>  
License: [AGPLv3](https://github.com/minio/minio/blob/master/LICENSE)

## vaultwarden

vaultwarden is an unofficial Bitwarden password manager server with web interface, written in Rust.

![vaultwarden web vault screenshot](../assets/images/dietpi-software-vaultwarden.jpg "vaultwarden web vault screen"){: width="600" height="247" loading="lazy"}

=== "First access"

    - During install, a self-signed 4096-bit RSA TLS certificate is created to allow encrypted HTTPS access, which is required for access with most Bitwarden clients and reasonable as of the sensitivity of the data a password manager handles.
    - Most web browsers will warn you on access that the certificate is not trusted, although usually you can choose to ignore that and still access the web vault.
    - Most Bitwarden clients on the other hand will deny to access your server, as long as the certificate is not trusted.
    - As far as you have a public domain name for your DietPi server, we recommend to request an official trusted CA certificate, e.g. via `dietpi-letsencrypt` and setup either a reverse proxy, or configure vaultwarden to use the retrieved key and certificate directly via ROCKET_TLS setting in the config file (see "Directories" tab).

    ??? info "How do I add a self-signed certificate to the OS' Trusted Root Certification Authorities store?"

        === "Windows 10"

            1. In your browser, next to the address bar, select the warning or lock icon.
                Then select the certificate button to open Windows' Certificate view.
            2. Switch to the "Details" tab.  
                ![Import certificate on Windows 10, screenshot 1](../assets/images/import_cert_windows_1.png "Import certificate on Windows 10 - Details tab")
            3. Select "Save to file".
            4. In the newly opened window, select "Continue".  
                ![Import certificate on Windows 10, screenshot 2](../assets/images/import_cert_windows_2.png "Import certificate on Windows 10 - Continue")
            5. Leave default DER coding and select "Continue".
            6. Select "Browse" to chose a target file location.  
                ![Import certificate on Windows 10, screenshot 3](../assets/images/import_cert_windows_3.png "Import certificate on Windows 10 - Browser selection")
            7. Choose a target file location and name, it is only required temporarily.
            8. Select "Continue".
            9. Select "Finish".  
                ![Import certificate on Windows 10, screenshot 4](../assets/images/import_cert_windows_4.png "Import certificate on Windows 10 - Finish dialog")
            10. Double-click the created certificate file and select "Install certificate".
            11. Select "Local system".
            12. Select "Continue", which requires administrator permissions.  
                ![Import certificate on Windows 10, screenshot 5](../assets/images/import_cert_windows_5.png "Import certificate on Windows 10 - Administrator permissions")
            13. Choose "Save all certificates to the following store".
            14. Select "Browse".
            15. Select "Trusted Root Certification Authorities".
            16. Select "Ok".
            17. Select "Continue".
            18. Select "Finish".  
                ![Import certificate on Windows 10, screenshot 6](../assets/images/import_cert_windows_6.png "Import certificate on Windows 10 - Finish dialog")

        === "macOS"

            1. In your browser (note that this cannot be done in Safari), next to the address bar, select the warning or lock icon.
                Then select the "Certificate (Invalid)" button.  
                ![Import certificate on macOS, screenshot 1](../assets/images/import_cert_mac_1.png "Import certificate on MacOS - Certificate import"){: width="250px"}
            2. Drag the certificate icon to your desktop, it is only required temporarily.
            3. Double-click on the certificate file.  
                ![Import certificate on macOS, screenshot 2](../assets/images/import_cert_mac_2.png "Import certificate on MacOS - Certificate file selection")
            4. On the "Keychain" dropdown, select "System".
            5. Select "Add".
            6. Enter an administrator username and password.
            7. Select "Modify Keychain".  
                ![Import certificate on macOS, screenshot 3](../assets/images/import_cert_mac_3.png "Import certificate on MacOS - Keychain modification")
            8. Double-click on the certificate in the list.
            9. Select "Trust".  
                ![Import certificate on macOS, screenshot 4](../assets/images/import_cert_mac_4.png "Import certificate on MacOS - Trust selection")
            10. On the "Secure Sockets Layer (SSL)" dropdown, select "Always Trust".
            11. Click the red button in the top left corner of the window.
            12. Enter an administrator username and password.
            13. Select "Update Settings".  
                ![Import certificate on macOS, screenshot 5](../assets/images/import_cert_mac_5.png "Import certificate on MacOS - Update settings")

=== "Access to the web interface"

    The web interface is accessible via port **8001**:

    - URL = `https://<your.IP>:8001`
    - On first access, you need to create an account, either via web UI or via client (see "Client access" tab).

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Client access"

    Any official Bitwarden client will work: <https://bitwarden.com/download>

    1. Select the settings cog at the top left of the window.
    2. Add `https://<your.IP>:8001` into the custom server field.
    3. Create a new account, which will be created on your own server only.

=== "Directories"

    - Install directory: `/opt/vaultwarden`
    - Data directory: `/mnt/dietpi_userdata/vaultwarden`
    - Config file: `/mnt/dietpi_userdata/vaultwarden/vaultwarden.env`

=== "View logs"

    ```sh
    journalctl -u vaultwarden
    ```

=== "Update"

    As vaultwarden is installed via APT, it can be update with the following commands:

    ```sh
    apt update
    apt install vaultwarden
    ```

***

Official documentation: <https://github.com/dani-garcia/vaultwarden/wiki>  
Forum: <https://vaultwarden.discourse.group>  
Source code: <https://github.com/dani-garcia/vaultwarden>  
Open-source license: [GPLv3](https://github.com/dani-garcia/vaultwarden/blob/master/LICENSE.txt)

Credits: This software title has been added to DietPi-Software by @CactiChameleon9. Thank you!

## FuguHub

FuguHub transforms your DietPi device into a secure online storage system, letting you access and share files from any connected computer or device.

![FuguHub logo](../assets/images/dietpi-software-cloud-fuguhub.png){: width="149" height="140" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via regular HTTP and HTTPS ports **80** and **443**:

    - URL: `http://<your.IP>` or `https://<your.IP>` (When using HTTPS, you may ignore the browser warning because of the self-signed certificate which is used by default.)
    - Username: `dietpi`
    - Password: `<your global password>` (default: `dietpi`)

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

    !!! warning "The fact that FuguHub runs on ports 80 and 443 by default makes it incompatible with regular web servers when using the default setup."

    ![FuguHub web interface screenshot](https://user-images.githubusercontent.com/28480705/99921345-12aaec80-2d2a-11eb-8503-1687b4997db1.png "FuguHub web interface main menu"){: width="1920" height="1088" loading="lazy"}

=== "Setup details"

    - Install directory: `/home/bd`
    - Config file: `/home/bd/bdd.conf`
    - File server directory: `/mnt/dietpi_userdata/fuguhub-data`

=== "View logs"

    - Service: `journalctl -u bdd`
    - Trace: `/home/bd/trace/`  
      It contains an info about the database creation only, even after playing around with the web UI a bit.

=== "Update"

    To update FuguHub, simply reinstall it:

    ```sh
    dietpi-software reinstall fuguhub
    ```

    All your settings and data will be preserved.

***

Official website: <https://fuguhub.com/>

## File Browser

Access and manage your data from anywhere via browser with this lightweight remote file manager. Other than ownCloud and Nextcloud, it accesses the raw data on your filesystem, based on a chosen root directory, which makes it similar to Syncthing. You can setup multiple users with their own root directory and also sharing files and directories via password-protected link is possible.

![File Browser logo](../assets/images/dietpi-software-cloud-filebrowser.svg){: width="150" height="150" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via port **8084**:

    - URL = `http://<your.IP>:8084`
    - Username = `dietpi`
    - Password = `<your global password>`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Directories"

    - Install directory: `/opt/filebrowser`
    - Config directory: `/mnt/dietpi_userdata/filebrowser`
    - Default data directory: `/mnt`  
        **Remark:** If the Default data directory is changed, the new data directory should have the group `dietpi` set to ensure that the filebrowser users can manage directories via the filebrowser UI (e.g. add a new directory). Additionally, the directory permission should be set to `drwxrwxr-x` (0775).  
        Example:

        ```sh
        mkdir -p /mnt/dietpi_userdata/FilebrowserData
        chown dietpi:dietpi /mnt/dietpi_userdata/FilebrowserData
        chmod 0775 /mnt/dietpi_userdata/FilebrowserData
        ```

=== "Modify the default config"

    File Browser comes with a powerful CLI not only allowing to change the configuration, but also execute commands, set rules, etc. (some settings can also be changed via the web interface).  
    The full feature set can be found in the official documentation of File Browser, linked below, or by running:

    ```sh
    /opt/filebrowser/filebrowser --help
    ```

    Here is an example for how to change the default data directory (in this example set to `/foo/bar/baz`):

    - Stop the service:

        ```sh
        systemctl stop filebrowser
        ```

    - Apply new config:

        ```sh
        /opt/filebrowser/filebrowser config set -r /foo/bar/baz -d /mnt/dietpi_userdata/filebrowser/filebrowser.db
        ```

    - Bring the service back:

        ```sh
        systemctl start filebrowser
        ```
    **Important for execute configuration commands:** The filebrowser service need to be stopped during the commands as given in the example above.  
    Otherwise, a timeout may occur with an `timeout` error message like:

    ```console
    root@dietpi:~# /opt/filebrowser/filebrowser config cat -d /mnt/dietpi_userdata/filebrowser/filebrowser.db
    2025/02/09 14:53:05 Using database: /mnt/dietpi_userdata/filebrowser/filebrowser.db
    2025/02/09 14:53:06 timeout
    ```

=== "User management"

    The filebrowser contains its own user management. To add/change/remove users, the filebrowser UI contains a *Settings* section with a *User Management* tab.

    ![File Browser UI - User Management](../assets/images/dietpi-software-cloud-filebrowser-usermgmt.png "File Browser user management dialog"){: width="600" height="200" loading="lazy"}

=== "View logs"

    View the logs by executing:

     ```sh
     journalctl -u filebrowser
     ```

=== "Update"

    You can easily update File Browser by reinstalling it. Your settings and data are preserved by this:

    ```sh
    dietpi-software reinstall filebrowser
    ```

***

Official documentation: <https://filebrowser.org/>  
Source code: <https://github.com/filebrowser/filebrowser>  
License: [Apache 2.0](https://github.com/filebrowser/filebrowser/blob/master/LICENSE)

## NextExplorer

NextExplorer is a modern, self-hosted file explorer with a web interface. Like File Browser, it works directly on the files on your drives, so no import or sync is needed. It offers user accounts with access rules per directory, previews and a media gallery for images, videos and documents, full-text search, sharing via links, a trash and earlier versions of files, and resumable uploads of large files.

!!! info "Supported systems"
    NextExplorer is available for ARMv8 (64-bit) and x86_64 systems only, since the project provides builds for these architectures only.

![NextExplorer logo](../assets/images/dietpi-software-cloud-nextexplorer.svg){: width="150" height="150" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via port **5173**:

    - URL = `http://<your.IP>:5173`
    - Username = `dietpi` (or the email address `dietpi@dietpi.local`)
    - Password = `<your global software password>`

    ![NextExplorer web interface with photos view](../assets/images/dietpi-software-cloud-nextexplorer.webp "NextExplorer web interface"){: width="800" height="450" loading="lazy"}

    NextExplorer requires passwords with at least 6 characters. If your global software password is shorter, it is repeated until this length is reached, e.g. `dietpi` stays `dietpi`, but `test` becomes `testtest`.

    The admin account is created on the first install only. Changing the global software password later does not change it: change the password in the web interface instead, via **Account > Settings > Change Password** at the bottom of the sidebar.

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Volumes and access rules"

    Each directory inside `/mnt` is shown as a volume in the web interface, e.g. `dietpi_userdata` or a mounted USB drive. By default, all users can see all volumes. You can restrict this in the web interface via **Account > Settings > Access Control**. Folder rules there can hide a directory or make it read-only for all users, optionally including admins. Volumes which the `nextexplorer` user cannot write to are shown as read-only anyway.

    DietPi adds a folder rule which hides `dietpi_userdata/nextexplorer`, as it contains the NextExplorer database and cache.

    !!! warning "Check which volumes your users can see"
        Directories inside `/mnt` which are not meant to be shared, like a [`dietpi-backup`](../dietpi_tools/system_maintenance.md#dietpi-backup-backuprestore){:class="nospellcheck"} target at `/mnt/dietpi-backup`, are shown as volumes as well. Files are accessed as the `nextexplorer` user, so only files readable for this user can be opened. Still, it is advised to hide such directories via folder rules, before you create accounts for other users.

    To show another directory as volume root, change `VOLUME_ROOT` in the configuration file (see the **Configuration** tab). For a path outside of `/mnt`, write access needs to be granted to the service as well:

    ```sh
    systemctl edit nextexplorer
    ```

    Add the following lines, then save and exit the editor:

    ```ini
    [Service]
    ReadWritePaths=/path/to/directory
    ```

    The folder rule path for the NextExplorer data is relative to `VOLUME_ROOT`, so adjust it in **Access Control** after changing `VOLUME_ROOT`, if needed.

    The `nextexplorer` user is a member of the `dietpi` group, hence it can create and edit files in directories which are writable for this group, like the directories of other DietPi software in `/mnt/dietpi_userdata`.

=== "Configuration"

    The configuration is stored in the following environment file, which is readable for root only, as it may contain secrets:

    ```
    /mnt/dietpi_userdata/nextexplorer/nextexplorer.env
    ```

    It is pre-populated with the following options:

    | Variable | Initial value | Description |
    |---|---|---|
    | `PORT` | `5173` | TCP port of the web interface |
    | `VOLUME_ROOT` | `/mnt` | Each directory inside of it is shown as a volume |
    | `TERMINAL_ENABLED` | *(commented: `false`)* | Web terminal, see the **Web terminal** tab |
    | `OIDC_CLIENT_SECRET`, `ONLYOFFICE_SECRET`, `COLLABORA_SECRET` | *(commented)* | Secrets for single sign-on and online document editing |

    Most other settings can be changed in the web interface via **Account > Settings**. All available options are described in the official documentation: <https://cerede2000.github.io/NextExplorer/configuration/environment.html>

    After editing the file, restart the service to apply changes:

    ```sh
    systemctl restart nextexplorer
    ```

    The file is preserved on reinstall.

=== "Web terminal"

    NextExplorer offers a terminal in the web interface for admin users. It is disabled by default. When enabled, it opens a shell on your DietPi system as the `nextexplorer` user, which has write access to all volumes.

    To enable it, uncomment the following line in `/mnt/dietpi_userdata/nextexplorer/nextexplorer.env` and restart the service:

    ```
    TERMINAL_ENABLED=true
    ```

    ```sh
    systemctl restart nextexplorer
    ```

=== "Trash and file versions"

    Deleted files are moved to a trash, and earlier versions of edited files are kept. Both are stored in hidden `.nextexplorer` directories inside each volume, e.g. `/mnt/dietpi_userdata/.nextexplorer`. The trash can be opened via **Trash** in the sidebar, and its retention and the number of kept versions can be adjusted via **Account > Settings > Trash and versions**.

    When NextExplorer is uninstalled, `dietpi-software` lists these directories and asks which of them to remove. Directories which are not selected are kept, including all files in their trash.

=== "Directories"

    - Install directory: `/opt/nextexplorer`
    - Data directory: `/mnt/dietpi_userdata/nextexplorer`
    - Configuration file: `/mnt/dietpi_userdata/nextexplorer/nextexplorer.env`
    - Database: `/mnt/dietpi_userdata/nextexplorer/config/app.db`
    - Cache (thumbnails, search index): `/mnt/dietpi_userdata/nextexplorer/cache`
    - Trash and file versions: `.nextexplorer` directory inside each volume

=== "Service control"

    NextExplorer runs as systemd service `nextexplorer`. It can be controlled with the following commands:

    ```sh
    systemctl status nextexplorer
    ```

    ```sh
    systemctl stop nextexplorer
    ```

    ```sh
    systemctl start nextexplorer
    ```

    ```sh
    systemctl restart nextexplorer
    ```

=== "View logs"

    ```sh
    journalctl -u nextexplorer
    ```

=== "Update"

    You can update NextExplorer to the latest version by reinstalling it. Your configuration, database, user accounts and files are preserved:

    ```sh
    dietpi-software reinstall nextexplorer
    ```

***

Official documentation: <https://cerede2000.github.io/NextExplorer/>  
Source code: <https://github.com/cerede2000/NextExplorer>  
License: [GPL-3.0](https://github.com/cerede2000/NextExplorer/blob/main/LICENSE)

## Rclone

Rclone is a command-line program to manage files on cloud storage. It is a feature-rich alternative to cloud vendors' web storage interfaces. Over [40 cloud storage products](https://rclone.org/#providers) support Rclone, including S3 object stores, business & consumer file storage services, as well as standard transfer protocols.

![Rclone logo](../assets/images/rclone-logo.svg){: width="300" height="69" loading="lazy"}

=== "Quick start"

    Run `rclone config` to setup. See [Rclone config docs](https://rclone.org/docs/) for more details.

=== "Update"

    Rclone can be updated by simply reinstalling it:

    ```sh
    dietpi-software reinstall rclone
    ```

***

Official documentation: <https://rclone.org/>  
Source code: <https://github.com/rclone/rclone>  
License: [MIT](https://github.com/rclone/rclone/blob/master/COPYING)

## Restic

Restic is a fast, efficient and secure command-line backup program.

![Restic logo](../assets/images/restic-logo.png){: width="250" height="250" loading="lazy"}

=== "Quick start"

In order to create a repository at `/mnt/dietpi_userdata/restic-repo`, run the following command and enter the same password twice:

```console
$ restic init --repo /mnt/dietpi_userdata/restic-repo
enter password for new repository:
enter password again:
created restic repository 085b3c76b9 at /mnt/dietpi_userdata/restic-repo
Please note that knowledge of your password is required to access the repository.
Losing your password means that your data is irrecoverably lost.
```

!!! warning "Remembering your password is important! If you lose it, you won’t be able to access data stored in the repository."

For more information please read the related section in the official Restic docs: [Preparing a new repository](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html)

***

Official website: <https://restic.net/>  
Official documentation: <https://restic.readthedocs.io/en/stable/>  
Source code: <https://github.com/restic/restic>  
License: [BSD 2-Clause](https://github.com/restic/restic/blob/master/LICENSE)

## Immich

Immich is a self-hosted photo and video management solution. It provides a fast backup tool, allowing you to browse, search and organise your photos and videos without relying on cloud services. It includes features like facial recognition, object tagging, album sharing and a mobile app for automatic backup.

!!! info "System requirements"

    Immich can be installed on Debian Trixie and newer only, since the required `pgvector` PostgreSQL extension is not available as Debian package for Bookworm. It is available for ARMv8 (64-bit) and x86_64 systems only, since the `VectorChord` PostgreSQL extension provides packages for these architectures only.

!!! warning "High resource requirements"
    The Immich build process requires significant memory. `dietpi-software` hence temporarily expands the swap size where needed. On low-memory devices with slow drive, swapping can raise the build time to several hours. Generally, while it is possible, we do not recommend to run Immich on a system with less than 2 GB RAM, or less than 4 GB when running [Immich Machine Learning](#immich-machine-learning) on the same host.

![Immich logo](../assets/images/dietpi-software-cloud-immich.svg){: width="300" height="101" loading="lazy"}

=== "Access to the web interface"

    Immich is accessible via HTTP on TCP port **2283**:

    - URL: `http://<your.IP>:2283`

    On first access, create an admin account via the registration form.

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Configuration"

    The service is configured via the environment file:

    ```
    /mnt/dietpi_userdata/immich/immich.env
    ```

    The file is pre-populated with the following options:

    | Variable | Initial value | Description |
    |---|---|---|
    | `IMMICH_PORT` | `2283` | TCP port Immich listens on |
    | `IMMICH_HOST` | `0.0.0.0` | Bind address for the Immich server |
    | `IMMICH_MEDIA_LOCATION` | `/mnt/dietpi_userdata/immich/upload` | Upload location for photos and videos |
    | `IMMICH_LOG_LEVEL` | `warn` | Log level: `verbose`, `debug`, `log`, `warn`, `error`, `fatal` |
    | `IMMICH_MACHINE_LEARNING_ENABLED` | `false` | Enable machine learning features (requires separate ML server) |
    | `IMMICH_MACHINE_LEARNING_URL` | `http://127.0.0.1:3003` | URL of the ML server (auto-configured when co-installed) |
    | `DB_HOSTNAME` | `/run/postgresql` | PostgreSQL UNIX socket path |
    | `DB_USERNAME` | `immich` | PostgreSQL user name |
    | `DB_PASSWORD` | *(set during install)* | PostgreSQL password |
    | `DB_DATABASE` | `immich` | PostgreSQL database name |
    | `REDIS_SOCKET` | `/run/redis/redis-server.sock` | Redis Unix socket path |

    After editing the file, restart the service to apply changes:

    ```sh
    systemctl restart immich
    ```

=== "Directories"

    - Install directory: `/opt/immich`
    - Data directory: `/mnt/dietpi_userdata/immich`
    - Environment file: `/mnt/dietpi_userdata/immich/immich.env`
    - Upload directory: `/mnt/dietpi_userdata/immich/upload`

=== "Service control"

    Since Immich runs as systemd service, it can be controlled with the following commands:

    ```sh
    systemctl status immich
    ```

    ```sh
    systemctl stop immich
    ```

    ```sh
    systemctl start immich
    ```

    ```sh
    systemctl restart immich
    ```

=== "View logs"

    ```sh
    journalctl -u immich
    ```

=== "Machine Learning"

    Machine Learning (ML) features in Immich require the **Immich Machine Learning** server (software ID `immichml`). Refer to the [Immich Machine Learning](#immich-machine-learning) section for installation and configuration details.

    When both Immich and the ML server are installed on the same device, `dietpi-software` automatically activates the ML connection in the Immich environment file. No manual configuration is needed.

=== "Update"

    You can update Immich by reinstalling it. Your data and configuration are preserved:

    ```sh
    dietpi-software reinstall immich
    ```

***

Official website: <https://immich.app/>  
Official documentation: <https://docs.immich.app/overview/quick-start/>  
Source code: <https://github.com/immich-app/immich>  
License: [AGPLv3](https://github.com/immich-app/immich/blob/main/LICENSE)

## Immich Machine Learning

The Immich Machine Learning server adds facial recognition and smart search via CLIP embeddings to your Immich installation. It can be installed on the same device as Immich (software ID `immich`) or on a separate machine for distributed deployments.

!!! info "System requirements"

    Immich Machine Learning can be installed on Debian Trixie only, since it requires Python 3.12 or newer (Debian Bookworm ships Python 3.11), while the used machine learning models do not support Python 3.14 yet (shipped with Debian Forky). It is available for ARMv8 (64-bit) and x86_64 systems only, since the required `onnxruntime` Python package is available for these architectures only.

!!! warning "High memory demand"
    The Immich ML server requires substantial memory at runtime. `dietpi-software` hence expands the swap size where needed. Generally, while it is possible, we do not recommend to run Immich ML on a system with less than 2 GB RAM, or less than 4 GB when running [Immich Machine Learning](#immich-machine-learning) on the same host.

=== "Configuration"

    The service is configured via the environment file:

    ```
    /mnt/dietpi_userdata/immich-ml/immich-ml.env
    ```

    The file is pre-populated with the following options:

    | Variable | Initial value | Description |
    |---|---|---|
    | `IMMICH_PORT` | `3003` | TCP port the ML server listens on |
    | `IMMICH_HOST` | `127.0.0.1` | Bind address; set to `0.0.0.0` to allow connections from a remote Immich server |
    | `IMMICH_LOG_LEVEL` | `warn` | Log level: `verbose`, `debug`, `log`, `warn`, `error`, `fatal` |
    | `MACHINE_LEARNING_CACHE_FOLDER` | `/mnt/dietpi_userdata/immich-ml/model-cache` | Directory for downloaded AI model files |

    After editing the file, restart the service to apply changes:

    ```sh
    systemctl restart immich-ml
    ```

=== "Directories"

    - Install directory: `/opt/immich-ml`
    - Data directory: `/mnt/dietpi_userdata/immich-ml`
    - Environment file: `/mnt/dietpi_userdata/immich-ml/immich-ml.env`
    - Model cache: `/mnt/dietpi_userdata/immich-ml/model-cache`

=== "Service handling"

    - Start: `systemctl start immich-ml`
    - Stop: `systemctl stop immich-ml`
    - Restart: `systemctl restart immich-ml`
    - Print status: `systemctl status immich-ml`

=== "View logs"

    ```sh
    journalctl -u immich-ml
    ```

=== "Immich integration"

    **Combined installation (same device)**

    Install both Immich (option 215) and the ML server (option 216) on the same device. `dietpi-software` automatically sets `IMMICH_MACHINE_LEARNING_ENABLED=true` and `IMMICH_MACHINE_LEARNING_URL=http://127.0.0.1:3003` in `/mnt/dietpi_userdata/immich/immich.env`. No manual configuration is needed.

    **Distributed installation (separate devices)**

    To connect a remote Immich server to this ML server:

    1. Set `IMMICH_HOST=0.0.0.0` in `/mnt/dietpi_userdata/immich-ml/immich-ml.env` to allow incoming connections.
    2. Restart the ML service: `systemctl restart immich-ml`
    3. Enable ML in Immich — either via the Immich web UI or by editing `/mnt/dietpi_userdata/immich/immich.env` and setting:
        - `IMMICH_MACHINE_LEARNING_ENABLED=true`
        - `IMMICH_MACHINE_LEARNING_URL=http://<ml-server-ip>:3003`

=== "Update"

    You can update Immich Machine Learning by reinstalling it. Your data and configuration are preserved:

    ```sh
    dietpi-software reinstall immichml
    ```

***

Official website: <https://immich.app/>  
Official documentation: <https://docs.immich.app/overview/quick-start/>  
Source code: <https://github.com/immich-app/immich/tree/main/machine-learning>  
License: [AGPLv3](https://github.com/immich-app/immich/blob/main/LICENSE)

## HomeBox

HomeBox is a self-hosted home inventory and organisation system. It helps you keep track of your belongings, warranties, maintenance schedules, and locations with a simple web interface. It uses a SQLite database and is designed to be lightweight and easy to deploy.

![HomeBox logo](../assets/images/dietpi-software-cloud-homebox.svg){: width="150" height="150" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via port **7745**:

    - URL = `http://<your.IP>:7745`

    On first access, you will be prompted to create an initial user account. Therefore, click on the link "Register" below the login box.

    For secure access from the Internet via HTTPS, see the **HTTPS access via reverse proxy** tab.

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Directories"

    - Install directory: `/opt/homebox`
    - Data directory: `/mnt/dietpi_userdata/homebox`
    - Environment file: `/mnt/dietpi_userdata/homebox/homebox.env`

=== "View logs"

    View the logs by executing:

     ```sh
     journalctl -u homebox
     ```

=== "Update"

    You can update HomeBox by reinstalling it. Your database and settings are preserved:

    ```sh
    dietpi-software reinstall homebox
    ```

=== "HTTPS access via reverse proxy"

    HomeBox runs its own embedded web server on plain HTTP. To access it securely from the Internet, you can run it behind a webserver (Apache, Nginx or Lighttpd) using an existing Let's Encrypt certificate created via [DietPi-LetsEncrypt](../dietpi_tools.md#dietpi-letsencrypt){:class="nospellcheck"}.

    **Requirements**

    - A webserver installed via `dietpi-software` (Apache, Nginx or Lighttpd)
    - A valid Let's Encrypt certificate for your domain, created via `dietpi-letsencrypt` — see the [Let's Encrypt documentation](system_security.md#lets-encrypt){:class="nospellcheck"}
    - A domain name pointing to your router's public IP address

    **Router port forwarding**

    To reach HomeBox from the Internet, forward the following ports on your router to your DietPi device:

    - TCP **3100** → your DietPi IP address (HomeBox HTTPS access)
    - TCP **80** and **443** → your DietPi IP address (required by Let's Encrypt to issue and renew the certificate)

    !!! warning "Do not forward port 7745"
        Port 7745 is the plain HTTP port used directly by HomeBox. Keep it accessible on your LAN only. Do not forward it on your router.

    ???+ important "Keep port 80 open for Certbot renewal"
        Even if you only use HTTPS, Let's Encrypt requires port 80 to stay open for certificate renewals. See the [Let's Encrypt documentation](system_security.md#lets-encrypt){:class="nospellcheck"} for details.

    **Enable proxy awareness**

    Append the following line to the environment file and restart the service:

    ```sh
    G_CONFIG_INJECT 'HBOX_OPTIONS_TRUST_PROXY=' 'HBOX_OPTIONS_TRUST_PROXY=true' /mnt/dietpi_userdata/homebox/homebox.env
    systemctl restart homebox
    ```

    This tells HomeBox to trust `X-Forwarded-*` headers from the reverse proxy, so client IP addresses and HTTPS detection work correctly.

    **Webserver configuration**

    Use the tab matching your webserver. The examples below expose HomeBox on a dedicated HTTPS port **3100** and proxy to `http://127.0.0.1:7745`. Replace `<your.domain>` with the domain name of your Let's Encrypt certificate.

    === "Lighttpd"

        Create the file `/etc/lighttpd/conf-available/98-dietpi-homebox.conf`:

        ```lighttpd
        server.modules += ( "mod_proxy" )

        $SERVER["socket"] == ":3100" {
            protocol = "https://"
            ssl.engine = "enable"
            ssl.pemfile = "/etc/letsencrypt/live/<your.domain>/fullchain.pem"
            ssl.privkey = "/etc/letsencrypt/live/<your.domain>/privkey.pem"

            setenv.add-environment = ( "HTTPS" => "on" )

            proxy.server = ( "" => ( ( "host" => "127.0.0.1", "port" => 7745 ) ) )
        }
        ```

        Enable the configuration and reload the webserver:

        ```sh
        lighty-enable-mod dietpi-homebox
        systemctl reload lighttpd
        ```

        HomeBox uses a WebSocket on `/api/v1/ws/events`. Modern versions of Lighttpd (including the one shipped with Debian Bookworm) handle this automatically via `mod_proxy`. If you see WebSocket errors, install and enable `mod_wstunnel` and add a rule for `/api/v1/ws/events`.

        !!! info "Certificate renewal"
            `dietpi-letsencrypt` installs a renewal hook that reloads Lighttpd automatically. Because this configuration references the certificate files directly, no further action is needed.

    === "Apache"

        Create the file `/etc/apache2/sites-available/dietpi-homebox.conf`:

        ```apache
        Listen 3100

        <VirtualHost *:3100>
            ServerName <your.domain>

            SSLEngine on
            SSLCertificateFile /etc/letsencrypt/live/<your.domain>/fullchain.pem
            SSLCertificateKeyFile /etc/letsencrypt/live/<your.domain>/privkey.pem

            ProxyPreserveHost On
            ProxyPass / http://127.0.0.1:7745/ upgrade=websocket
            ProxyPassReverse / http://127.0.0.1:7745/
        </VirtualHost>
        ```

        Enable the required modules and the new site, then reload the webserver:

        ```sh
        a2enmod ssl proxy proxy_http proxy_wstunnel
        a2ensite dietpi-homebox
        systemctl reload apache2
        ```

        !!! info "Certificate renewal"
            When using `dietpi-letsencrypt` with the Apache webserver, the Certbot plugin reloads Apache automatically on renewal.

    === "Nginx"

        Create the file `/etc/nginx/conf.d/dietpi-homebox.conf` (not `/etc/nginx/sites-dietpi/`, because that directory is included inside the default server block):

        ```nginx
        server {
            listen 3100 ssl;
            server_name <your.domain>;

            ssl_certificate /etc/letsencrypt/live/<your.domain>/fullchain.pem;
            ssl_certificate_key /etc/letsencrypt/live/<your.domain>/privkey.pem;

            location / {
                proxy_pass http://127.0.0.1:7745;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
            }
        }
        ```

        Reload the webserver:

        ```sh
        nginx -t && systemctl reload nginx
        ```

        !!! info "Certificate renewal"
            When using `dietpi-letsencrypt` with the Nginx webserver, the Certbot plugin reloads Nginx automatically on renewal.

    **Verification**

    After setting up the proxy, verify it responds locally:

    ```sh
    curl -fk https://127.0.0.1:3100/api/v1/status
    ```

    Then open `https://<your.domain>:3100` in a browser.

    **Troubleshooting**

    - **502 Bad Gateway / connection refused**: Check that the HomeBox service is running: `systemctl status homebox`
    - **Certificate errors**: Ensure the certificate files are readable by the webserver process and that the path `/etc/letsencrypt/live/<your.domain>/` matches the certificate created by `dietpi-letsencrypt`
    - **WebSocket errors**: Make sure the WebSocket upgrade is passed through. See the notes above for each webserver
    - **LAN access still works**: Because HomeBox remains bound to `0.0.0.0:7745`, you can still access it directly at `http://<your.IP>:7745` on the LAN. To disable this and allow proxy-only access, set `HBOX_WEB_HOST=127.0.0.1` in `/mnt/dietpi_userdata/homebox/homebox.env` and restart the service

***

Official documentation: <https://homebox.software/>  
Source code: <https://github.com/sysadminsmedia/homebox>  
License: [AGPLv3](https://github.com/sysadminsmedia/homebox/blob/main/LICENSE)

## Yuvomi

Yuvomi is a self-hosted family planner with a web interface. It combines calendar, tasks, meal planning, shopping lists, budget, notes, contacts, documents and more in a single application, which can be added to the home screen of mobile devices as well. Every family member gets their own account, and access to each module can be configured per family role.

!!! info "Supported systems"
    Yuvomi is available for ARMv8 (64-bit) and x86_64 systems only, since the native modules it depends on for the database and password hashing ship pre-compiled binaries for these architectures only.

![Yuvomi logo](../assets/images/yuvomi.svg){: width="150" height="150" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via port **3004**:

    - URL: `http://<your.IP>:3004`

    On first access, you will be prompted to create the admin account. Other family members can then be invited via invite link, created by the admin.

    For access from the Internet, and to receive push notifications, see the **HTTPS access via reverse proxy** tab.

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Database encryption and backups"

    The Yuvomi database is encrypted. On first start, Yuvomi generates the database encryption key and session secret, and stores them in `/mnt/dietpi_userdata/yuvomi/.secrets`. The encryption key can be shown in the web interface as well, via **Settings > Household > Backup and restore**.

    !!! warning "Keep a backup of the encryption key"
        Without the encryption key, the database and Yuvomi backups cannot be opened anymore. If the key gets lost or damaged, there is no way to recover it. It is hence strongly advised to backup the key, or the whole `/mnt/dietpi_userdata/yuvomi` directory, right after the initial setup of your instance, e.g. via [`dietpi-backup`](../dietpi_tools/system_maintenance.md#dietpi-backup-backuprestore){:class="nospellcheck"}, and to note down the key at a safe place.

    Yuvomi can create manual and scheduled backups via its web interface, which are stored in `/mnt/dietpi_userdata/yuvomi/backups`, and can optionally be uploaded to a WebDAV server. These backups are encrypted with the same key.

=== "Configuration"

    The configuration is stored in the following environment file:

    ```
    /mnt/dietpi_userdata/yuvomi/yuvomi.env
    ```

    It is pre-populated with the following options:

    | Variable | Initial value | Description |
    |---|---|---|
    | `PORT` | `3004` | TCP port of the web interface |
    | `BIND_ADDRESS` | *(commented: all interfaces)* | Address to listen on, e.g. `127.0.0.1` for access via a reverse proxy on the same host only |
    | `TRUST_PROXY` | `loopback` | Proxies which are trusted to pass the client IP via `X-Forwarded-For` header |
    | `SESSION_SECURE` | *(commented: `false`)* | Set to `true` if Yuvomi is accessed via HTTPS |
    | `DB_PATH` | `/mnt/dietpi_userdata/yuvomi/yuvomi.db` | Database file |
    | `BACKUP_DIR` | `/mnt/dietpi_userdata/yuvomi/backups` | Backups directory |
    | `MODULES_DIR` | `/mnt/dietpi_userdata/yuvomi/modules` | Extension modules directory |
    | `LOG_LEVEL` | *(commented: `info`)* | Log level: `debug`, `info`, `warn` or `error` |
    | `WEATHER_LAT`, `WEATHER_LON`, `WEATHER_CITY` | *(commented: empty)* | Location for the weather widget |

    All available options are described in the [example environment file](https://github.com/ulsklyc/yuvomi/blob/main/.env.example) of the project. After editing the file, restart the service to apply changes:

    ```sh
    systemctl restart yuvomi
    ```

    The file is preserved on reinstall.

=== "HTTPS access via reverse proxy"

    Yuvomi runs its own web server on plain HTTP. For secure access from the Internet, and for push notifications, which require HTTPS, it can be run behind a webserver (Apache, Nginx or Lighttpd) with a Let's Encrypt certificate created via [DietPi-LetsEncrypt](../dietpi_tools/software_installation.md#dietpi-letsencrypt){:class="nospellcheck"}. Configure the webserver to proxy requests to `http://127.0.0.1:3004`, including WebSocket upgrades. An Nginx example is provided by the project: <https://github.com/ulsklyc/yuvomi/blob/main/nginx.conf.example>

    Then adjust the following options in the configuration file and restart the service:

    ```sh
    G_CONFIG_INJECT 'SESSION_SECURE=' 'SESSION_SECURE=true' /mnt/dietpi_userdata/yuvomi/yuvomi.env
    systemctl restart yuvomi
    ```

    - `TRUST_PROXY=loopback` is set by default, which trusts a reverse proxy running on the same host. If the reverse proxy runs on another host, set its IP address or subnet instead.
    - To allow access via the reverse proxy only, set `BIND_ADDRESS=127.0.0.1`.

=== "Directories"

    - Install directory: `/opt/yuvomi`
    - Data directory: `/mnt/dietpi_userdata/yuvomi`
    - Configuration file: `/mnt/dietpi_userdata/yuvomi/yuvomi.env`
    - Database: `/mnt/dietpi_userdata/yuvomi/yuvomi.db`
    - Encryption key and session secret: `/mnt/dietpi_userdata/yuvomi/.secrets`
    - Backups: `/mnt/dietpi_userdata/yuvomi/backups`
    - Extension modules: `/mnt/dietpi_userdata/yuvomi/modules`

=== "Service control"

    Yuvomi runs as systemd service `yuvomi`. It can be controlled with the following commands:

    ```sh
    systemctl status yuvomi
    ```

    ```sh
    systemctl stop yuvomi
    ```

    ```sh
    systemctl start yuvomi
    ```

    ```sh
    systemctl restart yuvomi
    ```

=== "View logs"

    ```sh
    journalctl -u yuvomi
    ```

=== "Update"

    You can update Yuvomi to the latest version by reinstalling it. Your database, backups and configuration are preserved:

    ```sh
    dietpi-software reinstall yuvomi
    ```

    `dietpi-software` asks whether to create a backup before the reinstall. It is advised to confirm this, or to create a backup via the Yuvomi web interface before.

***

Official website: <https://yuvomi.cloud/>  
Installation guide: <https://yuvomi.cloud/install.html>  
Source code: <https://github.com/ulsklyc/yuvomi>  
License: [MIT](https://github.com/ulsklyc/yuvomi/blob/main/LICENSE)

## Paperless-ngx

Paperless-ngx is a document management system that turns your scanned paper documents into a searchable online archive. Documents are processed via OCR, so their text can be found via full-text search, and they can be organised with tags, correspondents and document types, which Paperless-ngx learns to assign automatically.

!!! warning "Supported systems and resource requirements"
    Paperless-ngx is available for ARMv8 (64-bit) and x86_64 systems only, since its PyTorch dependency is not available for other architectures. It requires at least 2 GiB total memory (RAM + swap). `dietpi-software` hence expands the swap size where needed. In idle, the four services use around 600 MiB RAM, more while processing documents. OCR is CPU-intensive: on Cortex-A53 class devices, expect around 20 seconds per page.

![Paperless-ngx logo](../assets/images/dietpi-software-cloud-paperless-ngx.svg){: width="300" height="97" loading="lazy"}

=== "Access to the web interface"

    The web interface is accessible via port **8010**:

    - URL: `http://<your.IP>:8010`
    - Username: `admin`
    - Password: `<your global software password>` (default: `dietpi`)

    The admin user is created on first install only. Changing the global software password afterwards does not change the password of this user. It can be changed via the web interface.

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Adding documents"

    Documents can be added in several ways:

    - Upload them via the web interface, e.g. via drag and drop.
    - Copy them into the consumption directory `/mnt/dietpi_userdata/paperless-ngx/consume`. Paperless-ngx processes them automatically, including files in subdirectories, and removes them from this directory afterwards. Members of the `dietpi` group can write to it, so you can e.g. use [Samba](file_servers.md#samba) or let your network scanner save scans there.
    - Use one of the [mobile apps](https://docs.paperless-ngx.com/usage/#usage-mobile_upload) or the REST API.

    !!! note "Subdirectories need to be writable for the `dietpi` group"
        After processing a document, Paperless-ngx needs to remove it from the consumption directory, which requires write permissions on the directory containing it. Subdirectories created via Samba, FTP or File Browser are writable for the `dietpi` group already. Subdirectories created via SSH, SFTP or on the console are not, hence documents in them fail to be processed. In this case, make them writable for the group and restart the consumer service, which then processes them again:

        ```sh
        chmod -R g+w /mnt/dietpi_userdata/paperless-ngx/consume
        systemctl restart paperless-consumer
        ```

    !!! note "Allow other local services to write to the consumption directory"
        Local services which run as their own user, e.g. a scanner button daemon to save scans of a USB scanner, need to be members of the `dietpi` group to write to the consumption directory. Add the service user to the `dietpi` group and restart the service, so it can save its files there and Paperless-ngx can process them:

        ```sh
        usermod -aG dietpi <user>
        systemctl restart <service>
        ```

        Some services start as `root` and switch to their user themselves, without applying its group memberships, e.g. `scanbd`. For those, add the group to the systemd service instead:

        ```sh
        mkdir -p /etc/systemd/system/scanbd.service.d
        echo -e '[Service]\nSupplementaryGroups=dietpi' > /etc/systemd/system/scanbd.service.d/dietpi.conf
        systemctl daemon-reload
        systemctl restart scanbd
        ```

        The files must be readable for the `paperless` user, e.g. with mode 644.

=== "Configuration"

    The configuration is stored in the following file:

    ```
    /mnt/dietpi_userdata/paperless-ngx/paperless.conf
    ```

    The file is pre-populated with the following options:

    | Variable | Initial value | Description |
    |---|---|---|
    | `GRANIAN_HOST` | `0.0.0.0` | Bind address of the web interface |
    | `GRANIAN_PORT` | `8010` | TCP port of the web interface |
    | `PAPERLESS_DATA_DIR` | `/mnt/dietpi_userdata/paperless-ngx/data` | Database, search index and logs |
    | `PAPERLESS_MEDIA_ROOT` | `/mnt/dietpi_userdata/paperless-ngx/media` | Stored documents and thumbnails |
    | `PAPERLESS_CONSUMPTION_DIR` | `/mnt/dietpi_userdata/paperless-ngx/consume` | Directory for new documents |
    | `PAPERLESS_CONSUMER_RECURSIVE` | `true` | Consume documents in subdirectories of the consumption directory as well |
    | `PAPERLESS_DBENGINE` | `sqlite` | Database engine |
    | `PAPERLESS_REDIS` | `unix:///run/redis/redis-server.sock` | Redis UNIX socket |
    | `PAPERLESS_SECRET_KEY` | *(random, set during install)* | Secret key for session cookies |
    | `PAPERLESS_TIME_ZONE` | *(system time zone)* | Time zone for dates and times |
    | `PAPERLESS_OCR_LANGUAGE` | `eng` | OCR language(s), see the **OCR languages** tab |
    | `PAPERLESS_TASK_WORKERS` | `1` | Number of documents processed in parallel, each needing several hundred MiB RAM |

    All available options are described in the [official documentation](https://docs.paperless-ngx.com/configuration/). After editing the file, restart the services to apply changes:

    ```sh
    systemctl restart paperless-webserver paperless-consumer paperless-task-queue paperless-scheduler
    ```

    The file is preserved on reinstall.

=== "OCR languages"

    Only the English OCR language is installed by default. To process documents in other languages, install the related Tesseract language package, e.g. for German:

    ```sh
    apt install tesseract-ocr-deu
    ```

    Then add the language to `PAPERLESS_OCR_LANGUAGE` in the configuration file, multiple languages separated by `+`, e.g.:

    ```
    PAPERLESS_OCR_LANGUAGE=deu+eng
    ```

    Finally, restart the services as described in the **Configuration** tab. A list of available language packages can be shown via `apt search tesseract-ocr-`.

=== "Directories"

    - Install directory: `/opt/paperless-ngx`
    - Python virtual environment: `/opt/paperless-ngx/venv`
    - Data directory: `/mnt/dietpi_userdata/paperless-ngx`
    - Configuration file: `/mnt/dietpi_userdata/paperless-ngx/paperless.conf`
    - Documents: `/mnt/dietpi_userdata/paperless-ngx/media`
    - Consumption directory: `/mnt/dietpi_userdata/paperless-ngx/consume`

=== "Service control"

    Paperless-ngx runs as four systemd services:

    - `paperless-webserver`: Web interface and REST API
    - `paperless-consumer`: Watches the consumption directory
    - `paperless-task-queue`: Processes documents
    - `paperless-scheduler`: Runs scheduled tasks like mail fetching and index optimisation

    They can be controlled together with the following commands:

    ```sh
    systemctl status paperless-webserver paperless-consumer paperless-task-queue paperless-scheduler
    ```

    ```sh
    systemctl stop paperless-webserver paperless-consumer paperless-task-queue paperless-scheduler
    ```

    ```sh
    systemctl start paperless-webserver paperless-consumer paperless-task-queue paperless-scheduler
    ```

    ```sh
    systemctl restart paperless-webserver paperless-consumer paperless-task-queue paperless-scheduler
    ```

=== "View logs"

    ```sh
    journalctl -u paperless-webserver -u paperless-consumer -u paperless-task-queue -u paperless-scheduler
    ```

    Additionally, Paperless-ngx writes its own log files to `/mnt/dietpi_userdata/paperless-ngx/data/log`.

=== "Management commands"

    Paperless-ngx provides [management commands](https://docs.paperless-ngx.com/administration/) e.g. for rebuilding the search index, or for backups via the [document exporter](https://docs.paperless-ngx.com/administration/#exporter). Run them as `paperless` user from the `src` directory, e.g. to export all documents into a new `export` directory:

    ```sh
    sudo -u paperless mkdir -p /mnt/dietpi_userdata/paperless-ngx/export
    cd /opt/paperless-ngx/src
    sudo -u paperless ../venv/bin/python3 manage.py document_exporter /mnt/dietpi_userdata/paperless-ngx/export
    ```

=== "Update"

    You can update Paperless-ngx by reinstalling it. Your documents, database and configuration are preserved:

    ```sh
    dietpi-software reinstall paperlessngx
    ```

***

Official website: <https://docs.paperless-ngx.com/>  
Source code: <https://github.com/paperless-ngx/paperless-ngx>  
License: [GPLv3](https://github.com/paperless-ngx/paperless-ngx/blob/main/LICENSE)

[Return to the **Optimised Software list**](../software.md)
