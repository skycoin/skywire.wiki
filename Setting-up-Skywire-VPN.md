## Setting up Skywire VPN on your machine

**Note:** Setting up a Skywire VPN is currently only documented for Linux und MacOS. A guide for setting up Skywire VPN on Windows will follow. 

### Install Skywire

In order to use the Skywire VPN, you need to install Skywire on your computer. Follow this [guide](linktoguide.com) to install Skywire. The rest of this guide assumes that you have installed both the Skywire Visor and Hypervisor and generated configuration files. 

Once you have Skywire installed, you can either continue setting up the VPN in the command line or in through the Hypervisor UI. 

### Setup through Hypervisor UI

Start the setup by copying the public key of your Hypervisor. In order to access the public key of your Hypervisor open the ` hypervisor-config.json ` file with your prefered editor. Your public key can be found there:

![Bildschirmfoto 2020-10-18 um 20.11.24](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 20.11.24.png)

After you copied the public key, open skywire-config.json` with your favorite editor and enter your public key in the following field:

![Bildschirmfoto 2020-10-18 um 20.08.52](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 20.08.52.png)

Make sure to use `""` around the public key. 

After you set these values, run the Visor with:

`sudo skywire-visor`

Enter your password if prompted. Afterwards, start the Hypervisor with 

`hypervisor`

Now navigate to `http://localhost:8000` inside your browser.

Inside the Hypervisor UI, click on the Visor you connected and access the `App` tab. 

![Bildschirmfoto 2020-10-18 um 20.21.24](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 20.21.24.png)

In order to browse for VPN servers available, click on the `Gear` icon next to the VPN client and select `Search`:

![Bildschirmfoto 2020-10-18 um 20.21.46](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 20.21.46.png)

![Bildschirmfoto 2020-10-18 um 20.22.15](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 20.22.15.png)

In order to select a remote VPN server, click on the public key and select `Yes` in the popup. Afterwards copy the public key you selected

![Bildschirmfoto 2020-10-19 um 10.31.26](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-19 um 10.31.26.png)

Afterwards, return to the `Routing` tab and establish a transport to the remote you selected as VPN server:

![Bildschirmfoto 2020-10-18 um 20.40.37](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 20.40.37.png)

![Bildschirmfoto 2020-10-18 um 20.40.37](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 20.41.29.png)

**Note:** The `stcpr` and `sudph` transport types will be the most performant transport types. Try to establish these transport types first. If these are not available (red circle appears next to the transport) establish a `dmsg` transport.

After establishing a transport to the remote, return to the `App` tab and click the `Start` button next to the VPN client:

### ![Bildschirmfoto 2020-10-18 um 20.45.22](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 20.45.22.png)

If the connection was established successfully, the circle next to the `vpn-client` will turn green. If the connection is setup and live, the up- and download windows in the bottom right corner will show constant increases in data sent and received. 

**Note:** After starting the VPN client successfully, all the network traffic will be routed through the VPN connection until the connection is shutdown.

You can close the VPN by clicking the stop button:

![Bildschirmfoto 2020-10-18 um 20.47.59](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 20.47.59.png)

### Setup VPN through CLI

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