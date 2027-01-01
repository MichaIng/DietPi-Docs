---
title: How to install DietPi
description: Easy to follow tutorial to install & initially configure DietPi
---

# How to install DietPi

The installation of DietPi consists of few steps:

- Provide an installation media (e.g. SD card for single board computer or USB stick for PC)
- Get the DietPi image (and put it on the installation media)
- Boot up the DietPi device and go through one time installation steps

Following these steps you will be able to initially setup DietPi and install additional software packages you would like to use, using [dietpi-software](dietpi_tools/software_installation.md#dietpi-software){: class="nospellcheck"}.

Select the following tabs for the installation description of your target.

=== "Raspberry Pi and other SBCs"

    ## Introduction

    Single board computers (SBCs) based on the well known Raspberry PI ARM based architecture gained more and more friends in the last years. The low cost in combination with the power and hardware flexibility makes these SBCs optimal for embedded systems, like e.g. home automation or cloud applications.

    ![Raspberry Pi 1 Model B photo](assets/images/raspberry-pi-1b.jpg "Raspberry Pi 1 Model B"){: width="400" height="200" loading="lazy"}

    ## Prerequisites

    To follow this tutorial, you will need the next hardware list:

    - A Raspberry Pi, Odroid or other SBC - open [the list of all supported SBC](hardware.md)
    - An SD card, USB flash drive or eMMC of at least 4 GiB size, and a way to write it
    - Optional: Ethernet (network) cable

    _Note_: Following this guide you could run the installation directly from a console via keyboard and screen, via SSH client or serial console.

    ## 1. Download and optionally extract the DietPi disk image

    Open [dietpi.com](https://dietpi.com/#download){: class="nospellcheck"}, select your SBC and click on **Download**. The disk image will be downloaded locally.

    _Example:_
    ![DietPi for Raspberry Pi download page](assets/images/DietPi-RaspberryPi-image.jpg "DietPi for Raspberry Pi download page"){: width="1186" height="561" loading="lazy"}

    The downloaded file is compressed (`.xz` file extension). Many flash tools (e.g. [balenaEtcher](https://etcher.balena.io/), [Rufus](https://rufus.ie/), [Raspberry Pi Imager](https://www.raspberrypi.com/software/)) can directly use this file format.  
    Otherwise an appropriate extraction tool has to be installed (e.g. [7zip for Windows](https://www.7-zip.org/), [The Unarchiver (Macintosh)](https://theunarchiver.com/), [`xz-utils`](https://tukaani.org/xz/) (Linux)) to extract the `.img` file. They are free of charge and have been tested to decompress the image correctly (see below for extract instructions).

    ??? hint "Extracting DietPi images (for flash tools not supporting the `.xz` file format)"
        
        1. Install the extraction tool (e.g. [7zip for Windows](https://www.7-zip.org/), [The Unarchiver (Macintosh)](https://theunarchiver.com/), [`xz-utils`](https://tukaani.org/xz/) (Linux)
        1. Extract the downloaded `.xz` formatted file. This will generate the image file (file format`.img`).

        [//]: # (Include hint how to extract .xz files with xz-utils)
        --8<---------- "snippet-includes/Extract-with-xz-utils_hintblock.md"

    ??? hint "Raspberry Pi: Using the _Raspberry Pi Imager_ tool to download and flash the image in one step"

        The _Raspberry Pi Imager_ (`rpi-imager`, download e.g. [Windows or MacOS installer here #1](https://www.raspberrypi.com/software/) resp. [Debian `.deb` file here #2](https://github.com/raspberrypi/rpi-imager/releases)) contains an option to download and flash images for the Raspberry Pi family quite easily:  
        In the step when the Raspberry Pi Imager asks for the OS version ("Choose operating system"), the "Other general-purpose OS" option is selected:

        ![Raspberry Pi Imager OS selection](assets/images/DietPi-rpi-imager-install-01.png "Raspberry Pi Imager OS selection"){: width="795" height="529" loading="lazy"}

        In the next step, "DietPi" is selected, afterwards the DietPi image version has to be chosen:

        ![Raspberry Pi Imager DietPi image selection](assets/images/DietPi-rpi-imager-install-02.png "Raspberry Pi Imager DietPi image selection"){: width="795" height="529" loading="lazy"}

        If previously a Raspberry Pi hardware was selected (e.g. Raspberry Pi 5), invalid image versions are filtered and not listed.  
        Then the rest of the wizard can be executed and at least the SD card is flashed.

        Remark: In Debian systems it might be necessary to install the OpenGL lib via `apt install libopengl0` when a corresponding message about a missing `libOpenGL.so` library occurs.

    ## 2. Flash the DietPi image

    At first, download and install [balenaEtcher](https://etcher.balena.io/). This application flashes OS images to SD cards and USB drives, safely and easily on Windows, macOS, Linux.  

    !!! note "On Windows you may also use [Rufus](https://rufus.ie/) to flash the image."
        Click on the **Install on native PC** tab above to see an example of using Rufus. In case of SBC images, all options are greyed out, which is correct, so after selecting the image and the target drive, you only need to hit **START**.

    Start balenaEtcher and make sure you have your drive or SD card inserted into your computer. Locate and select the DietPi image (`.xz` resp. `.img`).

    ![DietPi-Etcher-install-01](assets/images/DietPi-Etcher-install-01.jpg "Balena Etcher file selection"){: width="795" height="529" loading="lazy"}

    Next, ensure that the selected device is the correct one.

    !!! warning "All data on the drive will be erased!"
        The flash procedure will wipe the drive clean, so if you choose the wrong one, you may risk losing data.


    ![DietPi-Etcher-install-02](assets/images/DietPi-Etcher-install-02.jpg "Balena Etcher target selection"){: width="796" height="478" loading="lazy"}

    Once you have confirmed all the details are correct, proceed to flash the SD card. This process may take a while.

    ![DietPi-Etcher-install-03](assets/images/DietPi-Etcher-install-03.jpg "Balena Etcher flash dialog"){: width="796" height="478" loading="lazy"}

    ??? info "Click here if you want to use a WiFi connection"
        To setup the WiFi, open the SD card folder, and update next two files using a text editor of your choice:

        1.  Open the file named `dietpi.txt`. Find `AUTO_SETUP_NET_WIFI_ENABLED` and set to value 1.
        2.  Open the file `dietpi-wifi.txt` and set `aWIFI_SSID[0]` to the name of your WiFi network.
        3.  In the same file `dietpi-wifi.txt`, set `aWIFI_KEY[0]` to the password of your WiFi network.
        4.  Save and close the files

    ## 3. Prepare the first boot

    Remove the drive resp. SD card from the PC and insert it into your SBC device, preparing to boot for the first time.  
    Power on the SBC to login and execute the first boot procedure.  

    ??? info "Option: Automatic base installation at first boot (running an _unattended base installation_)"

        DietPi offers the option for an automatic first boot installation. See section ["How to do an automatic base installation at first boot"](usage.md#how-to-do-an-automatic-base-installation-at-first-boot-dietpi-automation) for details.

    ???+ hint "Initial boot duration"
        Due to an automated resize of the root filesystem and basic setup steps, this initial boot takes a longer time than further system booting sequences. It may last up to a couple of minutes, depending on the system drive and hardware.

=== "VirtualBox"

    <h2>Introduction</h2>

    Virtual machine images are great for those occasions where you want to set up a DietPi system very quickly and test things. Also it may be used as a Debian based Linux system with a small footprint for development purposes, e.g. with the X11 window system. The small footprint makes it optimally usable on PCs without a huge built in RAM. Also several VMs may be run for different applications.

    One big advantage of such a VM is that it needs only a couple of minutes coming to a running DietPi system.

    One of the options of a virtual machine is [__Oracle VirtualBox__](https://www.oracle.com/virtualization/virtualbox/).

    ![DietPi-VirtualBox-program](assets/images/dietpi-VirtualBox-program.png "VirtualBox main menu"){: width="1593" height="814" loading="lazy"}

    <h2>Prerequisites</h2>

    As a starting point you need a **PC with a running VirtualBox software** on which the DietPi system will run.  
    On this PC a free harddisk space of about

    - 1.2 GiB for a minimal running system
    - 5 - 10 GiB for a typical running system with X11

    is needed. A recommended size is at least a free space of 10 GiB.

    ??? important "Installation of VirtualBox with VirtualBox extension pack ("Guest additions")"
        If you plan to install the VirtualBox extension pack, some things have to be taken into account to achieve a working time synchronization. In general:

        - The VirtualBox expansion pack contains an own time sync functionality, which can keep the VM system time in sync with the host system time.
          The time sync mode in `dietpi-config` should hence be switched to **Custom** to avoid conflicts or timeouts during the boot process.
        - VirtualBox without the extension pack requires a network time sync solution, e.g. one of the `dietpi-config` configurable time sync modes (which are based on `systemd-timesyncd`).

        The needed additional installation steps (use of the extension pack) are described here (installation steps on the host system) and below (installation steps within the DietPi guest system).  
        The installation on the host system contains the base VirtualBox installation and the installation of the extension pack. The VirtualBox host installation is described in the case of a Linux based host system (the description assumes a root user, otherwise add `sudo` appropriate).

        1. Installation of VirtualBox on a Linux host system  
           Following is the description of a manual installation (you need to change this depending on the actual VirtualBox release):

             ```sh
             mkdir ~/Downloads
             cd ~/Downloads
             curl -LO 'https://download.virtualbox.org/virtualbox/7.2.18/virtualbox-7.2_7.2.18-175117~Debian~trixie_amd64.deb'
             apt install ./virtualbox-7.2_7.2.18-175117~Debian~trixie_amd64.deb
             ```

        2. Installation of the VirtualBox extension pack on a Linux host system  
           Following is the description of a manual installation (you need to change this depending on the actual VirtualBox release):

             ```sh
             cd ~/Downloads
             curl -LO 'https://download.virtualbox.org/virtualbox/7.2.18/Oracle_VirtualBox_Extension_Pack-7.2.18.vbox-extpack'
             VBoxManage extpack install Oracle_VirtualBox_Extension_Pack-7.2.18.vbox-extpack
             ```

        After these two steps the host installation of the VirtualBox extension pack is completed. Further installation steps on the guest system are described below.

    <h2>1. Download and extract the DietPi disk image</h2>

    Open [dietpi.com](https://dietpi.com/#download){: class="nospellcheck"}, select `PC/VM`, then `VirtualBox`. Download the **OVA appliance** file locally.

    ![DietPi-VirtualBox-download-image](assets/images/dietpi-VirtualBox-Download.png "VirtualBox image download dialog"){: width="1152" height="733" loading="lazy"}

    The downloaded file is `xz`-compressed and contains the .ova file for VirtualBox, so you will need to have installed either [7zip for Windows](https://www.7-zip.org/) or [The Unarchiver (Macintosh)](https://theunarchiver.com/) or [`xz-utils`](https://tukaani.org/xz/) (Linux) to extract it. They are free of charge and have been tested to decompress the image correctly.

    [//]: # (Include hint how to extract .xz files with xz-utils)
    --8<---------- "snippet-includes/Extract-with-xz-utils_hintblock.md"

    <h2>2. Import of the .ova file in VirtualBox</h2>

    As next, the .ova file is imported into VirtualBox.  
    Therefore, the VirtualBox virtual machine has to be instantiated by importing the .ova file (via \File\Import Appliance):

    ![VirtualBox appliance import screenshot](assets/images/dietpi-VirtualBox-import1.png "VirtualBox appliance import dialog"){: width="483" height="308" loading="lazy"}

    In the following dialog the user has to choose the `.ova` file which shall be imported.

    ![VirtualBox appliance import selection screenshot](assets/images/dietpi-VirtualBox-import2.png "VirtualBox appliance import"){: width="971" height="775" loading="lazy"}

    Keep the settings in the next dialog and klick “Import”.

    After the importing has finished the DietPi VirtualBox virtual machine is present:

    ![VirtualBox virtual machine list screenshot](assets/images/dietpi-VirtualBox-VB-Machine.png "VirtualBox virtual machine list"){: width="245" height="55" loading="lazy"}

    <h2>3. First boot of the new VirtualBox image</h2>

    Press the start button (green arrow) to 'boot up' your system based on the DietPi image.

    ??? attention "You must disable IPv6 when the host uses WiFi"
        When your host uses WiFi to connect to the Internet, and the VM network is attached in bridged mode (default for DietPi appliances), IPv6 routes to the Internet from within the VM will fail, e.g. reported [here](https://community.broadcom.com/vmware-cloud-foundation/communities/community-home/digestviewer/viewthread?MessageKey=d24d5de6-3973-45e8-b38f-5b4e9d2860cd)).  
        As a result, the IPv6 connection test on very first boot/login of the VM fails. the error dialogue offers the option to disable IPv6, which is the correct way to overcome the issue.

    ??? important "Installation steps within the DietPi guest system when using the VirtualBox extension pack"
        If you use the VirtualBox extension pack, after the DietPi base installation (done during the very first boot of the DietPi system), further installation steps within the DietPi guest system have to be done to achieve a working time synchronization. In general you have to use the following **Time sync mode** options set via the `dietpi-config` command (in the **Advanced Options**):

        - VirtualBox without extension pack: The time synchronisation has to use options 1..4 ("Boot only", "Boot + Daily", "Boot + Hourly", "Daemon + Drift"). No further installation steps are necessary.
        - VirtualBox with extension pack: The time synchronisation must use option 0 ("Custom"). Further installation steps are necessary, see below.

            ![DietPi-Config time synchronization](assets/images/dietpi-config-timesync.png "DietPi-Config time synchronisation dialog"){: width="600" height="328" loading="lazy"}

        Additional installation steps in case of the use of the extension pack (the description assumes a root user, otherwise add `sudo` appropriate):

        1. Check whether an optical disk with the VirtualBox extensions (`.iso`) is present:

            ```sh
            lsblk
            ```

            If you do not see a `/dev/sr0` optical drive, you need to add this in the virtual machine settings (in the shutdown state of the VM) `\Machine->Settings->Storage`: Add an optical storage which is linked to the guest additions (`.iso`).

        2. Install the kernel headers and the extension pack:

            ```sh
            apt -y install build-essential dkms linux-headers-amd64
            mkdir /root/mnt
            mount /dev/sr0 /root/mnt
            cd /root/mnt
            ./VBoxLinuxAdditions.run
            ```

            If you see an error message ***"VirtualBox Guest Additions: Kernel headers not found for target kernel"*** then the kernel headers are not installed properly (execute `apt -y install linux-headers-amd64` and afterwards try `./VBoxLinuxAdditions.run` again).

        3. Reboot and check service  
           Check a running VirtualBox extension pack service with

             ```sh
             systemctl status vboxadd-service
             ```

             The `vboxadd-service` should be in state *active*.

        4. Settings in the host system  
            To assure that the guest VM syncs the time with the host at boot and when restoring from saved state, run the following three commands on the **host system** (not the DietPi guest system):

            ```sh
            VBoxManage guestproperty set "<vm_name>" --timesync-set-start
            VBoxManage guestproperty set "<vm_name>" --timesync-set-on-restore 1
            VBoxManage guestproperty set "<vm_name>" "/VirtualBox/GuestAdd/VBoxService/--timesync-set-threshold" 10000
            ```

            Replace `<vm_name>` with the name of your virtual machine, shown in the VM VirtualBox Manager UI, e.g. `DietPi_VirtualBox-x86_64-Trixie` if you import the VM without changing its name.

        With all these setup steps the time synchronization with the usage of the extension pack should work. Sometimes it needs a couple of minutes until the time is synchronized, so be somehow patient.

=== "VMware Player / Fusion"

    <h2>Introduction</h2>

    Virtual machine images are great for those occasions where you want to set up a DietPi system very quickly and test things. Also it may be used as a Debian based Linux system with a small footprint for development purposes, e.g. with the X11 window system. The small footprint makes it optimally usable on PCs without a huge built in RAM. Also several VMs may be run for different applications.

    One big advantage of such a VM is that it needs only a couple of minutes coming to a running DietPi system.

    One of the options of a virtual machine is [__VMware Workstation Player__](https://www.vmware.com/products/workstation-player.html) resp. [__VMware Fusion__](https://www.vmware.com/products/fusion.html) (macOS).

    ![VMware Player GUI](assets/images/dietpi-VMware-program.png "VMware Player main menu"){: width="769" height="588" loading="lazy"}

    !!! info "Tested with Windows 10"
        This description relates to VMware Workstation 16 Player on a Microsoft Windows system.  
        ***VMware Workstation Pro*** as well as ***VMware Fusion for MAC*** were not tested but should work also.

    <h2>Prerequisites</h2>

    As a starting point you need a **PC with a running VMware Workstation Player software** on which the DietPi system will run.  
    On this PC a free harddisk space of about

    - 3 GiB for a minimal running system (1.5 GiB in switched off state)
    - 5 - 10 GiB for a typical running system with X11

    is needed. A recommended size is at least a free space of 10 GiB.

    <h2>1. Download and extract the DietPi disk image</h2>

    Open [dietpi.com](https://dietpi.com/#download){: class="nospellcheck"}, select `PC/VM`, then `VMware/ESXi`. Download the **VMX appliance** file locally.
    
    The downloaded file is `xz`-compressed and contains the `.vmx` and `.vmdk` file for VMware, so you will need to have installed either [7zip for Windows](https://www.7-zip.org/) or [The Unarchiver (Macintosh)](https://theunarchiver.com/) or [`xz-utils`](https://tukaani.org/xz/) (Linux) to extract it. They are free of charge and have been tested to decompress the image correctly.

    [//]: # (Include hint how to extract .xz files with xz-utils)
    --8<---------- "snippet-includes/Extract-with-xz-utils_hintblock.md"

    The archive contains two files: `.vmx` and `.vmdk` which have to be copied to a VMware machine folder (The folder can be located anywhere on the PCs harddisk).

    <h2>2. Add the files in VMware</h2>

    As next, the VMware virtual machine is setup by just opening the `.vmx` file (via ***Open a Virtual Machine***):

    ![VMware file open screenshot](assets/images/dietpi-VMware-import1.png "VMware VM open dialog"){: width="715" height="585" loading="lazy"}

    In the following dialog the user has to navigate to the directory where the `.vmx` and `.vmdk` files were stored. Choose the `.vmx` file to open.  
    After this the DietPi VMware virtual machine is present and can be started:

    ![VMware virtual machine list screenshot](assets/images/dietpi-VMware-VM-Machine.png "VMware virtual machine list"){: width="714" height="588" loading="lazy"}

    <h2>3. First boot of the new VMware image</h2>

    Press the ***Play virtual machine*** (green arrow) to 'boot up' your system based on the DietPi image. Possibly you have to acknowledge in an appearing dialog "I Copied it" and go on.
    If you want to use a WiFi connection you have to change the network settings matching your environment (files `\boot\dietpi.txt` and `\boot\dietpi-wifi.txt`).

    ??? attention "You must disable IPv6 when the host uses WiFi"
        When your host uses WiFi to connect to the Internet, and the VM network is attached in bridged mode (default for DietPi appliances), IPv6 routes to the Internet from within the VM will fail, e.g. reported [here](https://community.broadcom.com/vmware-cloud-foundation/communities/community-home/digestviewer/viewthread?MessageKey=d24d5de6-3973-45e8-b38f-5b4e9d2860cd)).  
        As a result, the IPv6 connection test on very first boot/login of the VM fails. the error dialogue offers the option to disable IPv6, which is the correct way to overcome the issue.

    <h2>Additional information</h2>

    For information about running DietPi in an VMware ESXi environment, you can read this article: [Running the DietPi VMware image on ESXi 6.7](https://ccie.tv/running-dietpi-vmware-image-on-esxi-6-7).

=== "VMware ESXi"

    <h2>Introduction</h2>

    Virtual machine images are great for those occasions where you want to set up a DietPi system very quickly and test things. Also it may be used as a Debian based Linux system with a small footprint for development purposes, e.g. with the X11 window system. The small footprint makes it optimally usable on PCs without a huge built in RAM. Also several VMs may be run for different applications.

    One big advantage of such a VM is that it needs only a couple of minutes coming to a running DietPi system.

    One of the options of a virtual machine appliance server is the freely available [__VMware vSphere Hypervisor__](https://www.vmware.com/products/vsphere-hypervisor.html) which contains the [VMware ESXi Hypervisor](https://www.vmware.com/products/esxi-and-esx.html).

    ![VMware vSphere Hypervisor program](assets/images/VMwareESXi_02.jpg "VMware vSphere Hypervisor main menu"){: width="1918" height="1010" loading="lazy"}

    <h2>Prerequisites</h2>

    As a starting point you need a **PC with a running VMware ESXi Hypervisor software** on which the DietPi system will run.

    <h2>1. Download and extract the DietPi appliance image</h2>

    Open [dietpi.com](https://dietpi.com/#download){: class="nospellcheck"}, select `PC/VM`, then `VMware/ESXi`. Download the **OVA appliance** file locally.

    The downloaded file is `xz`-compressed and contains the .ova file for the ESXi server, so you will need to have installed either [7zip for Windows](https://www.7-zip.org/) or [The Unarchiver (Macintosh)](https://theunarchiver.com/) or [`xz-utils`](https://tukaani.org/xz/) (Linux) to extract it. They are free of charge and have been tested to decompress the image correctly.

    [//]: # (Include hint how to extract .xz files with xz-utils)
    --8<---------- "snippet-includes/Extract-with-xz-utils_hintblock.md"

    The resulting `DietPi_ESXi-x86_64-Trixie.ova` has to be uploaded to the ESXi server.

    <h2>2. Create the Virtual Machine</h2>

    The first step is to select the Virtual Machine management tab on the left to create the DietPi VM:

    ![vSphere VM management screenshot 1](assets/images/VMwareESXi_03.jpg "VMware vSphere VM creation dialog"){: width="1178" height="275" loading="lazy"}

    As next, enter the following in the VM creation dialog:

    1. Tab **Select creation type**: Choose *Deploy a virtual machine from an OVF or OVA file*. Then click **Next**.
    1. Tab **Select OVF and VMDK files**: Enter the name of your VM and drop or select the decompressed `.ova` file. Then click **Next**.

        ![DietPi VM creation screenshot](assets/images/VMwareESXi_04.jpg "VMware vSphere VM import dialog"){: width="942" height="556" loading="lazy"}

    1. Tab **Select storage**: Choose the location where the VM shall reside. Then click **Next**.
    1. Tab **Deployment options**: Set options according to your preferences and click **Next**.
    1. Tab **Ready to complete**: Check dialog and click **Finish**.

    <h2>3. First boot of the new VMware image</h2>

    Depending on your settings the VM automatically starts up and is shown in the VM management dialog. Otherwise click on the VM name.

    ![vSphere VM management screenshot 2](assets/images/VMwareESXi_05.jpg "VMware vSphere first boot"){: width="1669" height="859" loading="lazy"}

    You can open a console of your VM just by clicking on the small VM screen output to open a console window. Klick into the new console window to redirect your keyboard to this console.

    !!! info "Install VM tools"

        To install VM tools in your ESXi machine, it is an option to do it with the `open-vm-tools` via:

        ```sh
        apt install open-vm-tools
        ```

    Another article with DietPi install and setup instructions on vSphere has been published by `virtualizationhowto.com`: <https://www.virtualizationhowto.com/2023/09/dietpi-tiny-os-for-home-server-self-hosting/>

=== "Proxmox"

    <h2>Introduction</h2>

    Virtual machine images are great for those occasions where you want to set up a DietPi system very quickly and test things. Also it may be used as a Debian based Linux system with a small footprint for development purposes, e.g. with the X11 window system. The small footprint makes it optimally usable on PCs without a huge built in RAM. Also several VMs may be run for different applications.

    One big advantage of such a VM is that it needs only a couple of minutes coming to a running DietPi system.

    One of the options to run and manage virtual machines is [__Proxmox__](https://www.proxmox.com/).

    ![Proxmox web interface](assets/images/proxmox1.png "Proxmox main menu"){: width="800" height="439" loading="lazy"}

    <h2>Prerequisites</h2>

    Proxmox runs on any `x86_64` system. ISO images for the Virtual Environment server can be found here: <https://www.proxmox.com/de/downloads/category/iso-images-pve>  
    Aside of the Proxmox server's [system requirements](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#_system_requirements), a DietPi VM additionally requires:

    - 1.2 GiB RAM for a minimal DietPi system
    - 5 - 10 GiB RAM for a typical running system with X11

    <h2>1. Get the DietPi VM ISO image to the Proxmox system</h2>

    In this step, the `.iso` file is downloaded to be used as the boot image (CD/DVD) when starting the VM for the first time.

    1. Login to the Proxmox GUI  
        Therefore access the Proxmox web interface via HTTPS on TCP port **8006**:

        - URL: `https://<your.IP>:8006`
        - Username: `root`
        - Password: `<root user password you entered during Proxmox VE install>`

    1. Select the local storage where ISO files reside (ISO file repository)

        ![Proxmox ISO file storage](assets/images/Proxmox_ISO-Upload1.png "Proxmox ISO file storage"){: width="122" height="32" loading="lazy"}

    1. Click the button "Download from URL" and enter the necessary fields in the following dialog

        - Insert the URL of the ISO image to the dialog  
            (e.g. https://dietpi.com/downloads/images/DietPi_VM-x86_64-Trixie_Installer.iso)

        - Press the button "Query URL" to verify the URL

            ![Proxmox ISO file download dialog](assets/images/Proxmox_ISO-Upload2.png "Proxmox ISO file download dialog"){: width="472" height="133" loading="lazy"}

        - Optionally, check the SHA256 checksum  
            Therefore 
        
            - Activate the "Advanced" dialog option
            - Select SHA-256 as the "Hash algorithm"
            - Open or download the SHA checksum (e.g. https://dietpi.com/downloads/images/DietPi_VM-x86_64-Trixie_Installer.iso.sha256) and paste the checksum value from the file into the "Checksum" field

    1. Click **Download**  
        The file is downloaded and the checksum is verified.

        ![Proxmox ISO file download status dialog](assets/images/Proxmox_ISO-Upload3.png "Proxmox ISO file download progress dialog"){: width="987" height="611" loading="lazy"}

    After these steps, the file should appear in the ISO file repository.

    ![Proxmox ISO file repository](assets/images/Proxmox_ISO-Upload4.png "Proxmox ISO file repository dialog"){: width="466" height="135" loading="lazy"}

    <h2>2. Generate a new Proxmox VM</h2>

    1. In the Proxmox web interface, select the **Create VM** button at the top right corner. Choose a **Node** , a **VM ID** and a **Name**, then click **Next**.

        ![Proxmox VM creation](assets/images/proxmox2.png "Proxmox VM creation start dialog"){: width="722" height="314" loading="lazy"}

    1. Tab **OS**: Select the downloaded DietPi ISO file:

        ![Proxmox VM creation - usage of the ISO file](assets/images/Proxmox_VM-generation-ISO.png "Proxmox VM creation ISO file selection dialog"){: width="789" height="229" loading="lazy"}

        For the **Guest OS** assure that **Linux** and version "**6.x - 2.6 Kernel**" is selected.  
        Click **Next**.
    1. Tab **System**: As **Machine** you can select `q35`, but the older default will work as well. We recommend the para-virtualised **VirtIO SCSI** controller, which should be the default.  
        _**Important:** The check box `Qemu Agent` should to be activated._  
        Click **Next**.

        ??? info "Why to activate the `Qemu Agent` check box?"
            The QEMU Guest Agent (QGA) is a service that runs inside the virtual machine (VM) and enables better communication between the host (`Proxmox VE`) and the guest operating system:

            - **Accurate Guest Information**: QGA lets `Proxmox VE` fetch real-time IP addresses and guest details, providing a more seamless management experience.
            - **Consistent Backups**: Using the QGA commands `fs-freeze` and `fs-thaw` helps to ensure that the guest’s filesystem is in a consistent state before snapshots or backups are made, therefore reducing the risk of data corruption.
            - **Automated TRIM**: When moving or migrating VMs on thin-provisioned storage, QGA triggers TRIM commands to reclaim unused disk space, optimizing storage usage.
            
            The QEMU Guest Agent is installed automatically by DietPi during the initial first run setup, if the check box has been activated before the first startup of the VM.

    1. Tab **Disks**: Optionally, change the VM disk storage location ("Storage"), optionally adjust the disk size ("Disk size (GiB)").  
        _**Important:** A disk size of at least 8 GB is required._  
        Click **Next**.

        [//]: # (With less than 8 GB, Clonezilla can run into errors.)
    1. Tab **CPU**: Adjust CPU details as required, we recommend to use the default `x86-64-v2-AES` type.  
        Click **Next**.
    1. Tab **Memory**: While DietPi runs with less, depending on the software you want to install and run within the VM, we recommend at least 1024 MiB memory size, 2048 MiB allows the DietPi system to setup itself without a swap file by default.  
        _**Important:** During the first run (i.e. during the Clonezilla based installation) a memory size of at least **1024 MB** is required. Afterwards this might be reduced depending on the target VM memory size._  
        Click **Next**.

        ??? info "Dynamic memory allocation via ballooning device"
            The [ballooning device](https://wikipedia.org/wiki/Memory_ballooning) allows Proxmox to dynamically allocate memory from the host system based on actual memory usage within the VM. I.e. you are able to run VMs with a higher overall memory size than the host system has, as long as all VMs do not fully use their memory at the same time.

    1. Tab **Network**: Using a network bridge allows the VM to show up as dedicated system in your LAN, which simplifies SSH and network application access. We recommend to use the default para-virtualised **VirtIO** adapter model.  
        Click **Next**.
    1. Tab **Confirm**: Start the VM creation by clicking **Finish**.

    <h2>3. Execute the Clonezilla based DietPi installation</h2>

    The VM can now be started, select it via left side navigation of the Proxmox web interface, then the **Start** button at the top right side, finally the **Console** button to watch and execute the DietPi installation (Clonezilla based installation procedure). The Clonezilla setup finishes its procedure by shutting down the VM.  
    Then the CD/DVD drive of the VM can be removed via the "Hardware" option dialog of the created VM. After this, the VM can be restarted again, so that the DietPi first run installation procedure is executed.  
    This first run setup can be monitored by clicking the "Console" button to watch and finish the DietPi first run setup. 
    Alternatively the VM can be connected via SSH, after giving it some time to finish initial setup steps (typically obtaining its IP from the router).

    ![Proxmox VM starting](assets/images/proxmox3.png "Proxmox VM start output"){: width="1024" height="590" loading="lazy"}

    ??? info "Comfortably control the DietPi VM from the Proxmox GUI"
        In Proxmox there is the option to start/stop VMs resp. Container via 
        
        - the mouse context menu on the VM in the tree view 

            ![Proxmox DietPi VM context menu](assets/images/Proxmox_VM-context-menu.png){: width="120" height="200" loading="lazy"}

        - the pull down menu "bulk actions" which appears, when the Proxmox node in the tree is selected

            ![Proxmox node pull down menu](assets/images/Proxmox_ServerNode-pulldown-menu.png){: width="400" height="90" loading="lazy"}

    <h2>Alternative: Import virtual disk image via console</h2>

    An alternative installation method is to import a virtual disk image (QCOW2 format) directly into a newly generated VM. This skips the additional installation process when using the ISO image, but requires some manual commands on the Proxmox OS console. To simplify the process, there is a script from [`Darren Bennett`](https://github.com/dazeb) which allows to enter the essential parameters via terminal UI and creates the VM and volume for you. See <https://github.com/dazeb/proxmox-dietpi-installer> for details.

    The script can be executed with this command from the Proxmox OS console:

    ```sh
    bash <(curl -sSfL https://raw.githubusercontent.com/dazeb/proxmox-dietpi-installer/main/dietpi-install.sh)
    ```

    ??? info "Click here if you want to do the VM creation and image import manually"

        <h2>1. Generate a new Proxmox VM</h2>

        1. Access the Proxmox web interface via HTTPS on TCP port **8006**:
            - URL: `https://<your.IP>:8006`
            - Username: `root`
            - Password: `<root user password you entered during Proxmox VE install>`
        1. Tab **General**: Select the **Create VM** button at the top right corner. Choose a **Node** , a **VM ID** and a **Name**, then click **Next**.

            ![Proxmox VM creation](assets/images/proxmox2.png "Proxmox VM creation start dialog"){: width="722" height="314" loading="lazy"}

            Remember the VM ID, you need it later.

        1. Tab **OS**: Select "**Do not use any media** ", for the **Guest OS** assure that **Linux** and version "**6.x - 2.6 Kernel**" is selected, then click **Next**.
        1. Tab **System**: As **Machine** you can select `q35`, but the older default will work as well. We recommend the para-virtualised **VirtIO SCSI** controller, which should be the default.  
            Click **Next**.
        1. Tab **Disks**: Delete the default `scsi0` disk with the trash bin button, then click **Next**.
        1. Tab **CPU**: Adjust CPU details as required, we recommend to use the default `x86-64-v2-AES` type.  
            Click **Next**.
        1. Tab **Memory**: While DietPi runs with less, depending on the software you want to install and run within the VM, we recommend at least 1024 MiB memory size, 2048 MiB allows the DietPi system to setup itself without a swap file by default.  
            Click **Next**.

            ??? info "Dynamic memory allocation via ballooning device"
                The [ballooning device](https://wikipedia.org/wiki/Memory_ballooning) allows Proxmox to dynamically allocate memory from the host system based on actual memory usage within the VM. I.e. you are able to run VMs with a higher overall memory size than the host system has, as long as all VMs do not fully use their memory at the same time.

        1. Tab **Network**: Using a network bridge allows the VM to show up as dedicated system in your LAN, which simplifies SSH and network application access. We recommend to use the default para-virtualised **VirtIO** adapter model.  
            Click **Next**.
        1. Tab **Confirm**: Start the VM creation by clicking **Finish**.

        <h2>2. Download and import the DietPi image</h2>

        !!! info "Transferring a disk image to Proxmox"
            A DietPi disk image can be transferred to the Proxmox server via e.g. USB flash drive or by uploading it as CD/DVD ISO image. Since the import needs to be done via console (accessible via web interface and SSH), we guide you through the path of downloading it directly on the Proxmox server.

        1. Select the Proxmox node, then click the **Shell** button at the top right corner. Alternatively connect via SSH to the Proxmox server, using the same login credentials you used for the Proxmox web interface.
        1. In the console window, enter the following commands to download the DietPi image, optionally check its integrity, import it as disk to your new VM (using the **VM ID** you chose during creation) and make it the boot drive.  
            _If not done yet, we recommend to upgrade all APT packages to the latest version._

            ```sh
            apt update
            apt full-upgrade
            curl -O https://dietpi.com/downloads/images/DietPi_VM-x86_64-Trixie.qcow2
            sha256sum -c <(curl -sSf 'https://dietpi.com/downloads/images/DietPi_VM-x86_64-Trixie.qcow2.sha256')
            ```

            Next, the disk image is imported.  
            **Note**: Replace `100` below with the **VM ID** entered during VM creation.

            ```sh
            ID=100
            qm importdisk "$ID" DDietPi_VM-x86_64-Trixie.qcow2 local-lvm
            qm set "$ID" --scsi0 "local-lvm:vm-$ID-disk-0"
            qm set "$ID" --boot order=scsi0
            ```

        The VM can now be started, select it via left side navigation of the Proxmox web interface, then the **Start** button at the top right side, finally the **Console** button to watch and finish the DietPi first run setup.  
        Alternatively you can connect to the VM via SSH, after giving it some time to finish initial setup steps and obtaining its IP with your router or IP scanner.

=== "Proxmox LXC"

    <h2>Introduction</h2>

    Next to a virtual machine, DietPi can run as an LXC container on Proxmox. A container shares the kernel of the Proxmox host, hence it starts within seconds, needs much less RAM and disk space than a VM and has no boot loader or virtual hardware to take care of. On the other hand it always runs the kernel of the host, so it is not the right choice if you need own kernel modules or drivers.

    The container is created by a script from the community project [Proxmox VE Helper-Scripts](https://community-scripts.org/scripts/dietpi){: class="nospellcheck"}. It sets up a Debian container and converts it into a DietPi system with the same installer which builds the official DietPi images.

    <h2>Prerequisites</h2>

    - A Proxmox host with version 8 or 9 and Internet access
    - A storage for container templates (usually `local`) and a storage for the container disk
    - By default the container gets 1 CPU core, 512 MiB RAM and a 4 GiB disk, which is sufficient for a minimal DietPi system. The resources can be changed in the advanced settings of the script or at any time in the Proxmox web interface.

    <h2>1. Run the helper script</h2>

    Select the Proxmox node in the left side navigation of the Proxmox web interface, then click the **Shell** button at the top right corner (alternatively connect to the Proxmox host via SSH). Enter the following command:

    ```sh
    bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/dietpi.sh)"
    ```

    The script asks whether the default settings or the advanced settings shall be used. The advanced settings allow to choose e.g. the container ID, the hostname, the resources, a static IP address instead of DHCP, a root password and an SSH public key for the `root` user. Afterwards the Debian container template is downloaded if not present yet and the container is created. Before it is converted into DietPi, the script asks to confirm that the DietPi installer is downloaded and run, like the helper scripts do for every external installer, and continues by itself after 60 seconds. The conversion takes a few minutes, at the end the script restarts the container for the DietPi first boot.

    ??? info "What the script configures"
        The script takes care of a few Proxmox specifics:

        - The network is managed by Proxmox: The network settings of the container (DHCP or static IP address) apply as they are set in the Proxmox web interface. Change them there and not via `dietpi-network` inside the container.
        - The hostname of the container is used as DietPi hostname.
        - An SSH public key given in the advanced settings is applied for the `root` user, so that a key based SSH login works right after the first run setup.
        - A root password given in the advanced settings becomes the DietPi global password, hence the password of the users `root` and `dietpi`. Without it, both users get the default password `dietpi`, which the login prompt of the container console shows until the first run setup has finished.
        - The container is unprivileged with nesting enabled, the defaults of the helper scripts.

    ??? info "Mounting NFS shares within the container (priviledged necessary)"
        In the case that an NFS mount shall be available within an LXC container, these actions are needed:

        - The NFS mount cannot be done via `dietpi-drive_manager`. The mount can be achieved by 
            - editing the container ressources (within the Proxmox UI) adding a mount point there
            - editing the container configuration file. Therefore open a Proxmox console session and find the container configuration file (`/etc/pve/lxc/<container_id>.conf`, e.g. `101.conf`). Add a line with the mount point like e.g.  
            `mp0: /mnt/pve/proxmox-dir/,mp=/mnt/nfs-mount`
        - The container needs to be priviledged. Otherwise an NFS mount is not possible and leads to an error message (e.g. "mount.nfs: mount(2): Operation not permitted").  
          Hint: Switching an unpriviledged container to a priviledged one can be achieved by backing up the unpriviledged container and then restore it. In the restore dialog the priviledge level can be set to priviledged.

        The above example `mp0: /mnt/pve/proxmox-dir/,mp=/mnt/nfs-mount` mounts a directory <proxmox-dir> (which also might be an NFS mount) available within the LXC container at location `/mnt/nfs-mount`.


    ??? info "Examining LXC container boot problems"
        In some cases the LXC container boots up a long time (or services within the container take a long tome to startup). If this occurs, this can be investigated via 
        
        ```sh
        systemd-analyze blame
        ```
        
        This lists systemd services with their startup duration. There were cases where e.g. networking services took longer than 2 minutes to startup (-> timeout problem).  
        It might help if these problematic services are disabled via `systemctl disable <service_name>` to prevent these services to be started. 

    <h2>2. Go through the first run setup</h2>

    When the script has finished, the container has already been restarted. Select it in the left side navigation of the Proxmox web interface and click the **Console** button and log in as `root` with the password `dietpi` or the one chosen in the advanced settings. The DietPi first run setup then starts, as described in the [First logon](#4-first-logon-on-dietpi) section below.  
    Alternatively you can connect to the container via SSH with the user `root` and the password `dietpi` (or the chosen one), or with the SSH key given in the advanced settings.

    !!! info "Automated first run setup"
        Like on every DietPi image, the first run setup can be automated via the file `/boot/dietpi.txt` inside the container. As the first run setup starts with the first login, edit the file before logging in for the first time, e.g. from the Proxmox host shell with `pct exec <ID> -- nano /boot/dietpi.txt`. The hostname and the network are set by the script itself. See [DietPi-Automation](usage.md#how-to-do-an-automatic-base-installation-at-first-boot-dietpi-automation) for details.

    Later updates are done like on any other DietPi system via `dietpi-update`. The `update` command of the helper scripts does the same.

=== "Parallels"

    <h2>Introduction</h2>

    Virtual machine images are great for those occasions where you want to set up a DietPi system very quickly and test things. Also it may be used as a Debian based Linux system with a small footprint for development purposes, e.g. with the X11 window system. The small footprint makes it optimally usable on PCs without a huge built in RAM. Also several VMs may be run for different applications.

    One big advantage of such a VM is that it needs only a couple of minutes coming to a running DietPi system.

    One of the options of a virtual machine is [__Parallels Desktop__](https://www.parallels.com/products/desktop/).

    ![Parallels Desktop DietPi machine](assets/images/Parallels1.jpg "Parallels Desktop on Apple macOS"){: width="896" height="504" loading="lazy"}

    <h2>Prerequisites</h2>

    As a starting point you can use an **Apple Mac with a running Parallels Desktop software** on which the DietPi system will run (x86 system, e.g. Mac mini 2011/2012/2014/2018).  
    On this Mac a free harddisk space of about

    - 1.2 GiB for a minimal running system
    - 5 - 10 GiB for a typical running system with X11

    is needed. A recommended size is at least a free space of 10 GiB.

    <h2>1. Download and extract the DietPi disk image</h2>

    Open [dietpi.com](https://dietpi.com/#download){: class="nospellcheck"}, select `PC/VM`, then `Parallels`. Download the **VMX appliance** file locally.

    Double click on the downloaded `tar.xz` file to extract it (or via option "Open in Finder").

    <h2>2. Import and start the virtual machine in Parallels Desktop</h2>

    Double click on the extracted `.vmx` file, which will open a Parallels dialogue to import it as virtual machine and starts it right away after the import.

    ![Parallels Desktop DietPi startup](assets/images/Parallels2.png "Parallels Desktop DietPi login screen"){: width="640" height="273" loading="lazy"}

    ??? attention "You must disable IPv6 when the host uses WiFi"
        When your host uses WiFi to connect to the Internet, and the VM network is attached in bridged mode (default for DietPi appliances), IPv6 routes to the Internet from within the VM will fail, e.g. reported [here](https://community.broadcom.com/vmware-cloud-foundation/communities/community-home/digestviewer/viewthread?MessageKey=d24d5de6-3973-45e8-b38f-5b4e9d2860cd)).  
        As a result, the IPv6 connection test on very first boot/login of the VM fails. the error dialogue offers the option to disable IPv6, which is the correct way to overcome the issue.

=== "UTM"

    <h2>Introduction</h2>

    Virtual machine images are great for those occasions where you want to set up a DietPi system very quickly and test things. Also it may be used as a Debian based Linux system with a small footprint for development purposes, e.g. with the X11 window system. The small footprint makes it optimally usable on PCs without a huge built in RAM. Also several VMs may be run for different applications.

    One big advantage of such a VM is that it needs only a couple of minutes coming to a running DietPi system.

    One of the options of a virtual machine is [__UTM__](https://mac.getutm.app/).

    ![UTM Desktop DietPi machine](assets/images/UTM1.png "UTM Desktop on Apple macOS"){: width="900" height="506" loading="lazy"}

    <h2>Prerequisites</h2>

    As a starting point you can use an **Apple Mac with macOS 11 Big Sur or higher running the UTM software** (x86 system, e.g. Mac mini 2011/2012/2014/2018 as well as M1 Apple silicon).  
    On this Mac a free harddisk space of about

    - 1.2 GiB for a minimal running system
    - 5 - 10 GiB for a typical running system with X11

    is needed. A recommended size is at least a free space of 10 GiB.

    !!! info "Emulation feature of UTM"
        The emulation feature is an option of the virtualization technique to run x86 code on a M1 Mac system and vice versa an M1 Mac code on a x86 Mac system.  
        This might be a good choice e.g. for testing purposes, but typically there will be a performance drawback using the emulation instead of running native x86 images on a x86 system resp. native `aarch64` images on an M1 system.

    !!! info "UTM machine for M1 (Apple silicon)"
        The available DietPi UTM image is an image which is x86 based. On a M1 Mac it will run with lower performance because it uses the slower emulation and not the faster virtualization technique.  
        If you plan to run DietPi on an M1 Mac with UTM, it is a good choice to create a native `aarch64` DietPi image for getting the best performance. This can be achieved by adding a new UTM VM via the `+` option in the UTM program. Then a new VM can be generated by using a standard Debian image for the `arm64` architecture Native PCs (e.g. with the `mini.iso` image) and afterwards executing the scripts described in [Make your own distribution](https://dietpi.com/docs/hardware/#make-your-own-distribution).  

    <h2>1. Download and extract the DietPi disk image</h2>

    Open [dietpi.com](https://dietpi.com/#download){: class="nospellcheck"}, select `PC/VM`, then `UTM`. Download the **UTM appliance** file locally.

    Double click on the downloaded file to decompress it (or via option "Open in Finder"). Copy/Move the contained `.utm` file to the UTM virtual machine directory. This is typically located within the (hidden) user subdirectory `.../Library/Containers/com.utmapp.UTM/Data/Documents`.

    <h2>2. Import the virtual machine in UTM</h2>

    As next, start resp. restart the UTM program. The imported DietPi virtual machine should be visible there.

    ![UTM GUI](assets/images/UTM3.png "UTM virtual machine list dialog"){: width="350" height="283" loading="lazy"}

    Then select the imported machine to start it up.

    ![UTM DietPi startup](assets/images/UTM2.png "UTM DietPi login screen"){: width="640" height="265" loading="lazy"}

=== "Hyper-V"

    <h2>Introduction</h2>

    Virtual machine images are great for those occasions where you want to set up a DietPi system very quickly and test things. Also it may be used as a Debian based Linux system with a small footprint for development purposes, e.g. with the X11 window system. The small footprint makes it optimally usable on PCs without a huge built in RAM. Also several VMs may be run for different applications.

    One big advantage of such a VM is that it needs only a couple of minutes coming to a running DietPi system.

    One of the options of a virtual machine is [__Microsoft Hyper-V__](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/hyper-v-overview?pivots=windows).

    ![Hyper-V-Manager screenshot](assets/images/dietpi-HyperV-program.png "Hyper-V-Manager main menu"){: width="722" height="450" loading="lazy"}

    !!! info "Tested with Windows 10"
        This description relates to Hyper-V on a Microsoft Windows system.

    <h2>Prerequisites</h2>

    As a starting point you need a **PC with a activated Hyper-V** on which the DietPi system will run.

    ??? info "Hyper-V activation within Windows"
        Hyper-V needs to be activated within Windows (e.g. [see there](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/get-started/install-hyper-v?pivots=windows&tabs=powershell)). The activation is done by enabling all Hyper-V features in the ***Turn Windows features on or off*** within the ***Apps and Features*** area in the Windows settings.

        ![Hyper-V activation](assets/images/dietpi-HyperV-activation.png "Hyper-V activation in 'Apps and Features'"){: width="367" height="328" loading="lazy"}

    On this PC a free harddisk space of about

    - 3 GiB for a minimal running system (1.5 GiB in switched off state)
    - 8 - 10 GiB for a typical running system with X11

    is needed. A recommended size is at least a free space of 10 GiB.

    <h2>1. Download and extract the DietPi disk image</h2>

    Open [dietpi.com](https://dietpi.com/#download){: class="nospellcheck"}, select `PC/VM`, then `Hyper-V`. Download the **Virtual disk image** file locally.

    ![DietPi Hyper-V image download](assets/images/dietpi-HyperV-Download.jpg "Hyper-V image download dialog"){: width="722" height="463" loading="lazy"}

    The downloaded file is `xz`-compressed and contains the `.vhdx` file for Hyper-V, so you will need to have installed either [7zip for Windows](https://www.7-zip.org/) or [The Unarchiver (Macintosh)](https://theunarchiver.com/) or [`xz-utils`](https://tukaani.org/xz/) (Linux) to extract it. They are free of charge and have been tested to decompress the image correctly.

    [//]: # (Include hint how to extract .xz files with xz-utils)
    --8<---------- "snippet-includes/Extract-with-xz-utils_hintblock.md"

    Move the `.vhdx` file to the desired virtual machine folder on your harddisk.

    <h2>2. Add a Hyper-V virtual machine</h2>

    Next, a Hyper-V machine needs to be created. Start the Hyper-V-Manager, right click on your PCs node in the left tree and open the dialog wizard for the machine generation ("New" -> "Virtual Machine"):

    ![Hyper-V machine generation](assets/images/dietpi-HyperV-VM-generation.png "Hyper-V VM creation dialog"){: width="450" height="364" loading="lazy"}

    In the following wizard you have to set the following:

    1. Give your machine a name ("Specify Name and Location")
    2. Select the Hyper-V Generation: Select **Generation 1** ("Specify Generation")
    3. Choose your RAM size (e.g. 2048 MB)
    4. If you have already configured a network, select your network. Otherwise let it "Not connected" and change it afterwards
    5. Choose to use the decompressed `.vhdx` Hyper-V disk file (see above)

    If you have not set up any network connection, go on with the **Virtual Switch Manager** and add a network. Select that network in your virtual machine settings afterwards.  

    ![Hyper-V network management](assets/images/dietpi-HyperV-manage-network.png "Hyper-V Virtual Switch Manager"){: width="250" height="284" loading="lazy"}

    <h2>3. First boot of the new Hyper-V machine</h2>

    First, click on ***Connect*** to open a window of the virtual machine:

    ![Hyper-V machine connection](assets/images/dietpi-HyperV-connect-machine.png "Hyper-V DietPi VM first boot"){: width="450" height="205" loading="lazy"}

    Then press ***Start*** to boot up the machine:

    ![Hyper-V machine start](assets/images/dietpi-HyperV-start-machine.png "Hyper-V VM start dialog"){: width="550" height="420" loading="lazy"}

    After this, your machine should boot up.

    ??? attention "You must disable IPv6 when the host uses WiFi"
        When your host uses WiFi to connect to the Internet, and the VM network is attached in bridged mode (default for DietPi appliances), IPv6 routes to the Internet from within the VM will fail, e.g. reported [here](https://community.broadcom.com/vmware-cloud-foundation/communities/community-home/digestviewer/viewthread?MessageKey=d24d5de6-3973-45e8-b38f-5b4e9d2860cd)).  
        As a result, the IPv6 connection test on very first boot/login of the VM fails. the error dialogue offers the option to disable IPv6, which is the correct way to overcome the issue.

    <h2>Additional information / troubleshooting</h2>

    <h3>Network connection not found</h3>

    In the case that you did not setup your network configuration properly, the booting procedure will not find a network connection and may respond with this boot console output:

    ![Hyper-V boot without network](assets/images/dietpi-HyperV-boot-wo-network.jpg "Hyper-V network error message output"){: width="722" height="164" loading="lazy"}

    Then you have to check and repair your network configuration within the **Virtual Switch Manager**.

    <h3>Generate a Hyper-V Generation 2 machine</h3>

    An option to get a Hyper-V Generation 2 machine is to generate your own Hyper-V image via a **Debian network installation** (booting the Hyper-V machine from a Debian `netinst.iso` installer like you would do it on a PC). Install a minimal Debian machine (i.e. no X11 desktops, etc.). Afterwards run the procedure described in section ["Make your own distribution"](hardware.md#make-your-own-distribution). Generation 2 machines support (and require) to boot in UEFI mode, support [Secure Boot](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface#Secure_Boot), [TPM](https://en.wikipedia.org/wiki/Trusted_Platform_Module), use modern SCSI controllers and have higher hardware limits. For use as a home server, however, you will not need any of these functions.

=== "Native PC"

    <h2>Introduction</h2>

    The Native PC images are great for those occasions where SBC performance is just not enough, or where you require an x86_64 system. It also works great with small [Thin Clients](https://dietpi.com/blog/?p=2918), affordable little x86 machines, settled somewhere between SBCs and desktop PCs.

    ![Photo of some Thin Clients](https://dietpi.com/blog/wp-content/uploads/2023/03/image-3-e1681412993591.png "Native PC thin clients"){: width="300" height="237" loading="lazy"}

    It could be also a great way to make use of an old computer that’s not capable of running the latest version of Windows or macOS.

    !!! question "**UEFI** or **BIOS**?"
        First, you have to find out whether your PC contains **UEFI** ([Unified Extensible Firmware Interface](https://wikipedia.org/wiki/Unified_Extensible_Firmware_Interface)) or **BIOS** ([Basic Input/Output System](https://wikipedia.org/wiki/BIOS)):

        - In case of an UEFI based PC see the "**UEFI Installer image**" tab.
        - In case of a BIOS based PC see the "**BIOS Installer image**" tab or "**BIOS direct write image**" tab.

    !!! question ""**Live image**" or "**Installer image**"?"
        The "**Installer image**" is used to boot from and install the DietPi system on a different target boot drive (storage medium). In contrary to that the "**Live image**" is used to be write the image directly to the target DietPi boot drive.

    === "UEFI installer image"

        <h2>Prerequisites</h2>

        You would need the next:

        - one **working PC with Internet access**, helping to write the boot media
        - one **bootable USB drive** (e.g. flash disk, at least 2 GiB), to hold the DietPi installer image and to boot the target PC
        - **target PC** to be installed

        <h2>1. Download the DietPi installer image</h2>

        Download the **Native PC for UEFI** > **Installer Image** from [dietpi.com](https://dietpi.com/#download){: class="nospellcheck"}. It is `xz`-compressed, but most flashing tools support flashing `xz`-compressed images without the need to first decompress them. Otherwise we recommend [7zip for Windows](https://www.7-zip.org/) to decompress the image.

        ![DietPi download UEFI installer image](assets/images/dietpi-download-nativepc-uefi.jpg "Native PC UEFI installer image download dialog"){: width="722" height="211" loading="lazy"}

        Download [Rufus](https://rufus.ie/) and run the application. There is a portable version of Rufus available which doesn't require any local installation.

        !!! warning "Be careful if you run alternative applications!"
            While [Balena Etcher](https://etcher.balena.io/) is recommended for installing DietPi on SBCs, it does not provide good results for UEFI images. The same also with win32diskimager, which does not work as an alternative.

        <h2>2. Write image to USB drive</h2>

        Start [Rufus](https://rufus.ie/) application and make sure you have your USB drive inserted into your computer. Follow the next steps:

        1. Select the USB device
        2. Select the downloaded **DietPi** image
        3. Select **GPT** as partition scheme
        4. Select **UEFI** as target system
        5. Click on **Start** button

        Ensure that the selected USB medium is the correct one.

        !!! warning "All data on the USB medium and later on the target PCs harddisk will be erased!"
            Before starting the installation first make a backup of the data available on the target PC and USB drive if you need it later again!

        ![Rufus UEFI installer image selections screenshot](assets/images/dietpi-rufus-uefi-installer.png "Rufus main menu"){: width="473" height="579" loading="lazy"}

        <h2>3. Boot the target PC and install the image on the local disk</h2>

        Boot the **target PC** from the USB image and install the image on the local disk / harddisk. Put the USB stick into the target PC and boot from this USB stick.  

        !!! note "BIOS settings"
            It may be necessary to change BIOS settings to enable the UEFI boot. This action is not described here.

        During the initial boot, the following dialog may appear to boot from the USB stick:

        ![Bootloader menu screenshot](assets/images/dietpi-uefi-boot.jpg "Native PC Bootloader menu"){: width="483" height="230" loading="lazy"}

        After booting the graphics selection dialog appears:

        ![Clonezilla main menu screenshot](assets/images/dietpi-uefi-boot-graphic.jpg "Native PC Clonezilla main menu"){: width="834" height="394" loading="lazy"}

        You can select the default settings. In case of problems, please select "Safe graphic settings".

        Once this step is completed, you will able to select a different keyboard. If necessary, change your keyboard settings and go through the appropriate dialogues.

        Then the installation process begins with the help of the wonderful Clonezilla tool.

        Select the image file to be installed on the target PCs harddisk. Normally you should only see one single option:

        ![Clonezilla source image selection screenshot](assets/images/dietpi-boot-clonezilla.jpg "Native PC Clonezilla image selection dialog"){: width="656" height="198" loading="lazy"}

        After this, you have to select the target PCs harddisk where your DietPi shall be installed. In this example there is only one harddisk present:

        ![Clonezilla target drive selection screenshot](assets/images/dietpi-boot-clonezilla-run.jpg "Native PC Clonezilla disk selection dialog"){: width="853" height="181" loading="lazy"}

        After this, the installation process starts with several steps, e.g. showing the process of the image copying:

        ![Clonezilla processing screenshot](assets/images/dietpi-boot-partclone.jpg "Clonezilla imaging progress dialog"){: width="500" height="350" loading="lazy"}

        These steps take some time, be patient! Otherwise buy an SSD. :-)  
        At the end the system executes a shutdown.

        ??? info "Click here if you want to use a WiFi connection"
            To setup the WiFi, you have to change the network settings matching to your environment:

            1.  Open the file `dietpi-wifi.txt` and set `aWIFI_SSID[0]` to the name of your WiFi network.
            2.  In the same file `dietpi-wifi.txt`, set `aWIFI_KEY[0]` to the password of your WiFi network.
            3.  Save and close the files

            You need to set these values before you boot up the PC for the first time (initial boot).

        For the first boot up of your PC disconnect your USB stick from the target PC and power on the PC to login and execute the first boot procedure.

    === "UEFI Live image"

        <h2>Prerequisites</h2>

        You would need the next:

        - one **working PC with Internet access**, helping to write the boot media
        - one **disk drive**, to hold the DietPi system. It is written with the direct write image and will be the disk drive in the DietPi system.
        - **target PC** to be installed

        <h2>1. Download the DietPi Live image</h2>

        Download the **Native PC for UEFI** > **Live Image** from [dietpi.com](https://dietpi.com/#download){: class="nospellcheck"}. It is `xz`-compressed, but most flashing tools support flashing `xz`-compressed images without the need to first decompress them. Otherwise we recommend [7zip for Windows](https://www.7-zip.org/) to decompress the image.

        ![DietPi download UEFI installer image](assets/images/dietpi-download-nativepc-uefi.jpg "Native PC UEFI installer image download dialog"){: width="722" height="211" loading="lazy"}

        Download [Rufus](https://rufus.ie/) and run the application. There is a portable version of Rufus available which doesn't require any local installation.

        <h2>2. Write image to disk drive</h2>

        Start [Rufus](https://rufus.ie/) application and make sure you have your disk drive connected into your computer. This may e.g. be done using an USB to SATA controller if you use a SATA disk drive. Follow the next steps:

        1. Show advanced drive properties and select **List USB hard drives**  
          (in case that you have connected your disk drive via a USB adapter)
        2. Select the disk drive device
        3. Select the downloaded **DietPi** image
        4. Click on **Start** button

        Ensure that the selected disk drive is the correct one.

        !!! warning "All data on the disk drive will be erased!"
            Before starting the installation first make a backup of the data available on the disk drive if you need it later again!

        ![Rufus UEFI Live image selections screenshot](assets/images/dietpi-rufus-bios-direct-write-image.png "Rufus main menu"){: width="474" height="607" loading="lazy"}

        <h2>3. Boot the target PC</h2>

        ??? info "Click here if you want to use a WiFi connection"
            To setup the WiFi, you have to change the network settings matching to your environment:

            1.  Open the file `dietpi-wifi.txt` and set `aWIFI_SSID[0]` to the name of your WiFi network.
            2.  In the same file `dietpi-wifi.txt`, set `aWIFI_KEY[0]` to the password of your WiFi network.
            3.  Save and close the files

            You need to set these values before you boot up the PC for the first time (initial boot).

        For the first boot up of your PC disconnect your disk drive from your working PC and connect it to the target PC. Then power on the target PC to login and execute the first boot procedure.

        ??? info "Option: Automatic base installation at first boot (running an _unattended base installation_)"

            DietPi offers the option for an automatic first boot installation. See section ["How to do an automatic base installation at first boot"](usage.md#how-to-do-an-automatic-base-installation-at-first-boot-dietpi-automation) for details.

    === "BIOS installer image"

        <h2>Prerequisites</h2>

        You would need the next:

        - one **working PC with Internet access**, helping to write the boot media
        - one **bootable USB drive** (e.g. flash disk, at least 2 GiB), to hold the DietPi installer image and to boot the target PC
        - **target PC** to be installed

        Remark: If your PC is not able to boot from a USB drive you can do a similar installation by burning the installer image onto a DVD and boot from the DVD. The same installation procedure will take place. Do not forget to eject your DVD before the installed DietPi shall boot from the hard disk for the first time.

        <h2>1. Download the DietPi installer image</h2>

        Download the **Native PC for BIOS/CSM** > **Installer Image** from [dietpi.com](https://dietpi.com/#download){: class="nospellcheck"}. It is `xz`-compressed, but most flashing tools support flashing `xz`-compressed images without the need to first decompress them. Otherwise we recommend [7zip for Windows](https://www.7-zip.org/) to decompress the image.

        ![DietPi download BIOS installer image](assets/images/dietpi-download-nativepc-bios.jpg "Native PC BIOS installer image download dialog"){: width="722" height="218" loading="lazy"}

        Download [Rufus](https://rufus.ie/) and run the application. There is a portable version of Rufus available which doesn't require any local installation.

        <h2>2. Write image to USB drive</h2>

        Start [Rufus](https://rufus.ie/) application and make sure you have your USB drive inserted into your computer. Follow the next steps:

        1. Select the USB device
        2. Select the downloaded **DietPi** image
        3. Select **MBR** as partition scheme and **BIOS or UEFI** as target system
        4. Click on **Start** button

        Ensure that the selected USB medium is the correct one.

        !!! warning "All data on the USB medium and later on the target PCs harddisk will be erased!"
            Before starting the installation first make a backup of the data available on the target PC and USB drive if you need it later again!

        ![Rufus BIOS installer image selections screenshot](assets/images/dietpi-rufus-bios-installer.png "Rufus main menu"){: width="474" height="580" loading="lazy"}

        <h2>3. Boot the target PC and install the image on the local disk</h2>

        Boot the **target PC** from the USB image and install the image on the local disk / harddisk. Put the USB stick into the target PC and boot from this USB stick.  

        !!! note "BIOS settings"
            It may be necessary to change BIOS settings to enable the boot from the USB stick. This action is not described here.

        After booting the graphics selection dialog appears:

        ![Clonezilla main menu screenshot](assets/images/dietpi-uefi-boot-graphic.jpg "Native PC Clonezilla main menu"){: width="834" height="394" loading="lazy"}

        You can select the default settings. In case of problems, please select "Safe graphic settings".

        Once this step is completed, you will able to select a different keyboard. If necessary, change your keyboard settings and go through the appropriate dialogues.

        Then the installation process begins with the help of the wonderful Clonezilla tool.

        Select the image file to be installed on the target PCs harddisk. Normally you should only see one single option:

        ![Clonezilla source image selection screenshot](assets/images/dietpi-boot-clonezilla.jpg "Native PC Clonezilla image selection dialog"){: width="656" height="198" loading="lazy"}

        After this, you have to select the target PCs harddisk where your DietPi shall be installed. In this example there is only one harddisk present:

        ![Clonezilla target drive selection screenshot](assets/images/dietpi-boot-clonezilla-run.jpg "Native PC Clonezilla disk selection dialog"){: width="853" height="181" loading="lazy"}

        After this, the installation process starts with several steps, e.g. showing the process of the image copying:

        ![Clonezilla processing screenshot](assets/images/dietpi-boot-partclone.jpg "Clonezilla imaging progress dialog"){: width="500" height="350" loading="lazy"}

        These steps take some time, be patient! Otherwise buy an SSD. :-)  
        At the end the system executes a shutdown.

        ??? info "Click here if you want to use a WiFi connection"
            To setup the WiFi, you have to change the network settings matching to your environment:

            1.  Open the file `dietpi-wifi.txt` and set `aWIFI_SSID[0]` to the name of your WiFi network.
            2.  In the same file `dietpi-wifi.txt`, set `aWIFI_KEY[0]` to the password of your WiFi network.
            3.  Save and close the files

            You need to set these values before you boot up the PC for the first time (initial boot).

        For the first boot up of your PC disconnect your USB stick from the target PC and power on the PC to login and execute the first boot procedure.

    === "BIOS Live image"

        <h2>Prerequisites</h2>

        You would need the next:

        - one **working PC with Internet access**, helping to write the boot media
        - one **disk drive**, to hold the DietPi system. It is written with the direct write image and will be the disk drive in the DietPi system.
        - **target PC** to be installed

        <h2>1. Download the DietPi Live image</h2>

        Download the **Native PC for BIOS/CSM** > **Live Image** from [dietpi.com](https://dietpi.com/#download){: class="nospellcheck"}. It is `xz`-compressed, but most flashing tools support flashing `xz`-compressed images without the need to first decompress them. Otherwise we recommend [7zip for Windows](https://www.7-zip.org/) to decompress the image.

        ![DietPi download BIOS Live image](assets/images/dietpi-download-nativepc-bios.jpg "Native PC BIOS Live image download dialog"){: width="722" height="218" loading="lazy"}

        Download [Rufus](https://rufus.ie/) and run the application. There is a portable version of Rufus available which doesn't require any local installation.

        <h2>2. Write image to disk drive</h2>

        Start [Rufus](https://rufus.ie/) application and make sure you have your disk drive connected into your computer. This may e.g. be done using an USB to SATA controller if you use a SATA disk drive. Follow the next steps:

        1. Show advanced drive properties and select **List USB hard drives**  
          (in case that you have connected your disk drive via a USB adapter)
        2. Select the disk drive device
        3. Select the downloaded **DietPi** image
        4. Click on **Start** button

        Ensure that the selected disk drive is the correct one.

        !!! warning "All data on the disk drive will be erased!"
            Before starting the installation first make a backup of the data available on the disk drive if you need it later again!

        ![Rufus BIOS Live image selections screenshot](assets/images/dietpi-rufus-bios-direct-write-image.png "Rufus main menu"){: width="474" height="607" loading="lazy"}

        <h2>3. Boot the target PC</h2>

        ??? info "Click here if you want to use a WiFi connection"
            To setup the WiFi, you have to change the network settings matching to your environment:

            1.  Open the file `dietpi-wifi.txt` and set `aWIFI_SSID[0]` to the name of your WiFi network.
            2.  In the same file `dietpi-wifi.txt`, set `aWIFI_KEY[0]` to the password of your WiFi network.
            3.  Save and close the files

            You need to set these values before you boot up the PC for the first time (initial boot).

        For the first boot up of your PC disconnect your disk drive from your working PC and connect it to the target PC. Then power on the target PC to login and execute the first boot procedure.

        ??? info "Option: Automatic base installation at first boot (running an _unattended base installation_)"

            DietPi offers the option for an automatic first boot installation. See section ["How to do an automatic base installation at first boot"](usage.md#how-to-do-an-automatic-base-installation-at-first-boot-dietpi-automation) for details.

## 4. First logon on DietPi

The hostname of the system will be: **DietPi**.  
You might change the name before the first boot within the configuration file `dietpi.txt`.

After the system has booted up, you can continue following the instructions on the screen, or connect via network:

- If you have a keyboard and a monitor connected to your system you login via this console.
- If you have a headless system without keyboard and monitor attached, you can use an **SSH** client like [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) to connect from a remote system. The SSH server [Dropbear](software/ssh.md#dropbear) is installed and enabled by default on DietPi.
- Most SBCs alternatively allow to connect a serial console via **UART**, which is by default enabled on DietPi as well.

A login prompt will appear. Use the initial credentials:

- login: `root`
- password: `dietpi` (resp. the one you set via `dietpi.txt`)

??? hint "Click here if you want to connect via SSH (running a _headless install_)"

    !!! warning "On first login DietPi will immediately upgrade system and packages. If your network connection is not stable it is recommended to perform this step locally instead."

    **IP Scanning tool**

    For the following steps we require an IP Scanning tool to determine the IP address of the Raspberry Pi.

    - For Windows, you could try `Advanced IP Scanner`. Download the tool from [here](https://www.advanced-ip-scanner.com).
    - For Linux, you can use the `nmap` command:

        ```sh
        sudo apt-get install nmap # for installing Nmap
        sudo nmap -sn 192.168.1.0/24 # for scanning IP address in the eange 192.168.1.0 - 192.168.1.255
        ```

    Alternatively you may also determine the IP address in the DHCP status page of your DHCP server (often included in a router): Search for the hostname **DietPi** and obtain the IP address.

    **Connect to DietPi via SSH**

    A popular SSH Client for Windows is PuTTY. You can download PuTTY from [here](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). Enter in the `Host Name` field the IP address found during the scanning, select `SSH` and then click on _Open_ button.  
    Depending on your DHCP configuration, also just `dietpi` may be sufficient as the hostname.  
    Sometimes it needs to be followed by your router's domain (e.g. `dietpi.fritz.box`).

    ![DietPi-SSH](assets/images/dietpi-ssh.jpg "PuTTY configuration for DietPi SSH")

    Most Linux distributions come packaged with an ssh client. Type in your Terminal next command (replace the sample IP address `192.168.1.20` with the one found via scanning the network):

    ```sh
    ssh root@192.168.1.20
    ```

    resp.

    ```sh
    ssh root@dietpi
    ```

DietPi will then immediately begin to search for and install updated software packages, which will take some time to complete. If a kernel upgrade was installed, the system reboots automatically, and the first run setup continues after you log in again.

The default DietPi password is public, so you’ll be asked to change this at the next stage for both the `root` and `dietpi` user accounts. Select OK and hit ++enter++, then provide your password (twice) to confirm.

You can change the password again later by typing `passwd` at the terminal or also via the command line script `dietpi-config` (within the "Security options").

![dietpi-password](assets/images/dietpi-password-01.jpg "Change default password dialog"){: width="643" height="386" loading="lazy"}

During the first run setup, DietPi will also ask you to confirm whether you would like to enable user analytics.

!!! info "DietPi Survey"
    DietPi Survey is **optional, and not enabled by default**. It is anonymous, secured and requires a minimal data transfer. ALL the shared details are published on the [dietpi.com/survey](https://dietpi.com/survey/){: class="nospellcheck"} page. Checkout and see how DietPi is used!

![dietpi-data](assets/images/dietpi-data-policy.jpg "DietPi-Survey Opt IN / Opt OUT dialog"){: width="642" height="385" loading="lazy"}

## 5. Further steps

The base installation of DietPi is minimal **by design**, allowing you to choose what software you want to install and use: Just run `dietpi-software` and install [**DietPi Optimised Software**](software.md).  
You can return to the **DietPi-Software** tool to make further changes at any time by typing `dietpi-software` at the terminal, or enter `dietpi-launcher` and select **DietPi-Software** tool.

If you want to make further changes to your DietPi configuration, you can run `dietpi-launcher` at the terminal to view all the available DietPi tools, including **DietPi-Update** to update your device and **DietPi-Backup** to back up your device.

For more details, check [DietPi Tools](dietpi_tools.md) section.

## YouTube tutorials (made by community)

- YouTube video #1: [DietPi - HOW To Install & Initial Configuration on the Raspberry Pi 4](https://www.youtube.com/watch?v=Me0PfuNLl-Q)
- YouTube video #2: [Installing DietPi : Fast Linux For Any Raspberry Pi!!!](https://www.youtube.com/watch?v=U-UXenzA2m8){: class="nospellcheck"}
- YouTube video #3: [How Install Diet Pi Raspberry Pi 4 Or Any SBC - Install Set Up Configure](https://www.youtube.com/watch?v=qH0YsFNIyFo){: class="nospellcheck"}
- YouTube video #4: [Headless install of Dietpi | No Monitor, No LAN, No router login | Pre Configure WiFi](https://www.youtube.com/watch?v=vlMpn9u0Y4o){: class="nospellcheck"}
- YouTube video #5: [Installing DietPi on Raspberry Pi, First Boot and Configuration](https://www.youtube.com/watch?v=LzJpAUufyy0){: class="nospellcheck"}
- YouTube video #6 (German language): [Raspberry Pi 4 & DietPi - die schnelle Alternative - Grundinstallation einfach erklärt](https://www.youtube.com/watch?v=J5yPeJFLSO0&list=PLQIL7cyHMGboXtOzwAcX4hGPW6ECbVinp&index=7){: class="nospellcheck"}
