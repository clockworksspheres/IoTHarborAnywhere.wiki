# Notes from building, and while building the platform

## 2020-07-20

### Filesystem related

The default Debian 10 install - if one chooses to allow the installer to create the partitions on the media, requires a size larger than 32Gb to do the auto partitioning. So, one would need a 64Gb or larger emmc, otherwise one will need to have the skills to manually partiiton and manage the OS install. Since I am trying to keep this as simple as possible, manual partitioning will not be part of the documented setup. One could put the OS on a USB3 disk, but one would wonder why - with emmc, pcie M.2 NVME and SATA III possabilities.

### Driver related

apt packages to install prior to attempting to build dkms \
git \
dkms \
firmware-linux-free \
linux-base \
linux-compiler-gcc-8-x86 \
linux-headers* \
linux-image \
linux-image-amd64 \
linux-kbuild 



The two 2.5Gb ethernet port dkms drivers need to be installed manually to get the ports to work.  [Instructions can be found here.](https://wiki.odroid.com/odroid-h2/hardware/install_r8125_dkms)


[Installation of wireless dkms](https://wiki.odroid.com/odroid-h2/application_note/howto_wifi_driver_rtl8812au) for [WiFi Module 5 and 5A.](https://www.hardkernel.com/shop/wifi-module-5a/)  Wifi module 0 and 3 shouldn't need additional drivers - they should be auto recognized and used by the Debian 10 install process.  My initial process used the install of the module 5 wifi module.

[Installation](https://wiki.odroid.com/odroid-h2/application_note/howto_install_vu_touchdriver) of [ODROID-VU(5/7/7+) Touch Screen](https://www.hardkernel.com/shop/odroid-vu7a-plus-7inch-hdmi-display-with-multi-touch-and-audio-capability/) Driver

Drivers and instructions downloaded to a MBR/FAT32 formatted USB stick, for installation on the platform, once the OS was installed via USB stick (Debian 10 DVD 1 imaged), drivers copied to root's home directory and installed from there.

(show 'tree' of directory and files)
```
h2plus/
├── 2_5Gethernet
│   ├── odroid-h2_application_note_install_ethernet_driver_on_h2plus [ODROID Wiki].pdf
│   ├── odroid-h2_hardware_install_ethernet_driver_on_h2plus [ODROID Wiki].pdf
│   ├── odroid-h2_hardware_install_r8125_dkms [ODROID Wiki].pdf
│   └── realtek-r8125-dkms_9.003.05-1_amd64.deb
└── wireless
    └── rtl18812au
        ├── README.md
        └── rtl8812au
            ├── 8812au.ko
            ├── 8812au.mod.c
            ├── 8812au.mod.o
            ├── 8812au.o
            ├── clean
            ├── core
            ├── dkms.conf
            ├── hal
            ├── ifcfg-wlan0
            ├── include
            ├── install.sh  # script to install this driver...
            ├── Kconfig
            ├── Makefile
            ├── modules.order
            ├── Module.symvers
            ├── os_dep
            ├── project
            ├── README.md
            ├── repoTest1.js
            ├── repoTest2.htm
            ├── runwpa
            └── wlan0dhcp
```


All required deb packages to be able to install drivers were available via that install DVD image.  I installed the following on the base install of Debian 10 (XFCE, ssh, print-server, system administration tools) 
 * build-essentials, git, dkms + (kernel headers + kernel utils)) 
 * git
 * dkms
 * (kernel headers + kernel utils - need to get list from synaptic)
  
### Tasks that need to be done...

[] Need to get default install documented - screens as well?? \
[] Plus drivers documented once I get the list from synaptic \
[] Document discussion on architecture for ansible/puppet/cfengine automation for the above two, to create an image that can be installed onto hardware before hardware is installed on the board (emmc/M.2 NVME/SATA disk) \
[] Need to build hardware BoM for standard, easy, repeatable build \
[] Need prices for build as of X date \
[] Need abstract with BoM for intended purpose \
[] Need to manage OS BoM via configuration management tool in repo \
[] Need alternative BoM's with different hardware spects & reasons \
[] Provide Harbor resource for OSCP or other training \
[] Use platform for portable pen testing platform \
[] for portable platform for network instatiation in the field (ie all network services required, tools, etc) \
[] get kanban stuff checked in to clockworkspheres repo \
[] add interface to sync local kanban repo to github project both up and down

[] put together a 'useful tools' list to put together for the platform \
[] Check out Xpra, X2go, nomachine - compare, decide which or making available multiple... 

