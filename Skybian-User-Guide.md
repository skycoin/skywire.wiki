## Skybian User Guide


***

### Introduction

The *[Skybian](https://github.com/skycoin/skybian)* (version >0.5.0) image for the [official Skyminer](https://store.skycoin.com/products/skyminer) makes use of the [Skywire package](https://github.com/skycoin/skywire/wiki/Skywire-Package-Installation) and the [Official Skycoin APT repo](http://176.9.28.105/).

The skybian image no longer requires the skyimager to generate any configuration file or static IP setting. The ip configuration (if any) happens automatically on the first boot of the image. On the second boot, the skywire configuration is generated and skywire is started as either hypervisor or with remote hypervisor. Thus, the same image can now be used for every board in the official skyminer with the procedure outlined below.

The login data for `Skybian` images is as follows:
- Orange Pi Prime & Orange Pi 3:
   - username: `root`
   - password: `skybian`
- Raspberry Pi
   - username: `pi`
   - password: `raspberry`

Please note that the skyraspbian image does not have the exact same auto-configuration functionality as the Skybian image currently. This article will be updated when such functionality is achieved.
### Supported Boards
#### Skybian:
- Orange Pi Prime
- Orange Pi 3
#### Skyraspbian & ArchlinuxARM
- Raspberry Pi 1, 2, 3 and 4 (32-bit and 64-bit versions are provided)
***
### Skyminer setup - Skybian
#### Prerequisite
The first image will attempt to assign itself the .2 ip address on the current subnet. Make sure that the .2 ip address on the network provided by the skyminer router is not occupied.
#### Procedure
* `1)` [Download the skybian image](http://176.9.28.105/img/) and extract it from the archive
    - [Windows users Download Uncompressed image](http://176.9.28.105/img/uncompressed)
    - MacOS & linux: `tar -xf /path/to/archive.tar.xz`
* `2)` Use [balena etcher](https://www.balena.io/etcher/) or the [dd command](https://wiki.archlinux.org/title/Dd) on linux to write the image to a microSD card
* `3)` Power off every board in the skyminer with the individual switches
* `4)` Insert the card into the board which you designate as hypervisor, and power on that board. The board will reboot once during this process.
* `5)` **Wait until the hypervisor interface appears** at the ip address of the skyminer router (assumes port forwarding) port :8000.
* `6)` repeat step 2 with the next microSD card, insert it in the next pi, and power on the board
* `7)` **wait until the visor appears in the hypervisor user interface.** The board will reboot once during this process
* `8)` Repeat steps 6 and 7 for every node in the skyminer
* `9)` After you have your cluster set up, be sure to [whitelist your public keys](https://github.com/skycoin/skywire/wiki/Skywire-Whitelisting-System#modify-public-keys)

If you prefer instead to use a different computer as the hypervisor of your cluster, the easiest way is to connect that machine to the skyminer router and assign it the .2 ip address. Make sure your hypervisor is running and the RPC server is enabled in your configuration file (delete localhost but leave the port :3435)
***
### Skyminer setup - Skyraspbian
The procedure for using the Skyraspbian image is very similar. The notable difference is that a static IP is not set for the hypervisor.

Every board will start a hypervisor instance, which may be manually configured to point at a remote / one hypervisor if desired.
#### Procedure
* `1)` [Download the skyraspbian image](http://176.9.28.105/img/) and extract it from the archive
    - [Windows users Download Uncompressed image](http://176.9.28.105/img/uncompressed)
    - MacOS & linux: `tar -xf /path/to/archive.tar.xz`
* `2)` Use [balena etcher](https://www.balena.io/etcher/) or the [dd command](https://wiki.archlinux.org/title/Dd) on linux to write the image to a microSD card
* `3)` Insert the card into the board and apply power
* `4)` Log into your router interface and look for the list of DHCP Clients. Identify the board you just booted in the list.  
* `5)` Check with a web browser for the hypervisor interface at the IP address you identified in the previous step, port :8000.
* `6)` repeat steps 2-5 with the next board.
#### Set Remote Hypervisor
* `1)` Access the hypervisor UI that you want the other boards to use as their hypervisor and copy the public key
* `2)` Access the next board (via ssh) and run `skywire-autoconfig <pk>` replacing `<pk>` with the public key you copied from the hypervisor
* `3)` Check the designated hypervisor to see that the additional visor appears in the list
* `4)` Repeat steps 2 and 3 for each additional board

After you have your cluster set up, be sure to [whitelist your public keys](https://github.com/skycoin/skywire/wiki/Skywire-Whitelisting-System#modify-public-keys)
***
### Updates & Troubleshooting
See the [Skywire Package Installation](https://github.com/skycoin/skywire/wiki/Skywire-Package-Installation#7-troubleshooting) article for details about updating and troubleshooting.