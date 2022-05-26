## Skyminer Setup from Base Armbian Image

***

### Introduction

This guide documents the manual setup of skywire on base armbian (or raspbian) images running on a DIY or official skyminer.

#### Procedure
* `1)` Download or torrent the latest supported armbian image for your board and extract it from the archive
    - [orange pi prime](https://www.armbian.com/orange-pi-prime/)
    - [orange pi 3](https://www.armbian.com/orange-pi-3/)
    - [orange-pi-prime](https://www.armbian.com/orange-pi-prime/)
    - [orange-pi-prime](https://www.armbian.com/orange-pi-prime/)
    - MacOS & linux: `tar -xf /path/to/archive.tar.zst`
* `2)` Use [balena etcher](https://www.balena.io/etcher/) or the [dd command](https://wiki.archlinux.org/title/Dd) on linux to write the image to a microSD card
* `3)` Power off every board in the skyminer with the individual switches
* `4)` Insert the card into the board which you designate as hypervisor, and power on that board.
* `5)` **Wait until the hypervisor interface appears** at the ip address of the skyminer router (assumes port forwarding) port :8000.
* `6)` repeat step 2 with the next microSD card, insert it in the next pi, and power on the board
* `7)` **wait until the visor appears in the hypervisor user interface.**
* `8)` Repeat steps 6 and 7 for every node in the skyminer
* `9)` After you have your cluster set up, be sure to [whitelist your public keys](https://github.com/skycoin/skywire/wiki/Skywire-Whitelisting-System#modify-public-keys)
