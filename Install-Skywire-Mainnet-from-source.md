# Skywire Mainnet installation from source

### Table Of Content

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Systemd Services](#systemd-services)
- [Configure initial lunch](#configure-initial-lunch)
- [Enhancement](#enhancement)


***

## Introduction

This guide is intended to be used to install the skywire mainnet from source using the compiled packages from [Swywire Mainnet Releases](https://github.com/SkycoinProject/skywire-mainnet/releases)

This guide will outline the steps that need to be taken in order to install and use the systemd services for an automated restart of the skywire services after a reboot of the board alongside the needed prerequisites of some SBCs models like the Raspberry PI in order to complete this guide.


## Prerequisites

In order to install skywire mainnet you need to make sure you have the following prerequisites done:

 - Armbian or Raspbian was flashed on the SD card of the board, you can find here the [Armbian image](https://www.armbian.com/download/) suited for you specific board or the latest [Raspbian image](https://www.raspberrypi.org/downloads/raspbian/).

 - For the Raspberry Pi boards and extra step needs to be taken to enable the SSH and that’s creating an empty file named `SSH.txt` on the `/boot` partition after flashing the image and before inserting in the board. 

 - The board was powered on after writing the image on the SD card.

 - The board is connected to your router via the ETH port and the IP that was assigned to it is known, to find the IP of the board check your router on the DHCP Lease page or use an IP scanner tool like Nmap or IP Scanner.


## Installation

The board that was used in creating this guide is a Raspberry Pi but the next steps can be done on other board types as well if the previous prerequisites were done.

Logon the raspberry pi using putty, if you are on Windows. Or if you are a MAC or Linux user, use the `ssh` command like `ssh pi@YOURBOARDIP`, where `YOURBOARDIP` is the IP of your board. The default username and password for Raspbian is `pi/raspberry` for Armbian is `root/1234`.

First thing you need to do is to create the appropriate folders `/var/skywire-hypervisor`, `/var/skywire-hypervisor` and a temp folder in `/tmp` `/tmp/bin`:

	sudo mkdir -p /var/skywire-hypervisor
	
	sudo mkdir -p /etc/skywire-hypervisor
	
	sudo mkdir -p /tmp/bin
	
Now download the latest version of the skywire-mainnet package using the following command in the `/tmp` folder.

_NOTICE that for different architecture boards you need to download the appropriate package build, for example on Raspberry we need the `...linux-arm.tar.gz` while on an Orange Pi PC2 we will need `...linux-arm64.tar.gz` file. If you are unsure on what architecture your board is, ask in [Skywire Mainnet](https://t.me/skywire) channel on Telegram._

	sudo wget -c https://github.com/SkycoinProject/skywire-mainnet/releases/download/v0.2.4-test-55015ac/skywire-v0.2.4-test-55015ac-linux-arm.tar.gz -O /tmp/skywire.tar.gz

Extract the downloaded package in the `/tmp/bin` folder we created earlier and remove the unnecessary files

	sudo tar xvzf /tmp/skywire.tar.gz -C /tmp/bin

	sudo rm -rf /tmp/bin/*.md

Rename the `hypervisor` binary to `skywire-hypervisor`:

	sudo mv /tmp/bin/hypervisor /tmp/bin/skywire-hypervisor

Copy the extracted files from `/tmp/bin/` to `/usr/bin/`:
	
	sudo cp -rf /tmp/bin/* /usr/bin/

Now we start generating the hypervisor and visor config files and adjusting them. First, we will generate the hypervisor config:

	sudo /usr/bin/skywire-hypervisor gen-config -o /etc/skywire-hypervisor.json

By default, the authentication on the hypervisor UI is disabled so we will enable it by:

	sudo sed -i 's+"enable_auth": false+"enable_auth": true+g' /etc/skywire-hypervisor.json
	
	sudo sed -i 's+.*"db_path".*+"db_path": "/var/skywire-hypervisor/users.db",+' /etc/skywire-hypervisor.json

The second command from above just specifies a new path where the `users.db` file should be and thats in `/var/skywire-hypervisor/`.

Also, the TLS is disabled by default which can be enabled for secure HTTP if you want but this will be covered in the Enhancement part of this guide.

Moving on to the visor config you must first know that the hypervisor board was not intended to run also the visor process but you can do so or you can choose to run the hypervisor locally on your PC as explained here.

_NOTICE that the following steps should be done on all visor boards and also on the hypervisor board if you choose to run them alongside same board. The previous two steps are intended only to be run on the hypervisor board._

Generating the visor config file should be done using this command:

	sudo /usr/bin/skywire-cli visor gen-config -o /etc/skywire-visor.json
	
Now you need to add on each visor config file the hypervisor public key they are connected to in order for you to see them in the hypervisor UI.

To hypervisor key you can find it in the hypervisor config file by doing a `cat` on it and it should be located right at the beginning of the file marked as `public_key`, see the picture below.

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/hypervisor-key.png)

Or use this command to print out the key:

	cat /etc/skywire-hypervisor.json | grep "public_key" | awk '{print substr($2,2,66)}'

Now that you have it lets add it to the visor config file using:

	sudo sed -i 's/"hypervisors".*/"hypervisors": [{"public_key": "PUT YOUR HYPERVISOR KEY HERE"}],/' /etc/skywire-visor.json

Where `PUT YOUR HYPERVISOR KEY HERE` is your hypervisor key, here is an example of how the command should look like when the key is added to it.

	sudo sed -i 's/"hypervisors".*/"hypervisors": [{"public_key": "03cde1e8e494e8c442e320d1477105fae5815861e8b07977ccd8492185e0053950"}],/' /etc/skywire-visor.json

The installation and configuration is now done so let's add the systemd services so the hypervisor or visor processes can start automatically if the board reboots.


## Systemd Services

Now that we have our hypervisor and visors all set up let’s get the systemd services. The services are provided in the skybian image so that's where we will get them from.

If you are running the visor on the hypervisor board you will need both systemd services, the one for hypervisor `skywire-hypervisor.service` and also the one for the visor `skywire-visor.service`. 

For the standalone visor boards just get the visor systemd service `skywire-visor.service`.

Get the `skywire-hypervisor.service` systemd service:

	sudo wget -c https://raw.githubusercontent.com/SkycoinProject/skybian/develop/static/skywire-hypervisor.service -O /etc/systemd/system/skywire-hypervisor.service

Get the `skywire-visor.service` systemd service:

	sudo wget -c https://raw.githubusercontent.com/SkycoinProject/skybian/develop/static/skywire-visor.service -O /etc/systemd/system/skywire-visor.service
	
Enable the systemd services, keep in mind if you are running also the visor on the hypervisor board you need to enable them both on that board.

Enable the `skywire-hypervisor.service` systemd service:

	sudo systemctl daemon-reload
	
	sudo systemctl enable skywire-hypervisor.service

Enable the `skywire-visor.service` systemd service:

	sudo systemctl daemon-reload
	
	sudo systemctl enable skywire-visor.service

Run the systemd services, once more i remind you that if you are running also the visor on the hypervisor board you need to start them both.

Start the `skywire-hypervisor.service` systemd service:

	sudo systemctl start skywire-hypervisor.service

Start the `skywire-visor.service` systemd service:
	
	sudo systemctl start skywire-visor.service
	
Other usage of the systemd services is to restart them using for example `sudo systemctl restart skywire-hypervisor.service` or `sudo systemctl restart skywire-visor.service`


## Configure initial lunch

After we started the hypervisor and visors services, we will open the hypervisor UI and configure our password that we want to set for it.

Open the UI by visiting the hypervisor board IP on port 8000 in a web browser, my IP being `192.168.1.10` i will have to put in the browser `http://192.168.1.10:8000` or if you configured also the TLS you will need to use `https` instead of `http` as `https://192.168.1.10:8000`.

Once the UI shows in our browser select the `Configure initial lunch` found just below the password field. This will open a pop-up where you put the desired password and confirm with `Set password`

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/conf-init-lunch.png)

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/setpasswdinit.png)

Once the password has been set just login the UI with the new password.

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/setpasswdsuccess.png)


## Enhancement

### Enable TLS

Before enabling the TLS in the hypervisor config file first we need to generate a certificate for the hypervisor.

Download the `generate.sh` script and the `certificate.cnf` configuration file to `/tmp`.

	sudo wget -c https://raw.githubusercontent.com/SkycoinProject/skywire-mainnet/master/static/skywire-manager-src/ssl/generate.sh -O /tmp/generate.sh

	sudo wget -c https://raw.githubusercontent.com/SkycoinProject/skywire-mainnet/master/static/skywire-manager-src/ssl/certificate.cnf -O /tmp/certificate.cnf

Adjust the `generate.sh` script to generate the certificate in `/etc/skywire-hypervisor` folder

	sudo nano /tmp/generate.sh

Replace `server.key` with `/etc/skywire-hypervisor/key.pem` and `server.crt` with `/etc/skywire-hypervisor/cert.pem`, no the script should look like this.

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/tlskey.png)

Save it using `CTRL+x`, type `Y` and press the `ENTER` key.

Optionally you can check and adjust the `certificate.cnf` config file to change the Country Sate and other information. For example, i've ajust it like:

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/certconf.png)

Change the permissions of the scripts so it can be executed.

	sudo chmod +x /tmp/generate.sh

Execute the script.

	cd /tmp

	sudo ./generate.sh

Now that we have our certificate, let's enable TLS in the hypervisor config file

	sudo sed -i 's+"enable_tls": false,+"enable_tls": true,+g' /etc/skywire-hypervisor.json
	
	sudo sed -i 's+"tls_cert_file": "",+"tls_cert_file": "/etc/skywire-hypervisor/cert.pem",+g' /etc/skywire-hypervisor.json
	
	sudo sed -i 's+"tls_key_file": ""+"tls_key_file": "/etc/skywire-hypervisor/key.pem"+g' /etc/skywire-hypervisor.json
	
After you enabled it, restart the hypervisor service using:

	sudo systemctl restart skywire-hypervisor.service
	
Now open the hypervisor UI using https

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/httpsui.png)
