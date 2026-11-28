---
title: SSH Server Choices
description: Description of DietPi SSH server options
---

# SSH Server Choices

## Overview

- [**Dropbear - Lightweight SSH Server**](#dropbear)  
- [**OpenSSH - Feature rich SSH server with SFTP/SCP support**](#openssh)  

[//]: # (Include software expandable infoblock)
--8<---------- "snippet-includes/DietPi-Software_infoblock.md"

[Return to the **Optimised Software list**](../software.md)

## Dropbear

Dropbear is a lightweight SSH server, installed by default on DietPi systems.  
Remark: You can swap or change your SSH server at any time using *DietPi-Software*.

![Dropbear logo](../assets/images/dietpi-software-sshserver-dropbear.jpg){: width="150" height="121" loading="lazy"}

=== "Access the web interface"

    The SSH server can be connected directly from Unix with the `ssh` command line program or other SSH client programs:

    - Address = Your IP address (e.g.: *192.168.0.100*)
    - Port = *22*
    - Username = `root`
    - Password = `dietpi`

=== "Restrict root logins"

    Root logins via Dropbear can be restricted from first boot on with the `SOFTWARE_DISABLE_SSH_PASSWORD_LOGINS` setting in the `dietpi.txt` file. Valid options are:

    - `0` : Allow password logins for all users, including root (default case)
    - `root` : Disable password login for root user only
    - `1` : Disable password logins for all users (assure that you have a valid SSH key applied!)

    The first boot scripts apply them via `DROPBEAR_EXTRA_ARGS` setting in `/etc/default/dropbear`, before the SSH server starts and before the network is set up.

    Later on (after the first installation run has completed), these options can be changed by the command
    
    ```sh
    /boot/dietpi/func/dietpi-set_software disable_ssh_password_logins <option>
    ```
    
    If `<option>` is skipped/empty, the one from `/boot/dietpi.txt` will be reapplied to `/etc/default/dropbear`.

=== "Public Key Authentication"

    Public **SSH authentication keys** for the users `root` and `dietpi` can be added from first boot on with the `AUTO_SETUP_SSH_PUBKEY` setting in the `dietpi.txt` file. The first boot procedure apply them to `~/.ssh/authorized_keys` of both users, before the SSH server starts and before the network is set up.  
    If **multiple keys** are used in `dietpi.txt`, each key will be added to both users root and dietpi. Multiple keys can be relevant in case multiple SSH clients which each have their on key pair(s) are used.

    A key pair can be generated with most SSH clients, e.g. with **OpenSSH** or **Dropbear** from the console (`dropbearkey` is only available if Dropbear is selected as the SSH server option):

    ```sh
    # OpenSSH client:
    ssh-keygen -t ed25519
    # Dropbear client:
    dropbearkey -t ed25519 -f ~/.ssh/id_dropbear
    ``` 

    An example output or `~/.ssh/id_ed25519.pub` content (for the `AUTO_SETUP_SSH_PUBKEY` setting in `dietpi.txt`) could be

    ```
    ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAcoZfa+8uivetL4FTstsMl1MsnkjM1ssYW9wQh77xaS root@dietpi
    ```

    Other key types are supported, but we suggest Ed25519, a modern scheme which provides best security with a small key size.  
    The commands generate a public key with an additional **key comment** at the end of the generated line, `root@dietpi` in the above example. This comment has generally no function, but is shown by SSH clients when performing a key authentication, and can be used to understand the entry better. It can be set or omitted in `dietpi.txt` for the users convenience.

    `ssh-keygen` asks for an optional passphrase and file path, where we suggest to use the default `~/.ssh/id_ed25519`, where the client will be able to use it OOTB. The file `id_ed25519.pub` holds the public key to be used within `/boot/dietpi.txt`. See the comments in `/boot/dietpi.txt` and [`man ssh-keygen`](https://manpages.debian.org/ssh-keygen) for further details.

    `dropbearkey` prints the public key portion to the console instead. The command can also be extended with the option `-C <key comment>`. See [`man dropbearkey`](https://manpages.debian.org/dropbearkey) for further details.

=== "Windows SSH client"

    On Windows, [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) and [KiTTY](https://www.9bis.net/kitty/) are recommended SSH clients.

=== "SFTP/SCP access"

    Dropbear does not have an SFTP server built in, which is required for `sftp`, `sshfs`, modern `scp` and clients like WinSCP or FileZilla in SFTP mode. To enable SFTP access, select **Dropbear + SFTP** in the **SSH Server** menu of `dietpi-software`, which additionally installs the [OpenSSH SFTP Server](file_servers.md#openssh-sftp-server).

***

Website: <https://matt.ucc.asn.au/dropbear/dropbear.html>  
Wikipedia: <https://wikipedia.org/wiki/Dropbear_(software)>

## OpenSSH

OpenSSH offers a feature rich SSH server with SFTP/SCP support.  
Remark: You can swap or change your SSH server at any time using *DietPi-Software*.

![OpenSSH logo](../assets/images/dietpi-software-sshserver-openssh.gif){: width="300" height="99" loading="lazy"}

=== "Access to the SSH server"

    The SSH server can be connected directly from Unix with the `ssh` command line program or other SSH client programs:

    - Address = Your IP address (e.g.: *192.168.0.100*)
    - Username = `root`
    - Password = `dietpi`
    - Port = *22*

=== "Restrict root logins"

    Root logins via Dropbear can be restricted from first boot on with the `SOFTWARE_DISABLE_SSH_PASSWORD_LOGINS` setting in the `dietpi.txt` file. Valid options are:

    - `0` : Allow password logins for all users, including root (default case)
    - `root` : Disable password login for root user only
    - `1` : Disable password logins for all users (assure that you have a valid SSH key applied!)

    The options will lead in changes of the file `/etc/ssh/sshd_config` (values `PubkeyAuthentication`, `PasswordAuthentication` and `PermitRootLogin`) and can be set by the configuration option `SOFTWARE_DISABLE_SSH_PASSWORD_LOGINS` in the file `/boot/dietpi.txt` to be examined during the initial first boot sequence.

    Later on (after the first installation run has completed), these options can be changed by the command
    
    ```sh
    /boot/dietpi/func/dietpi-set_software disable_ssh_password_logins <option>
    ```
    
    If `<option>` is skipped/empty, the one from `/boot/dietpi.txt` will be reapplied to `/etc/default/dropbear`.

=== "Public Key Authentication"

    Public **SSH authentication keys** for the users `root` and `dietpi` can be added from first boot on with the `AUTO_SETUP_SSH_PUBKEY` setting in the `dietpi.txt` file. The first boot procedure apply them to `~/.ssh/authorized_keys` of both users, before the SSH server starts and before the network is set up.  
    If **multiple keys** are used in `dietpi.txt`, each key will be added to both users root and dietpi. Multiple keys can be relevant in case multiple SSH clients which each have their on key pair(s) are used.

    A key pair can be generated with most SSH clients, e.g. with **OpenSSH** or **Dropbear** from the console (`dropbearkey` is only available if Dropbear is selected as the SSH server option):

    ```sh
    # OpenSSH client:
    ssh-keygen -t ed25519
    # Dropbear client:
    dropbearkey -t ed25519 -f ~/.ssh/id_dropbear
    ``` 

    An example output or `~/.ssh/id_ed25519.pub` content (for the `AUTO_SETUP_SSH_PUBKEY` setting in `dietpi.txt`) could be

    ```
    ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAcoZfa+8uivetL4FTstsMl1MsnkjM1ssYW9wQh77xaS root@dietpi
    ```

    Other key types are supported, but we suggest Ed25519, a modern scheme which provides best security with a small key size.  
    The commands generate a public key with an additional **key comment** at the end of the generated line, `root@dietpi` in the above example. This comment has generally no function, but is shown by SSH clients when performing a key authentication, and can be used to understand the entry better. It can be set or omitted in `dietpi.txt` for the users convenience.

    `ssh-keygen` asks for an optional passphrase and file path, where we suggest to use the default `~/.ssh/id_ed25519`, where the client will be able to use it OOTB. The file `id_ed25519.pub` holds the public key to be used within `/boot/dietpi.txt`. See the comments in `/boot/dietpi.txt` and [`man ssh-keygen`](https://manpages.debian.org/ssh-keygen) for further details.

    `dropbearkey` prints the public key portion to the console instead. The command can also be extended with the option `-C <key comment>`. See [`man dropbearkey`](https://manpages.debian.org/dropbearkey) for further details.

=== "Windows SSH client"

    On Windows, [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) and [KiTTY](https://www.9bis.net/kitty/) are recommended SSH clients.

=== "SFTP/SCP access"

    SFTP access is available out of the box: The [OpenSSH SFTP Server](file_servers.md#openssh-sftp-server) is a dependency of the OpenSSH server, hence it is always installed along with it. `sftp`, `scp`, `sshfs` and clients like WinSCP or FileZilla in SFTP mode can connect with the SSH login credentials, without any further setup.

=== "SFTP chroot"

    The OpenSSH server can restrict a user to SFTP and lock it into a directory, e.g. for a public upload server. The user then has no shell access, cannot use port forwarding, and does not see any files outside of this directory. This is not possible with Dropbear.

    The directory to lock the user into, as well as all its parent directories, must be owned by `root` and must not be writable by group or others. Hence, it cannot be placed below `/mnt/dietpi_userdata`. A subdirectory inside is created for the user to write into.

    Create the user `upload` without shell, with `/files` as start directory, and set a password:

    ```sh
    useradd -M -d /files -s /usr/sbin/nologin upload
    passwd upload
    ```

    Create the directories:

    ```sh
    mkdir -p /mnt/sftp/upload/files
    chmod 755 /mnt/sftp /mnt/sftp/upload
    chown upload:upload /mnt/sftp/upload/files
    ```

    Create the file `/etc/ssh/sshd_config.d/sftp-jail.conf` with the following content:

    ```
    Match User upload
        ChrootDirectory /mnt/sftp/%u
        ForceCommand internal-sftp
        AllowTcpForwarding no
        X11Forwarding no
        PermitTTY no
    ```

    Check the configuration and apply it:

    ```sh
    sshd -t
    systemctl reload ssh
    ```

    The user `upload` can now connect via SFTP, SCP or SSHFS. It starts in `/files`, can write files there, but cannot leave `/mnt/sftp/upload`, which it sees as `/`. An SSH login is refused with `This service allows sftp connections only.` Other users are not affected.

    To allow SSH key authentication for this user, add `AuthorizedKeysFile /etc/ssh/authorized_keys/%u` to the `Match` block, and store its public key in `/etc/ssh/authorized_keys/upload`.

=== "Windows SFTP/SCP client"

    WinSCP will allow you to transfer files and folders on your DietPi device ([WinSCP downloads page](https://winscp.net/eng/download.php)).

***

Website: <https://www.openssh.com>  
Wikipedia: <https://wikipedia.org/wiki/OpenSSH>

[Return to the **Optimised Software list**](../software.md)
