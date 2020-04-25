# Run Skywire Visor on manager board

*Disclaimer: this guide includes secretkeys of the config files. Normally, you should never share those with anybody. The usage of this guide has not yet been verified! Please wait until it's usage is confirmed to be working properly.*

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
The following four (4) steps are necessary to run a Skywire Visor on the hypervisor board:
- generate Skywire Visor config file
- obtain the hypervisor public key
- edit the Skywire Visor config file & add the hypervisor public key into 
- enable systemd service to start the Skywire Visor

Requirement to start, you must connect to the hypervisor board via SSH. You may use the regular terminal if you're on Linux/Mac or PuTTY if you're using Windows.

### Skywire Visor Config File
First, we need to create the Skywire Visor config file via
```
/usr/bin/skywire-cli visor gen-config -o /etc/skywire-visor.json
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

### Edit Skywire Visor Config File
You need to edit the Skywire Visor config file and add the public key of your hypervisor:
Open the file in editing mode via
```
nano /etc/skywire-visor.json
```

Use your arrow keys to scroll down, you need to replace three (3) lines
```
"hypervisors": [],
"apps_path": "./apps",
"local_path": "./local",
```
with
```
"hypervisors": [
        {
                "public_key": "replace_with_public_key_of_your_hypervisor"
        }
],
"apps_path": "/usr/bin/apps",
"local_path": "/var/skywire-visor/apps",
```

In this example the public key of the hypervisor is `034dd65bb5b5c9335abc04f4000c9a969eaea0592ac9e0aadab6ca6e192c74b85a`
so the section should look as follows:
```
"hypervisors": [
        {
            "public_key": "034dd65bb5b5c9335abc04f4000c9a969eaea0592ac9e0aadab6ca6e192c74b85a" 
        }
],
"apps_path": "/usr/bin/apps",
"local_path": "/var/skywire-visor/apps",
```
**It is absolutely crucial that you use your own hypervisor's public key!**

### Skywire Visor Systemd Service
Finally, you need to enable the systemd service to ensure that the Skywire Visor process is being started upon rebooting the board. Execute the following commands:
```
systemctl enable skywire-visor.service
systemctl start skywire-visor.service
```

That's it, you've just enabled a Skywire Visor running on the hypervisor board.