# Skywire VPN Client

**Note:** the configuration & starting/stopping of the Skywire VPN client can also be performed using the Skywire HypervisorUI via the Apps page of the respective Visor.

**Note:** The VPN client currently requires root to work

## Skywire VPN user interface

assuming you have a running visor instance, the VPN interface can be opened in the default browser or a link to this interface can be printed with `skywire-cli visor vpn` subcommands

![image](https://user-images.githubusercontent.com/36607567/161861075-195085a4-eae6-412c-9f0e-392087f9d114.png)

To open the VPN UI in the default browser:
```
skywire-cli visor vpn ui
```

To instead print the address of the vpn interface:
```
skywire-cli visor vpn ui
```
example output:
```
http://127.0.0.1:8000/#/vpn/035b47c7cd9c8f1c1f69c4da63f3d57a64fd48f2c7fb1e320d30352316ac1f418c/
```

![image](https://user-images.githubusercontent.com/36607567/161861642-cde626b8-3efb-48f4-b876-f70593c4e681.png)

![image](https://user-images.githubusercontent.com/36607567/161862642-4e17e111-51f3-41eb-b87d-01fe1bd7a89a.png)

![image](https://user-images.githubusercontent.com/36607567/161862405-d153da1f-e8e1-4350-90e3-cb7353039ce5.png)

![image](https://user-images.githubusercontent.com/36607567/161862517-f020cff2-3b61-4dbe-b3ea-366e5fa4c2d9.png)



#### VPN usage from the Hypervisor UI

navigate to [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

Inside the Hypervisor UI, click on the Visor and access the `Apps` tab.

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

![start_app](https://github.com/skycoin/User-Manuals/blob/master/Skywire/vpn_beta/16.%20start%20vpn-client.png)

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

[https://sd.skycoin.com/api/services?type=vpn](https://sd.skycoin.com/api/services?type=vpn)

Continue by starting the Skywire visor with root / sudo permissions if it is not already running

`sudo skywire-visor`

Enter your password if prompted. Afterwards, replace the values below with the remote public key you selected: 

`skywire-cli visor tp add 02f9c5ebd8e480d33b0de67555089bcd85cc1d70c70a17fa5827159c0fcf0a755c --type stcpr`

**Note:** The `stcpr` and `sudph` transports are the most performant. It is recommended to try to setup these transports first. If these are not available, setup a `dmsg` transport.

After you setup the transport, start the VPN by running:

`skywire-cli visor app start vpn-client`

In order to stop the VPN, run:

`skywire-cli visor app stop vpn-client`