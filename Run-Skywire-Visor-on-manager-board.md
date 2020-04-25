# Run Skywire Visor on manager board

*Disclaimer: this guide includes secretkeys of the config files. Normally, you should never share those with anybody.*

### Table Of Content

- [Introduction](#introduction)
- [Setup](#setup)
   - [Skywire Visor Config File](#skywire-visor-config-file)
   - [Obtain Hypervisor Public Key](#obtain-hypervisor-public-key)
   - [Edit Skywire Visor Config File](#edit-skywire-visor-config-file)
   - [Skywire Visor Systemd Service](#skywire-visor-systemd-service)

***

## Introduction
This guide instructs you how to run a Skywire Visor on the hypervisor board (manager board) created by the [Skyimager](https://github.com/SkycoinProject/skywire-mainnet/wiki/Skyimager-User-Guide).
The Skyimager lets you choose between running the hypervisorUI locally on your personal computer or on the manager board. If you chose to run the hypervisorUI locally, then this guide is of no particular use for you with respect to your rewards.

Users, that chose to run the hypervisorUI on the hypervisor board might want to enable running another Skywire Visor on the hypervisor board.
This is due to the fact, that DIY user are required to have 8 running visors to obtain the full reward shares. Details are in the [Skywire Mainnet Rules Article](https://github.com/SkycoinProject/skywire-mainnet/blob/master/mainnet_rules.md).

# Setup
The Skybian base image provides everything that's needed to run a visor on the hypervisor board.
The following three (3) steps are necessary to run a Skywire Visor on the hypervisor board:
- generate Skywire Visor config file
- obtain the hypervisor public key
- edit the Skywire Visor config file & add the hypervisor public key into 
- enable systemd service to start the Skywire Visor

Requirement to start, you must connect to the hypervisor board via SSH. You may use the regular terminal if you're on Linux/Mac or PuTTY if you're using Windows.

### Skywire Visor Config File
First, we need to create the Skywire Visor config file via
```
skywire-cli visor gen-config
```

Next, rename & move it to the /etc/ directory via
```
mv skywire-config.json /etc/skywire-visor.json
```

### Obtain Hypervisor Public Key
Execute the following command to print the Skywire Hypervisor config file:
```
cat /etc/skywire-hypervisor.json
```
It will looks as follows:
```
{
	"public_key": "034dd65bb5b5c9335abc04f4000c9a969eaea0592ac9e0aadab6ca6e192c74b85a",
	"secret_key": "daab8acb3eaaf26ad91de99aee6f92af7cf5637bfa4a639b35a7750e15de77fb",
	"db_path": "/var/skywire-hypervisor/users.db",
	"enable_auth": true,
	"cookies": {
		"hash_key": "37bffc4f222d449ea621d9354015430a05586ae39815478935fe348db65fde497805a1e7a143c8d3eff8acb80c5ea98c393c4d89e7b289463a06cd7f7baa0c27",
		"block_key": "48151b88fbd8f892331e1aa1baee4c7edca000e89d7343a1662753764c22c320",
		"expires_duration": 43200000000000,
		"path": "/",
		"domain": ""
	},
	"dmsg_discovery": "http://dmsg.discovery.skywire.skycoin.com",
	"dmsg_port": 46,
	"http_addr": ":8000",
	"enable_tls": false,
	"tls_cert_file": "/etc/skywire-hypervisor/cert.pem",
	"tls_key_file": "/etc/skywire-hypervisor/key.pem"

``` 
In it, you'll find the public key of the hypervisor up top: 
```
"public_key": "034dd65bb5b5c9335abc04f4000c9a969eaea0592ac9e0aadab6ca6e192c74b85a",
```

Please note **your hypervisor public key** down - we are going to need it for editing the Skywire Visor config file.

### Edit Skywire Visor Config File
You need to edit the Skywire Visor config file and add the public key of your hypervisor:
Open the file in editing mode via
```
nano /etc/skywire-visor.json
```

Use your arrow keys to scroll down, you need to replace the line
```
"hypervisors": [],
```
with
```
"hypervisors": [
        {
                "public_key": "replace_with_public_key_of_your_hypervisor",
                "address": ""
        }
],
```

In this example the public key of the hypervisor is `034dd65bb5b5c9335abc04f4000c9a969eaea0592ac9e0aadab6ca6e192c74b85a`
so the section should look as follows:
```
"hypervisors": [
        {
                "public_key": "034dd65bb5b5c9335abc04f4000c9a969eaea0592ac9e0aadab6ca6e192c74b85a",
                "address": ""
        }
],
```
**It is absolutely crucial that you use your own hypervisor's public key!**

### Skywire Visor Systemd Service
Finally, you need to enable the systemd service to ensure that the Skywire Visor process is being started upon rebooting the board. Execute the following commands:
```
systemctl enable skywire-visor.service
systemctl start skywire-visor.service
```

That's it, you've just enabled a Skywire Visor running on the hypervisor board.