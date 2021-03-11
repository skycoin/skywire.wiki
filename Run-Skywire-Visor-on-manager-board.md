<div align="center">
<h3>Attention: please note that this guide does not apply to the latest Skywire version 0.4.0</h3>
<br>
The merge of the Skywire visor and Skywire hypervisor binaries requires serious changes to the commands and overall process.<br>
<em>This guide will be replaced within the next couple of days / 1-2 weeks.</em>
</div>

***

# Run Skywire Visor on manager board

*Disclaimer: this guide includes secretkeys of the config files. Normally, you should never share those with anybody.*

### Table Of Content

- [Introduction](#introduction)
- [Setup](#setup)
   - [Skywire Visor Config File](#skywire-visor-config-file)
   - [Obtain Hypervisor Public Key](#obtain-hypervisor-public-key)
   - [Skybian below v0.1.3 - Edit Skywire Visor Config File](#skybian-below-v013---edit-skywire-visor-config-file)
   - [Skybian v0.1.3 - Edit Skywire Visor Config File](#skybian-v013---edit-skywire-visor-config-file)
   - [Skywire Visor Systemd Service](#skywire-visor-systemd-service)
- [Appendix](#appendix)
   - [Systemd Service Files](#systemd-service-files)

***

## Introduction
This guide instructs you how to run a Skywire Visor on the hypervisor board (manager board) created by the [Skyimager](https://github.com/SkycoinProject/skywire-mainnet/wiki/Skyimager-User-Guide).
The Skyimager lets you choose between running the hypervisorUI locally on your personal computer or on the manager board. If you chose to run the hypervisorUI locally, then this guide is of no particular use for you with respect to your rewards.

Users, that chose to run the hypervisorUI on the hypervisor board might want to enable running another Skywire Visor on the hypervisor board.
This is due to the fact, that DIY user are required to have 8 running visors to obtain the full reward shares. Details are in the [Skywire Mainnet Rules Article](https://github.com/SkycoinProject/skywire-mainnet/blob/master/mainnet_rules.md).

*Please note that this guide includes separate instructions for Skybian images of v0.1.3 and versions below that.*

# Setup
The Skybian base image provides everything that's needed to run a visor on the hypervisor board.
The following four (4) steps are necessary to run a Skywire Visor on the hypervisor board:
- generate Skywire Visor config file
- obtain the hypervisor public key
- edit the Skywire Visor config file & add the hypervisor public key into 
- enable systemd service to start the Skywire Visor

Requirement to start, you must connect to the hypervisor board via SSH. You may use the regular terminal if you're on Linux/Mac or PuTTY if you're using Windows.

### Skywire Visor Config File
First, we need to create the Skywire Visor config file via
```
sudo /usr/bin/skywire-cli visor gen-config -o /etc/skywire-visor.json
```

### Obtain Hypervisor Public Key
Execute the following command to print the public key of the Skywire Hypervisor config file:
```
cat /etc/skywire-hypervisor.json | grep "public_key" | awk '{print substr($2,2,66)}'
```
It will return your hypervisor's public key, in this example we'll use: 
```
034dd65bb5b5c9335abc04f4000c9a969eaea0592ac9e0aadab6ca6e192c74b85a
```

Please note **your hypervisor public key** down - we are going to need it for editing the Skywire Visor config file.

### Skybian below v0.1.3 - Edit Skywire Visor Config File
You need to edit the Skywire Visor config file and add the public key of your hypervisor:
Open the file in editing mode via
```
sudo nano /etc/skywire-visor.json
```

What you're seeing is the Skywire visor file that's in JSON format. Please take the time to read up of strictly follow the next steps to not break the formatting.

Use your arrow keys to scroll down, you need to replace three (3) lines
```
"hypervisors": [],
"apps_path": "./apps",
"local_path": "./local",
```
with
```
"hypervisors": [ "replace_with_public_key_of_your_hypervisor" ],
"apps_path": "/usr/bin/apps",
"local_path": "/var/skywire-visor/apps",
```

In this example the public key of the hypervisor is `034dd65bb5b5c9335abc04f4000c9a969eaea0592ac9e0aadab6ca6e192c74b85a`
so the section should look as follows:
```
"hypervisors": [ "034dd65bb5b5c9335abc04f4000c9a969eaea0592ac9e0aadab6ca6e192c74b85a" ],
"apps_path": "/usr/bin/apps",
"local_path": "/var/skywire-visor/apps",
```
**It is absolutely crucial that you use your own hypervisor's public key!**

### Skybian v0.1.3 - Edit Skywire Visor Config File
You need to edit several lines of the new Skywire Visor config file and add the public key of your hypervisor:
Open the file in editing mode via
```
sudo nano /etc/skywire-visor.json
```

What you're seeing is the Skywire visor file that's in JSON format. Please take the time to read up of strictly follow the next steps to not break the formatting.
Skybian v0.1.3 requires you to replace multiple lines in the file. The following outlines every section that must be replaced.


#### Replace dmsgpty
```
"dmsgpty": {
		"port": 22,
		"authorization_file": "./dmsgpty/whitelist.json",
		"cli_network": "unix",
		"cli_address": "/tmp/dmsgpty.sock"
	},
```
with
```
"dmsgpty": {
		"port": 22,
		"authorization_file": "/var/skywire-visor/dsmgpty/whitelist.json",
		"cli_network": "unix",
		"cli_address": "/run/skywire-visor/dmsgpty/cli.sock"
	},
```

#### Replace transport
```
"transport": {
		"discovery": "http://transport.discovery.skywire.skycoin.com",
		"address_resolver": "http://address.resolver.skywire.skycoin.com",
		"log_store": {
			"type": "file",
			"location": "./transport_logs"
		},
		"trusted_visors": null
	},
```
with
```
"transport": {
		"discovery": "http://transport.discovery.skywire.skycoin.com",
		"address_resolver": "http://address.resolver.skywire.skycoin.com",
		"log_store": {
			"type": "file",
			"location": "/var/skywire-visor/transports"
		},
		"trusted_visors": null
	},
```

#### Replace launcher
```
"launcher": {
		"discovery": {
			"update_interval": "30s",
			"proxy_discovery_addr": "http://service.discovery.skycoin.com"
		},
		"apps": [
			{
				"name": "skychat",
				"args": [
					"-addr",
					":8001"
				],
				"auto_start": true,
				"port": 1
			},
			{
				"name": "skysocks",
				"auto_start": true,
				"port": 3
			},
			{
				"name": "skysocks-client",
				"auto_start": false,
				"port": 13
			},
			{
				"name": "vpn-server",
				"auto_start": false,
				"port": 44
			},
			{
				"name": "vpn-client",
				"auto_start": false,
				"port": 43
			}
		],
		"server_addr": "localhost:5505",
		"bin_path": "./apps",
		"local_path": "./local"
	},
```
with
```
"launcher": {
		"discovery": {
			"update_interval": "30s",
			"proxy_discovery_addr": "http://service.discovery.skycoin.com"
		},
		"apps": [
			{
				"name": "skychat",
				"args": [
					"-addr",
					":8001"
				],
				"auto_start": true,
				"port": 1
			},
			{
				"name": "skysocks",
				"auto_start": true,
				"port": 3
			},
			{
				"name": "skysocks-client",
				"args": [
					"-addr",
					":1080"
				],
				"auto_start": false,
				"port": 13
			},
			{
				"name": "vpn-server",
				"auto_start": false,
				"port": 44
			},
			{
				"name": "vpn-client",
				"auto_start": false,
				"port": 43
			}
		],
		"server_addr": "localhost:5505",
		"bin_path": "/usr/bin/apps",
		"local_path": "/var/skywire-visor/apps"
	},
```

#### Replace hypervisors
```
"hypervisors": [],
```
In this example the public key of the hypervisor is `034dd65bb5b5c9335abc04f4000c9a969eaea0592ac9e0aadab6ca6e192c74b85a`
so the section should look as follows:
```
"hypervisors": [
		"032a4a847d67c5d5ff03da000d9d3e4565aecdfb7c15a42029ff2340e53363335e"
	],
```

**It is absolutely crucial that you use your own hypervisor's public key!**

### Skywire Visor Systemd Service
Finally, you need to enable the systemd service to ensure that the Skywire Visor process is being started upon rebooting the board. Execute the following commands:
```
sudo systemctl enable skywire-visor.service
sudo systemctl start skywire-visor.service
```

That's it, you've just enabled a Skywire Visor running on the hypervisor board.

***

## Appendix
This section includes further details and file contents that are presumed in this guide.

### Systemd Service Files
The systemd service files are required to enable automatic restarting the of the defined service.

#### Skywire Hypervisor Systemd Service File
The file content of the Skybian image is as follows:
```
[Unit]
Description=Skywire Hypervisor
After=network.target

[Service]
Type=simple
User=root
Group=root
ExecStart=/usr/bin/skywire-hypervisor -c /etc/skywire-hypervisor.json
Restart=on-failure
RestartSec=20
TimeoutSec=30

[Install]
WantedBy=multi-user.target
```

In case you want to manually create the file, simply execute

```
sudo nano /etc/systemd/system/skywire-hypervisor.service
```

to open a file editor and then paste the content and save via `ctrl + x` and confirm the changes with `y`.

### Skywire Visor Systemd Service File
```
[Unit]
Description=Skywire Visor
After=network.target

[Service]
Type=simple
User=root
Group=root
ExecStart=/usr/bin/skywire-visor /etc/skywire-visor.json
Restart=on-failure
RestartSec=20
TimeoutSec=30

[Install]
WantedBy=multi-user.target
```

In case you want to manually create the file, simply execute

```
sudo nano /etc/systemd/system/skywire-visor.service
```

to open a file editor and then paste the content and save via `ctrl + x` and confirm the changes with `y`.