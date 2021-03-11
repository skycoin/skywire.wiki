# Skywire VPN Client

### Introduction
This guide explains the setup procedure and includes operating instructions of the Skywire VPN Client.
Please refer to the [Skywire VPN Server](https://github.com/skycoin/skywire/wiki/Skywire-VPN-Server) guide out in case you want to run a Skywire VPN Server for <em>Skywire VPN</em>.

**Note:** Setting up a Skywire VPN Client is currently only documented for Linux und MacOS. A guide for setting up Skywire VPN on Windows will follow. Installers and a more streamlined UI for setting up VPN connections will be available with the next release.


### Table Of Contents
- [Skywire VPN Client](#skywire-vpn-client)
		- [Introduction](#introduction)
		- [Table Of Contents](#table-of-contents)
		- [Installation](#installation)
	- [Skywire VPN Client Setup](#skywire-vpn-client-setup)
		- [Setup - HypervisorUI](#setup---hypervisorui)
		- [!start_app](#)
		- [Setup - CLI](#setup---cli)

***

### Installation
In order to use Skywire VPN, you need to install Skywire on your computer. Follow this [guide](https://github.com/skycoin/skywire/wiki/Install-Skywire) to install Skywire. The rest of this guide assumes that you have installed both the Skywire Visor and Skywire Hypervisor and generated configuration files. 

Once you have Skywire installed, you can either continue [setting up the Skywire VPN Client through the Hypervisor UI](#setup-hypervisorUI) or [via CLI (terminal)](#setup-cli). 

## Skywire VPN Client Setup
The following sections explain the setup process of the Skywire VPN Client. It's possible by using the hypervisorUI or the regular command line/terminal.

### Setup - HypervisorUI
<em>This section explains the setup by using the hypervisorUI.</em>

First, navigate to the directory you cloned Skywire into. In that directory, run 

```
skywire-cli visor gen-config --is-hypervisor
```

This generates a config that will expose the hypervisorUI.

Now navigate to `http://localhost:8000` in your browser.

Inside the Hypervisor UI, click on the Visor you just connected and access the `Apps` tab. 

![access_app_tab](https://github.com/skycoin/User-Manuals/blob/master/Skywire/vpn_beta/9.%20enter%20app%20tab.png)

In order to browse for VPN servers available, click on the `Gear` icon next to the VPN client and select `Search`:

![select_gear_icon](https://github.com/skycoin/User-Manuals/blob/master/Skywire/vpn_beta/10.%20select%20gear%20icon.png)

![select_search](https://github.com/skycoin/User-Manuals/blob/master/Skywire/vpn_beta/11.%20search%20remotes.png)

In order to select a remote VPN server, click on the public key and select `Yes` in the popup. Afterwards copy the public key you selected

![copy_remote](https://github.com/skycoin/User-Manuals/blob/master/Skywire/vpn_beta/13.%20copy%20remote.png)

You can also enable the `killswitch` checkbox. The killswitch being enabled will prevent any traffic leaving your machine other than through 

an encrypted VPN connection. 

![killswitch](https://raw.githubusercontent.com/skycoin/User-Manuals/master/Skywire/killswitch.png)

Afterwards, return to the `Routing` tab and establish a transport to the remote you selected as VPN server:

![add_tp](https://github.com/skycoin/User-Manuals/blob/master/Skywire/vpn_beta/14.%20add%20tp.png)

![input_pk](https://github.com/skycoin/User-Manuals/blob/master/Skywire/vpn_beta/15.%20input%20pk%20to%20add%20pt.png)

**Note:** The `stcpr` and `sudph` transport types will have the best performance. Try to establish these transport types first. If these are not available (red circle appears next to the transport) establish a `dmsg` transport.

After establishing a transport to the remote, return to the `App` tab and click the `Start` button next to the VPN client:

### ![start_app](https://github.com/skycoin/User-Manuals/blob/master/Skywire/vpn_beta/16.%20start%20vpn-client.png)

If the connection was established successfully, the circle next to the `vpn-client` will turn green. If the connection is setup and live, the up- and download windows in the bottom right corner will show constant increases in data sent and received. 

**Note:** After starting the VPN client successfully, <u>all the network traffic will be routed through the VPN connection</u> until the connection is shutdown.

You can close the Skywire VPN by clicking the stop button:

![close_app](https://github.com/skycoin/User-Manuals/blob/master/Skywire/vpn_beta/17.%20stop%20vpn-client.png)

***

### Setup - CLI
<em>This section outlines the installation steps by using a regular command-line interface/terminal.</em>

After installing Skywire, open up `skywire-config.json` with your prefered editor. Insert the public key of the VPN server into the `vpn-server` field in the following way:

```
	{
				"name": "vpn-client",
				"args": ["-srv","02f9c5ebd8e480d33b0de67555089bcd85cc1d70c70a17fa5827159c0fcf0a755c"],
				"auto_start": false,
				"port": 43
			}
```

In order to obtain a list of available VPN servers, you can use the following link:

`https://service.discovery.skycoin.com/api/services?type=vpn`

Continue by starting the Skywire visor with

`sudo skywire-visor`

Enter your password if prompted. Afterwards, replace the values below with the remote public key you selected: 

`skywire-cli visor add-tp 02f9c5ebd8e480d33b0de67555089bcd85cc1d70c70a17fa5827159c0fcf0a755c --type stcpr`

**Note:** The `stcpr` and `sudph` transports are the most performant. It is recommended to try to setup these transports first. If these are not available, setup a `dmsg` transport.

After you setup the transport, start the VPN by running:

`skywire-cli visor start-app vpn-client`

In order to stop the VPN, run:

`skywire-cli visor stop-app vpn-client`