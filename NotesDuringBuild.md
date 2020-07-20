

# 2020-07-20 10:00am

## Filesystem related

The default Debian 10 install - if one chooses to allow the installer to create the partitions on the media, requires a size larger than 32Gb to do the auto partitioning. So, one would need a 64Gb or larger emmc, otherwise one will need to have the skills to manually partiiton and manage the OS install. Since I am trying to keep this as simple as possible, manual partitioning will not be part of the documented setup. One could put the OS on a USB3 disk, but one would wonder why - with emmc, pcie M.2 NVME and SATA III possabilities.

## Driver related

The two 2.5Gb ethernet port dkms drivers need to be installed manually to get the ports to work.  [Instructions can be found here.](https://wiki.odroid.com/odroid-h2/hardware/install_r8125_dkms)


[Installation of wireless dkms](https://wiki.odroid.com/odroid-h2/application_note/howto_wifi_driver_rtl8812au) for [WiFi Module 5 and 5A.](https://www.hardkernel.com/shop/wifi-module-5a/)

[Installation](https://wiki.odroid.com/odroid-h2/application_note/howto_install_vu_touchdriver) of [ODROID-VU(5/7/7+) Touch Screen](https://www.hardkernel.com/shop/odroid-vu7a-plus-7inch-hdmi-display-with-multi-touch-and-audio-capability/) Driver
  
## Tasks tha tneed to be done...

[] Need to build hardware BoM for standard, easy, repeatable build \
[] Need prices for build as of X date \
[] Need abstract with BoM for intended purpose \
[] Need to manage OS BoM via configuration management tool in repo \
[] Need alternative BoM's with different hardware spects & reasons \
[] Provide Harbor resource for OSCP or other training \
[] Use platform for portable pen testing platform \
[] for portable platform for network instatiation in the field (ie all network services required, tools, etc) \
[] get kanban stuff checked in to clockworkspheres repo \
[] add interface to sync local kanban repo to github project both up and down \

 
