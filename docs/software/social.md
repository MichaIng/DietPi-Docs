---
title: Social and Publishing Software Options
description: Description of DietPi software options related to social platforms and publishing servers
---

# Social & Search

## Overview

- [**FreshRSS - A self-hosted RSS feed aggregator**](#freshrss)
- [**phpBB - Free flat-forum bulletin board software solution**](#phpbb)
- [**WordPress - Website Blog and Publishing platform**](#wordpress)
- [**Single File PHP Gallery - Host and browse your images from a web interface**](#single-file-php-gallery)
<!-- markdownlint-disable-next-line MD051 -->
- [**Baïkal - Lightweight CalDAV + CardDAV server**](#baikal)
- [**Synapse - Decentralized communication with the Matrix protocol**](#synapse)
- [**microblog.pub - A self-hosted, single-user, ActivityPub powered microblog**](#microblogpub)
- [**MediaWiki - A collaboration and documentation platform**](#mediawiki)
- [**soju - A user-friendly IRC bouncer**](#soju)

[//]: # (Include software expandable infoblock)
--8<---------- "snippet-includes/DietPi-Software_infoblock.md"

[Return to the **Optimised Software list**](../software.md)

## FreshRSS

FreshRSS is a self-hosted RSS feed aggregator.

![FreshRSS screenshot](../assets/images/dietpi-software-social-freshrss.jpg "FreshRSS main menu"){: width="400" height="247" loading="lazy"}

=== "Access to the web interface"

    The web interface of *FreshRSS* can be accessed via:

    - URL = `<http://<your.IP>/freshrss`
    - Username = `dietpi`
    - Password = `<yourGlobalSoftwarePassword>` (default: `dietpi`)

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

***

Official documentation: <https://freshrss.github.io/FreshRSS/en/users/02_First_steps.html>

## phpBB

If you always wanted your very own forum, phpBB is all you need.

Also Installs:

- Webserver, PHP and MariaDB

![phpBB example forum screenshot](../assets/images/dietpi-software-social-phpbb.png "phpBB main dialog"){: width="400" height="298" loading="lazy"}

=== "Access to the web interface"

    The web interface of *phpBB* can be accessed via:

    - URL = `http://<your.IP>/phpbb`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "First run setup"

    DietPi automatically creates the SQL database for phpBB. Please follow the steps below to enter those details into phpBB to complete the setup.

    1. Access to the phpBB website

        - URL = `http://<your.IP>/phpbb`
        - Click the "Install" tab
        - Click "Proceed to next step"
        - Click "Start install"

        [//]: # (Include Avahi Daemon <hostname>.local access textblock)
        --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

    1. MySQL/MariaDB database details

        To enter the MySQL/MariaDB database details:

        - Database server hostname or data source name (DSN) = `localhost`
        - Database username = `phpbb`
        - Database name = `phpbb`
        - Database password = `dietpi` (respectively your chosen global software password)

        - Click "Proceed to next step"
        - Click "Proceed to next step"

    1. Create your admin account

        This account will be used for full access to phpBB forum.

        - Click "Proceed to next step"
        - Click "Proceed to next step"
        - Click "Proceed to next step"

    1. Email and Server URL settings

        Use the default values.

        - Click "Proceed to next step"
        - Click "Proceed to next step"

        The database tables will now be generated, please wait.

    1. Login

        Click "Login"  
        Using your admin login details that you created previously, you can now manage and create your forum pages.

        As the installation is now completed, you will need to remove the installation folder, before the forum can be live. Run the following command:

        ```sh
        rm -R /var/www/phpbb/install
        ```

    Your forum is now ready.

***

Official website: <https://www.phpbb.com/>

## WordPress

WordPress is a state-of-the-art semantic personal publishing platform with a focus on aesthetics, web standards, and usability.
It allows you to create your own website.

![WordPress logo and usage pictogram](../assets/images/dietpi-software-social-wordpress.jpg){: width="400" height="242" loading="lazy"}

=== "Access to the web interface"

    The web interface of *WordPress* can be accessed via:

    - URL = `http://<your.IP>/wordpress`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "First run setup"

    The database and config file `/var/www/wordpress/wp-config.php` are set up by `dietpi-software`, using a random database password. The first time you connect, you hence only need to enter the site title and the details of your admin account.

    !!! info "The config file is read-only for WordPress"

        Since DietPi v10.10, `wp-config.php` is owned by `root` with group `www-data` and mode `0640`, as it contains the database password and the secret keys for login cookies. WordPress can read it, but not change it. The DietPi update applies this to existing instances as well.

        Some plugins, e.g. for caching or security, try to add settings to `wp-config.php` when they are activated. They then fail or show the lines to add manually. Add these lines as root, e.g. via `sudo nano /var/www/wordpress/wp-config.php`, above the `ABSPATH` definition at the end of the file.

***

Official website: <https://wordpress.org/>

## Single File PHP Gallery

*Single File PHP Gallery* allows you to host and browse your images from a web interface.

Also Installs:

- Webserver and PHP

![Single File PHP Gallery web interface screenshot](../assets/images/dietpi-software-social-imagegallery.png "Single File PHP Gallery web interface dialog"){: width="400" height="248" loading="lazy"}

=== "Access to Image Gallery"

    The web interface of *Single File PHP Gallery* can be accessed via:

    - URL = `http://<your.IP>/gallery`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "Add images"

    To add your own images:

    - Create your image folder

        ```sh
        mkdir /var/www/gallery/MyImageFolder
        ```

    - Put an image file inside your new folder

        ```sh
        wget https://dietpi.com/images/dietpi-logo_192x192.png
        mv dietpi-logo_192x192.png /var/www/gallery/MyImageFolder/
        ```

***

Official website: <https://sye.dk/sfpg/>  
YouTube video tutorial: [DietPi: Easily set up Raspberry Pi projects (e.g. a shared photo gallery)](https://www.youtube.com/watch?v=0by117lpq_o)

## Baïkal

Baïkal is a lightweight CalDAV + CardDAV server.

![Baïkal web interface screenshot](../assets/images/dietpi-software-social-baikal.png "Baïkal web interface dialog"){: width="400" height="219" loading="lazy"}

=== "Access the web interface"

    The web interface of *Baïkal* can be accessed via:

    - URL = `http://<your.IP>/baikal/html/admin`
    - Username = `admin`
    - Password = What you set during first run setup above.

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "First run setup"

    The setup page of *Baïkal* can be accessed via:

    - URL = `http://<your.IP>/baikal/html`
    - Enter a new admin password for your account, then click the next/save button.

    The MySQL details on the next page are pre-filled by `dietpi-software`, using a random database password:

    - Database backend = `mysql`
    - MySQL host = `localhost`
    - MySQL database name = `baikal`
    - MySQL username = `baikal`

    If `sqlite` is selected as database backend, select `mysql` instead, then click the save button.

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

***

Official website: <https://sabre.io/baikal/>

## Synapse

Synapse is a server, written in Python, for communication using the Matrix protocol.

=== "Client"

    For communicating with Synapse, you can use [Element](https://element.io/), however any client that supports the Matrix protocol should work.

=== "Federation"

    Synapse is by default set up to be a private server, with no connection to any other servers. To connect to other servers (federate), see <https://github.com/matrix-org/synapse/blob/develop/docs/federate.md>.  
    Note that [frp](advanced_networking.md#frp) does not currently work with Synapse.

=== "Configuration"

    - Config directory:  
        `/mnt/dietpi_userdata/synapse`
    - Main config file:  
        `/mnt/dietpi_userdata/synapse/homeserver.yaml`
    - DietPi config override:  
        `/mnt/dietpi_userdata/synapse/homeserver.yaml.d/00-dietpi.yaml`  
        This also contains the PostgreSQL database details and that file is hence only readable to root or the `synapse` user.

    To add or change settings, best practice is to create a new override configuration, e.g.:

    ```
    /mnt/dietpi_userdata/synapse/homeserver.yaml.d/99-local.yaml
    ```

    For changes to take effect, the service needs to be reloaded:

    ```sh
    systemctl reload synapse
    ```

=== "Service control"

    The DietPi Synapse implementation creates a systemd service `synapse.service` to start and control the Synapse server. The following commands can be used:

    ```sh
    systemctl status synapse
    ```

    ```sh
    systemctl start synapse
    ```

    ```sh
    systemctl stop synapse
    ```

    ```sh
    systemctl restart synapse
    ```

    Reload configuration:

    ```sh
    systemctl reload synapse
    ```

=== "View logs"

    Logs are done to the system journal an can be viewed via:

    ```sh
    journalctl -u synapse
    ```

=== "Update"

    Since Synapse is installed into a Python venv at `/opt/synapse`, you can update it via:

    ```sh
    /opt/synapse/bin/pip3 install -U matrix-synapse
    ```

***

Official website: <https://matrix.org/>  
Official documentation: <https://matrix.org/docs/>  
Source code: <https://github.com/matrix-org/synapse>  
License: [Apache 2.0](https://github.com/matrix-org/synapse/blob/develop/LICENSE)

***

## microblog.pub

A self-hosted, single-user, ActivityPub powered microblog.

![microblog.pub blog screenshot](../assets/images/dietpi-software-social-microblogpub1.jpg "microblog.pub blog screen"){: width="400" height="337" loading="lazy"}

=== "Installation / configuration"

    The software installs automatically with a default config. Therefore it is necessary to reconfigure it using the `microblog-pub` script, which loads the environment, and brings up the app's own configuration wizard.  
    This circumstance is signalled with the following dialog at the end of the installation process:

    ![microblog.pub installation screenshot](../assets/images/dietpi-software-social-microblogpub2.jpg "microblog.pub installation dialog"){: width="640" height="142" loading="lazy"}

    To execute this reconfiguration, you can enter the following commands:

    ```sh
    exec bash
    ```

    This starts a new bash where you can execute the configuration script

    ```sh
    microblog-pub configure
    ```
 
    Remark: You can also easily reboot your system and then execute the `microblog-pub configure` command without the `bash` command before.

    ???+ warning "Setting the port number during the reconfiguration process"

        During the reconfiguration via `microblog-pub configure` you are asked - amongst others - for your domain.  
        Do not forget to add a `:8007`

=== "Configuration file"

    The `microblog.pub` configuration file is named `profile.toml`  
    and is located there: `/mnt/dietpi_userdata/microblog-pub/data/profile.toml`.  

    In case of a full reconfiguration you need to delete this file before starting the `microblog-pub configure` command.

***

Official website: <https://sr.ht/~tsileo/microblog.pub/>

## MediaWiki

This collaboration and documentation platform was originally developed for and is used by Wikipedia.

![Restic logo](../assets/images/mediawiki-logo.svg){: width="250" height="250" loading="lazy"}

=== "Access the web interface"

    The web interface of *MediaWiki* can be accessed via:

    - URL: `http://<your.IP>/wiki`

    [//]: # (Include Avahi Daemon <hostname>.local access textblock)
    --8<---------- "snippet-includes/AvahiDaemon-WebInterface-access_infoblock.md"

=== "First run setup"

    On first access, you need to go through the setup wizard. Enter the following database information:

    1. Database type: `MariaDB, MySQL, or compatible`
    1. Database host: `localhost`
    1. Database name: `mediawiki`
    1. Database table prefix: Since we use a dedicated database, you can leave this empty.
    1. Database username: `mediawiki`
    1. Database password: `<your global password>` (default: `dietpi`)

    The next steps allow you to create an admin user to use for subsequent logins and setup wiki details. As last setup step you need to download the generated `LocalSettings.php` and upload it or copy and paste the content to `/var/www/wiki/LocalSettings.php`. Since it contains the database password and secret keys, make it accessible by the webserver user only:

    ```sh
    sudo chown www-data:www-data /var/www/wiki/LocalSettings.php
    sudo chmod 0600 /var/www/wiki/LocalSettings.php
    ```

    When done, you can access your wikis main page, login with the previously created admin user and start creating content.

***

Official website: <https://www.mediawiki.org/wiki/MediaWiki>  
Source code: <https://github.com/wikimedia/mediawiki>  
License: [GPLv2](https://github.com/wikimedia/mediawiki/blob/master/COPYING)

## soju

soju is an [IRC bouncer](https://en.wikipedia.org/wiki/IRC_bouncer) – it connects to upstream IRC servers on your behalf, and then you can connect to it using multiple IRC clients. This causes chat history to be preserved without having to have the IRC client connected all the time.

![Soju graphic](../assets/images/dietpi-software-social-soju.webp "Soju graphic"){: width="400" height="201" loading="lazy"}

=== "Access to soju"

    By default, soju listens on the **6667** port, which is the default for plain text (insecure) IRC connections.

=== "Configuration file"

    The configuration file is `/mnt/dietpi_userdata/soju/config`. Its structure and configuration options are described in the [soju man page](https://soju.im/doc/soju.1.html).  

***

Official website: <https://soju.im>  
Source code: <https://git.sr.ht/~emersion/soju>  

[Return to the **Optimised Software list**](../software.md)
