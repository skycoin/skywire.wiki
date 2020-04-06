![skywire logo](https://user-images.githubusercontent.com/26845312/32426764-3495e3d8-c282-11e7-8fe8-8e60e90cb906.png)

### Skywire SOCKS5 Proxy User Guide

This guide assume that you have setup a Skyminer as described in the Setup Guide.
Misconduct will lead to an inability to connect and to potential reflashing. It is very important that there is no IP collision with your existing home router subnet. 
The default settings of the official images, as well as the router of the Skyminer, are using the 192.168.0.0/24 subnet.*

#### Table of Contents

* [Introduction](#introduction)
* [Requirements](#requirements)
* [Usage](#usage)
* [Troubleshooting](#troubleshooting)

***

## Introduction

This guide will teach you how to use the Skywire SOCKS5 proxy utilizing a proxy app of your choice, the example is made with [FoxyProxy](https://getfoxyproxy.org/).
You can use the Skywire SOCKS5 proxy to circumvent geo-blocking as an example use case.  


## Requirements

* Running Skywire hypervisor & visors(s)
* Prepared port forwarding rules dependent on your network topology (see this [guide](https://github.com/skycoin/skywire/wiki/Networking-guide-for-the-official-router))
* Network connection
* [Firefox](https://www.mozilla.org), [Chrome](https://www.google.com/chrome/) or other browsers capable of using a proxy service

***

## Usage

### Preparation 

#### IP address of skyminer router

There are several options on how to obtain the IP address of your Skyminer router within your home network. The easiest would be to login to your home router and search under 'Connected devices' for a device called Myap. 
Other options are network scanners like nmap (GUI version called [zenmap](https://nmap.org/zenmap/)) or by [logging into the Skyminer router itself](https://github.com/skycoin/skywire/wiki/Networking-guide-for-the-official-router#obtain-ip-address-within-your-home-network), since it will display it's own IP address.

#### Setup FoxyProxy settings


By now you have:

* obtained the IP address of your skyminer router, the following examples based on the IP `10.0.0.31`, yours might be different and **you have to adjust it**.
* installed FoxyProxy plugin

Click on `Options`:

![Options](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/SOCKS5%20guide/Options.png)

`Add` a new rule:

![Empty](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/SOCKS5%20guide/FoxyProxy_empty_remote.png)

You have to change the following:

* Proxy Type to `SOCKS5`
* Title or Description as you prefer, i suggest using `SkywireSOCKS5`
* IP address to the IP address of your skyminer router, in this example `10.0.0.31`
* Port to the displayed port of the connection, use `1080` 
* Enter the password of the remote `skysocks-server` is password protected. If the remote is password protected, you will also need to "Skywire" into the `Username` field.

*Note: The Skywire SOCKS5 proxy uses always port `1080` for establishing the connection.* 

Should look like this: 

![Settings](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/SOCKS5%20guide/Settings.png)

That's it for now with FoxyProxy.

### Establishing connection to another Skywire visor

In order to establish a connection to another Skywire visor and setup the `skysocks-client` connection read this [guide](https://github.com/SkycoinProject/skywire-mainnet/wiki/Run-HypervisorUI-on-manager-board#proxy-setup). 

***

### Run a Skywire visor locally to use the SOCKS5 proxy from anywhere in the world

If you are hosting a Skywire visor on your own device to access the Skywire network temporarily, you just have to make small adjustments to the steps described above.

Connect to a remote visor with your local visor as explained [here](https://github.com/SkycoinProject/skywire-mainnet/wiki/Run-HypervisorUI-on-manager-board#proxy-setup). You can find the information on how to setup a local visor [here](https://github.com/SkycoinProject/skywire-mainnet#build-and-run). 

Once the connection is successfully established we need to configure a new FoxyProxy rule.
You have to follow [these steps](https://github.com/skycoin/skywire/wiki/Usage-of-the-Skywire-SOCKS5-proxy#setup-foxyproxy-settings),
but when you `Add` a new rule, you need to put the following:

![Empty](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/SOCKS5%20guide/FoxyProxy_empty_remote.png)

You have to change the following:

* Proxy Type to `SOCKS5`
* Title or Description as you prefer, i suggest using `SkywireSOCKS5_locally`
* IP address to the IP address of your skyminer router, in this example `127.0.0.1`
* Port to the displayed port of the connection, use `1080` 

*Note: The Skywire SOCKS5 proxy uses always port `1080` for establishing the connection.*

Should look like this:

![Settings_locally](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/SOCKS5%20guide/Settings_locally.png)

Once that is done the [usage](https://github.com/skycoin/skywire/wiki/Usage-of-the-Skywire-SOCKS5-proxy#use-the-established-connection-as-a-socks5-proxy) remains the same.

## Troubleshooting

### Connection to node failed

Sometimes it happens that you are unable to connect to a node from discovery. We are still looking into that, as of now all you can do is disconnect by pressing "STOP" and try to connect to another node.

If the connection fails your manager will display it like this:

![Fail_connect](https://raw.githubusercontent.com/SkycoinZanshi/Temp/master/Fail.PNG)

### Websites are loading very slowly, slow connection

Some nodes may not have the fastest network connection, or they may be using a free VPN service to tunnel their traffic.
Both cases would result in a slow connection for you. As you can't change anything about the two causes you can only disconnect and try out another node.

### Establishing connections works but websites aren't loading

This could have several reasons:

* No port forwarding rules in place or you connected to another Skywire node using the wrong pi. The IP in the port forwarding rule for port 9443 and the pi you're using to connect to another node **have to match**, otherwise, you won't be able to tunnel your traffic in your browser using the SOCKS5 connection.
* The wrong rule in FoxyProxy, double check the settings you set up in the FoxyProxy plugin and ask in the community if you can't find the mistake.
* Highly restricted website access on the connected node because it is using OpenDNS or similar services which results in a blocked connection to certain services on your end. Nothing you can do about that.