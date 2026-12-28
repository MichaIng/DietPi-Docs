---
title: File Servers Options
description: Description of DietPi software options related to file servers
---

# File Servers

## Overview

- [**ProFTPD - Simple, efficient, lightweight FTP file server**](#proftpd)
- [**Samba - Feature rich file server**](#samba)
- [**vsftpd - Feature rich FTP file server**](#vsftpd)
- [**NFS - Network file system server**](#nfs)
- [**OpenSSH SFTP Server - SFTP file access for Dropbear**](#openssh-sftp-server)

[//]: # (Include software expandable infoblock)
--8<---------- "snippet-includes/DietPi-Software_infoblock.md"

[Return to the **Optimised Software list**](../software.md)

## ProFTPD

ProFTPD gives you access to files/music/downloads etc. on your DietPi system quickly and efficiently with minimal overhead.

![DietPi file server software ProFTPD](../assets/images/dietpi-software-fileservers-proftpd.png){: width="240" height="190" loading="lazy"}

=== "Access with Windows"

    The access to ProFTPD with **Windows** is achieved as follows:

    - Go to My Computer (Windows Explorer).
    - In the address bar at the top type `ftp://dietpi:dietpi@192.168.0.100` press enter.

    Change 192.168.0.100 to the IP address of your DietPi system.

=== "Access with an FTP client"

    The access to ProFTPD with an **FTP client** is achieved as follows:

    - Username = `dietpi`
    - Password = The same as your root login password. Default is `dietpi`
    - Address = Your IP address (e.g.: 192.168.0.100)
    - Port = 21

=== "Destination directory"

    The destination directory can be changed by replacing **/Path/To/Directory** to your target directory (within the configuration file `/etc/proftpd/proftpd.conf`):

    ```sh
    systemctl stop proftpd
    sed -i '/DefaultRoot /c\DefaultRoot /Path/To/Directory' /etc/proftpd/proftpd.conf
    systemctl start proftpd
    ```

=== "Jailing"

    Jailing means to lock users to their home folders.

    *Jailing* can be enabled in the configuration file `/etc/proftpd/proftpd.conf` via

    ```sh
    systemctl stop proftpd
    sed -i '/DefaultRoot /c\DefaultRoot ~' /etc/proftpd/proftpd.conf
    systemctl start proftpd
    ```

***

Wikipedia: <https://wikipedia.org/wiki/ProFTPD>

## Samba

The Samba server lets you share files on your DietPi system with ease based on the well known SMB networking protocol.

![DietPi file server software samba](../assets/images/dietpi-software-fileservers-samba.png){: width="400" height="290" loading="lazy"}

=== "Access to Samba"

    The access to the Samba file server is achieved as follows:

    - Address = `\\192.168.0.100\dietpi`
    - Username = `samba`
    - Password = `<your global application password>` (default: `dietpi`)

=== "Change the Samba password"

    The Samba password can be changed with

    ```sh
    smbpasswd -a samba
    ```

    In case of further users added to the system (e.g. via `adduser smbuser`), they need to be added to the group `sambashare` (e.g. via `adduser smbuser sambashare`) to be able to access the Samba exported shares.  
    In addition the Samba passwords of these users also have to be set via the `smbpasswd` command (e.g. `smbpasswd -a smbuser`).

=== "Add/change the valid user"

    To add/change the valid user do the following steps:

    - Edit `/etc/samba/smb.conf`
        - Search the entry `[dietpi]`, change `valid users = username_i_require`
        - Add the user to Samba with `smbpasswd -a username_i_require`
    - Restart services with `systemctl restart nmbd smbd`

    You can now connect to the samba server with the username and password you entered above.

=== "Destination directory"

    The destination directory can be changed by replacing **/Path/To/Directory** to your target directory (within the configuration file `/etc/samba/smb.conf`):

    ```sh
    sed -i '/path = /c\path = /Path/To/Directory' /etc/samba/smb.conf
    systemctl restart nmbd smbd
    ```

=== "Use `wsdd2` to view shares"

    In case of problems with the Samba share not showing up in the Windows network view, the `wsdd2` daemon (Web Service Dynamic Discovery host daemon) can be installed. This is achieved with the following steps:

    ```sh
    apt install wsdd2
    ```

    Start the service via:

    ```sh
    systemctl start wsdd2
    ```

    Check the service status via:

    ```sh
    systemctl status wsdd2
    ```

    !!! note "We use the WSDD2 variant written in C here"

        The original WSDD is written in Python, but we prefer the C variant, for less dependencies and RAM usage. In case, you could also use the original variant, where package and service are called `wsdd` instead of `wsdd2`.

***

Wikipedia: <https://wikipedia.org/wiki/Samba_(software)>  
YouTube video tutorial (German language): [Raspberry Pi als Datei-Server - einfache Installation eines Fileservers Samba unter DietPi](https://www.youtube.com/watch?v=XB2F_Gyjw0s){:class="nospellcheck"}

## vsftpd

Very secure FTP file server with feature rich security options.

![DietPi file server software vsftpd](../assets/images/dietpi-software-fileservers-vsftpd.png){: width="236" height="120" loading="lazy"}

=== "Access with Windows"

    The access to vsftpd with **Windows** is achieved as follows:

    - Go to My Computer (Windows Explorer).
    - In the address bar at the top type `ftp://dietpi:dietpi@192.168.0.100` press enter.

    Change `192.168.0.100` to the IP address of your DietPi system.

=== "Access with an FTP client"

    The access to vsftpd with an **FTP client** is achieved as follows:

    - Username = `dietpi`
    - Password = The same as your root login password. Default is `dietpi`
    - Address = Your IP address (e.g.: 192.168.0.100)
    - Port = 21

=== "Destination directory"

    The destination directory can be changed by replacing **/Path/To/Directory** to your target directory (within the configuration file `/etc/vsftpd.conf`):

    ```sh
    sed -i '/local_root=/c\local_root=/Path/To/Directory' /etc/vsftpd.conf
    systemctl restart vsftpd
    ```

***

Wikipedia: <https://wikipedia.org/wiki/Vsftpd>

## NFS

Network file system server.

![DietPi file server software NFS](../assets/images/dietpi-software-fileservers-nfs.png){: width="350" height="158" loading="lazy"}

=== "Access to an NFS share"

    The access to the NFS share with an **NFS client** is achieved as follows:

    - Address = IP address of your DietPi system (e.g.: 192.168.0.100)
    - Port = 2049

=== "Access configuration"

    The NFS access configuration is done via **export files**.  
    Therefore, the file `/etc/exports` can be edited as well as adding further export files within the `/etc/exports.d` directory.

    **Explanations of the export file format** are available in the Internet or can be read in the man pages (use `man exports`, therefore the package **man** needs to be installed).

    After changing the access configuration, the export information can be re-read via command

    ```
    exportfs -ra
    ```

    Alternatively the service can be restarted (`systemctl restart nfs-server`).

    The actual access configuration can be displayed with the command

    ```
    exportfs
    ```

    On the client side the mountable exports can be queried with the command

    ```
    showmount -e <NFS_SERVER>
    ```

=== "Default configuration / limit access"

    By default the DietPi NFS installation exports the directory `/mnt/dietpi_userdata` for everyone. This is configured in `/etc/exports.d/dietpi.exports`:

    ```
    /mnt/dietpi_userdata *(rw,async,all_squash,anonuid=999,anongid=1000,crossmnt,no_subtree_check)
    ```

    The `anonuid` and `anongid` values are the UID of the `nfs` user and the GID of the `dietpi` group on your system, which may differ from the example above. You can edit this file to restrict the access.

    E.g. access to the NFS share can be limited to the IP address range of 192.168.0.1-255, by editing `/etc/exports.d/dietpi.exports` as follows:

    ```
    /mnt/dietpi_userdata 192.168.0.*(rw,async,all_squash,anonuid=999,anongid=1000,crossmnt,no_subtree_check)
    ```

    Apply the new configuration via `systemctl restart nfs-server` or `exportfs -ra`.

=== "User mapping"

    Since DietPi v10.10, all users of all NFS clients, including `root`, are mapped to the `nfs` user with the `dietpi` primary group on the server, via the `all_squash` option. This is similar to how Samba maps clients to the `samba` user. Files created via NFS are hence owned by `nfs:dietpi`, so that they can be accessed by other software which is member of the `dietpi` group, like media servers.

    To map client users to local users with the same UID instead, remove the `all_squash,anonuid=...,anongid=...` options from `/etc/exports.d/dietpi.exports`, and apply it via `exportfs -ra`. Client `root` users are then mapped to the `nobody` user, unless you add the `no_root_squash` option, which grants them full root access to the exported directory.

    The DietPi update to v10.10 applies the new user mapping to existing installs, if the default export in `/etc/exports.d/dietpi.exports` has not been changed. Otherwise your export is kept as it is.

=== "NFS v3 disable/enable"

    NFS v3 is an older NFS version which ideally should be replaced by the usage of NFS v4.  
    One option to disable NFS v3 is to add a file to the directory `/etc/nfs.conf.d/` with the following content:

    ```sh
    cat << _EOF_ > "/etc/nfs.conf.d/00-dietpi.conf"
    # Disable NFS v3 (to only have NFS v4 enabled)
    #
    [nfsd]
    vers3=n
    #vers4=y
    #vers4.1=y
    #vers4.2=y
    _EOF_
    ```

    A restart of the NFS service is then necessary:

    ```sh
    systemctl restart nfs-server
    ```

    The disabled NFS v3 can be examined with:

    ```console
    root@NFS-server:/etc/nfs.conf.d# cat /proc/fs/nfsd/versions
    -3 +4 +4.1 +4.2
    ```

    The example output gives that NFS v3 is not active (-3) whereas NFS v4 is active (+4 +4.1 +4.2).

    To re-enable NFS v3 again, the entry `vers3=y` can be used, or the complete file `/etc/nfs.conf.d/00-dietpi.conf` can be deleted (also restarting the `nfs-server` service afterwards).

=== "NFS mount on macOS"

    There are some specialities when using NFS mounts on macOS:

    - Since macOS uses a non standard port to connect to NFS shares, port usage above port number 1024 need to be enabled via the `insecure` option in the server configuration.
    - Also, the remote exported path must be the full path and not only the IP address (e.g. in the macOS Finder or the mount command).
    - If an NFS v4 share shall be mounted via the macOS Finder, the file `/etc/nfs.conf` must contain `nfs.client.mount.options = vers=4`:
      
        ```sh
        sudo echo "nfs.client.mount.options = vers=4.0" >> /etc/nfs.conf
        ```
      
        It should be ensured beforehand that this line is not already included in `/etc/nfs.conf`.

    <h3>NFS Server configuration</h3>

    On the **NFS Server** side, the `/etc/exports` resp. files in the `/etc/exports.d/` directory need to contain the `insecure` option, e.g. for the default DietPi NFS Server configuration:

    ```
    /mnt/dietpi_userdata *(rw,async,insecure,all_squash,anonuid=999,anongid=1000,crossmnt,no_subtree_check)
    ```

    <h3>NFS Client configuration</h3>

    To mount a DietPi NFS share on a **macOS client**, the full remote exported path is entered, e.g. with the following command: 

    ```
    mkdir ~/dietpi.exports
    mount_nfs -o vers=4 192.168.0.100:/mnt/dietpi_userdata ~/dietpi.exports
    ```

    This generates a mount point in the macOS user's directory space and mounts the exported `/mnt/dietpi_userdata` from the NFS Server (with IP address 192.168.0.100) to it.  
    **Note:** NFS v4 is recommended via the `vers=4` option.

    On macOS, a permanent mount can be achieved by going to the System Settings, searching for Login Items and drag&drop the mount:

    ![macOS permanent NFS mount](../assets/images/dietpi-software-fileserver-macos_permanent_nfs_mount.jpg "macOS permanent mount"){: width="695" height="145" loading="lazy"}

    **Note:** Further details about the `nfs` and `mount_nfs` commands can be found with typing `man nfs` and `man mount_nfs` in the terminal on macOS. The man pages contain the current information about how the system behaves and optional parameters on how to mount successfully.

***

Wikipedia: <https://wikipedia.org/wiki/Network_File_System>  
DietPi Blog: [DietPi and NFS: Basics and improving security](https://dietpi.com/blog/?p=3581)

## OpenSSH SFTP Server

The SFTP server of OpenSSH, which enables file access via SFTP when using [Dropbear](ssh.md#dropbear) as SSH server.  
Dropbear does not have an SFTP server built in. Since OpenSSH 9.0, also `scp` uses the SFTP protocol by default. Without an SFTP server, `sftp`, `scp`, `sshfs`, and clients like WinSCP or FileZilla in SFTP mode hence fail to connect to Dropbear. With the [OpenSSH server](ssh.md#openssh), the SFTP server is installed already.

=== "Installation"

    The OpenSSH SFTP Server can be installed together with Dropbear via the **SSH Server** menu of `dietpi-software` by selecting **Dropbear + SFTP**, or for automated first run setups with `AUTO_SETUP_SSH_SERVER_INDEX=-3` in `dietpi.txt`. Alternatively, it can be installed via command line:

    ```sh
    dietpi-software install sftpserver
    ```

    There is nothing to configure: Dropbear calls `/usr/lib/sftp-server` for SFTP connections, which is provided by the `openssh-sftp-server` package.

=== "Access with an SFTP client"

    The access with an **SFTP client** is achieved with the SSH login credentials:

    - Address = Your IP address (e.g.: 192.168.0.100)
    - Port = 22
    - Username = `dietpi` or any other login user
    - Password = The password of that user, or an SSH key

    E.g. from the command line:

    ```sh
    sftp dietpi@192.168.0.100
    ```

    !!! note "Same permissions as the SSH login"

        The SFTP server runs with the permissions of the logged in user, and it is not restricted to a specific directory. Logged in as `root`, all files of the system can be accessed and changed. Hence, it is a good idea to use the `dietpi` user or a dedicated user for file transfers.  
        With the OpenSSH server, users can be restricted to SFTP and locked into a directory, see [SFTP chroot](ssh.md#openssh).

=== "SFTP clients"

    Common SFTP clients per platform:

    - **Linux, macOS and other UNIX-like systems:** `sftp` and `scp` from the OpenSSH client, as well as `curl`
    - **Windows:** `sftp` and `scp` from the OpenSSH client, which is included in Windows 10 and newer, `psftp` and `pscp` from [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html), and the graphical [WinSCP](https://winscp.net/eng/download.php)
    - **Graphical clients for Linux, macOS and Windows:** [FileZilla](https://filezilla-project.org/), and on macOS also [Cyberduck](https://cyberduck.io/)
    - **Linux file managers:** e.g. GNOME Files or Dolphin open `sftp://dietpi@192.168.0.100/` directly, when entered into the address bar

    `curl` checks the server's host key against `~/.ssh/known_hosts`, hence connect once with `ssh` or `sftp` before. E.g. with an SSH key, upload a file into the home directory of the `dietpi` user, and download it again:

    ```sh
    curl --key ~/.ssh/id_ed25519 -u dietpi: -T file.txt sftp://192.168.0.100/~/
    curl --key ~/.ssh/id_ed25519 -u dietpi: -o file.txt sftp://192.168.0.100/~/file.txt
    ```

=== "Mount via SSHFS"

    With SSHFS, a directory of your DietPi system can be mounted on a client via SFTP. All traffic is encrypted, and authentication is done via SSH. Hence, it is a secure alternative to NFS and Samba shares, which also works across the Internet.

    On a Linux client, e.g. Debian based, install SSHFS and mount the DietPi userdata directory into a directory in your home:

    ```sh
    sudo apt install sshfs
    mkdir ~/dietpi
    sshfs dietpi@192.168.0.100:/mnt/dietpi_userdata ~/dietpi
    ```

    Unmount it again with:

    ```sh
    umount ~/dietpi
    ```

    For a permanent mount, set up an SSH key for `root` on the client, and connect once as `root` with `ssh` to accept the host key. Then add an entry to `/etc/fstab`, which mounts the share on first access:

    ```
    dietpi@192.168.0.100:/mnt/dietpi_userdata /mnt/dietpi fuse.sshfs _netdev,x-systemd.automount,IdentityFile=/root/.ssh/id_ed25519,allow_other,reconnect,ServerAliveInterval=15,ServerAliveCountMax=3 0 0
    ```

    Create the mount point and apply it:

    ```sh
    sudo mkdir /mnt/dietpi
    sudo systemctl daemon-reload
    sudo systemctl restart remote-fs.target
    ```

    With `allow_other`, all local users can access the mount, and all of them write files as the remote user `dietpi`.

    On macOS, SSHFS is available via [macFUSE](https://macfuse.github.io/), and on Windows via [SSHFS-Win](https://github.com/winfsp/sshfs-win).

***

Website: <https://www.openssh.com>  
Official documentation: <https://manpages.debian.org/sftp-server>

[Return to the **Optimised Software list**](../software.md)
