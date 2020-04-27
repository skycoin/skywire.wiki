# MAINNET UPDATE NOTES

*Disclaimer: Note that this is not an official guide that aims to outline specific setup or usage steps but merely a short write up to 
answer some common questions.*


#### Table of Contents
* [Introduction](#introduction)
* [General Information](#general-information)
* [Official Skyminers](#official-skyminers)
* [DIY Skyminers](#diy-skyminers)

***

## Introduction
This writeup includes four sections:
- general: some general notes on the mainnet migration & its implications
- official Skyminers : update notes for official Skyminer owners of the first, second & third batch
- diy Skyminer: notes & implications for DIY skyminers


## General Information
- nomenclature:
    - *testnet => mainnet*
    - node => visor
    - manager => hypervisor
    - manager board => hypervisor board
    - manager web interface => hypervisorUI
- The Skywire Mainnet Documentation is continously being improved upon and will be updated every now & then to include more details and explain features
    - you can find the documenation in the regular Skywire-Mainnet readme as well as in the Skywire-Mainnet wiki:
        - https://github.com/SkycoinProject/skywire-mainnet
        - https://github.com/SkycoinProject/skywire-mainnet/wiki
    - you can find the Skywire Mainnet Rules Article on GitHub:
        - https://github.com/SkycoinProject/skywire-mainnet/blob/master/mainnet_rules.md
- The migration period from the Skywire testnet to the Skywire mainnet will last two months, starting in April and ending at the end of May.
    - Note that the Skywire Testnet will be shutdown once the migration periods ends and you are not going to continue receiving rewards if you have not migrated until then. 
- The rewards during the migration period will be processed by adding the generated uptime of the Skywire testnet & mainnet participation.
- The total sum of Skycoin rewards per reward category (official, official third batch, diy) is outlined in the Skywire Mainnet Rules Article
    - pool sizes are one and the same, meaning that the Skycoin pool sizes of the *official* and *diy* reward categories are with respect to both, the Skywire testnet *AND* the Skywire mainnet rewards
    - official Skyminers ((official, official third batch) only need to have 7 nodes with 75% uptime to receive the maximum amount of rewards going forward
        - this is related to the fact that the new Skybian images come with one (1) hypervisor image and seven (7) visor images whereby only the visors are participating in the network
            - note that you do have the option to run the hypervisor locally; further notes are below
        - diy Skyminer owners still need 8 nodes with 75% uptime to claim the full reward share
        - there are no implications/downsides regarding the rewards, the per-node-rewards have been adjusted accordingly resulting in a bigger per-node-reward
- There will be a bonus for all users that manage to switch to the mainnet within the first four weeks (during April)
    - the requirement to claim the bonus is to have at least one key connected in the Skywire mainnet
    - details of the bonus and the exact number will be published in due time
- The Skywire Whitelisting System will continue to be the management platform to manage your public keys
    - the uptime tracking for the Skywire mainnet is already done of course
    - frontend (user interface) changes are expected to be finished within 1-2 weeks, meaning that you'll be able to view your current uptime in the mainnet 
    - during the migration period, both uptimes of the Skywire testnet and the Skywire mainnet will be displayed
- Running the hypervisor locally is a great choice if you are not worried to install Golang on your personal computer
    - upside: 
        - running it on your personal computer will enable you to manage your nodes (visors) from anywhere in the world
        - the update procedure is easier when running the hypervisor locally. As of now, the update function only covers the visors whereby the hypervisor board must be reflashed.
    - downside: 
        - manual setup/installation of the hypervisor on your personal computer
    - rewards: as previously said, only seven nodes (visors) are required to claim the maximum number of rewards for offical Skyminer owners.
- The Skywire Hypervisor must not be running at all times for the Skywire Visors to work properly. It simply serves as a UI access point to manage your visors
- The Skywire Proxy Discovery that will enable users to search for proxy connections is WIP and will be published soon
    - this feature is equivalent to the 'Search Services' feature of the Skywire Testnet

## Official Skyminers
The update process for official Skyminers is very straightforward. You simply need to reflash your micro SD cards with the new Skybian images that have been prepared for the mainnet. 
We've updated the previous *Skyflash* tool, it's now called *Skyimager*. The related user guide can be found here:
    - https://github.com/SkycoinProject/skywire-mainnet/wiki/Skyimager-User-Guide

Please follow the steps outlined and flash your micro sd cards. The ports for viewing the *hypervisorUI* and accessing the hypervisor board via SSH remain the same (port 22: SSH, port 8000: hypervisorUI)

Note that in order to use the new socks connection & the Skychat app you have to adjust the port forwarding rules of the Skyminer router.
Details on how to do that are in the adjusted networking guide:
    - https://github.com/SkycoinProject/skywire-mainnet/wiki/Networking-Guide-Official-Skyminer
In case you forgot the overall process you can check out the official Skyminer guide which may serve as a quick refresh on which steps would've been required to get up & running from scratch:
    - https://github.com/SkycoinProject/skywire-mainnet/wiki/Official-Skyminer-Guide

Do not forget to update your registered public keys once you're done:
    - https://github.com/SkycoinProject/skywire-mainnet/wiki/Skywire-Whitelisting-System#modify-public-keys

## DIY Skyminers
As of right now, updating a DIY Skyminer may require more effort than updating an official Skyminer IF you are not using the orange pi prime boards.
- If you are using the orange pi prime boards you can simply follow the *Skyimager* guide, the link can be found on the GitHub wiki
- If you are using any other board then you might have to rely on the community supported packages by the *Skyfleet* or install it from source
    - instructions for the installation from source are in the readme on GitHub. You need to access the board via SSH and perform the outlined commands
    - instructions for using the *Skyfleet* packages are here: 
        - https://github.com/Skyfleet/sky-update
- Other user guides supported by the community are expected to follow
    - check https://skywug.net/forum/forumdisplay.php?fid=22 regularely