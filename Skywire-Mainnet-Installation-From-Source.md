# Skywire Mainnet Installation from Source

### Table Of Contents

- [Skywire Mainnet Installation From Source](#skywire-mainnet-installation-from-source)
    - [Table Of Contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
      - [Hypervisor Board](#hypervisor-board)
      - [All Boards](#all-boards)
  - [Systemd Services](#systemd-services)
  - [Configure Initial Launch](#configure-initial-launch)
  - [Enhancement](#enhancement)
    - [Enable TLS](#enable-tls)


***

## Introduction

This guide is intended to be used for installing the Skywire Mainnet software from source using the compiled packages provided at [Skywire Mainnet Releases](https://github.com/SkycoinProject/skywire-mainnet/releases)

Furthemore, instructions on how to setup the systemd services are included. The systemd services for the Skywire Hypervisor and the Skywire Visor respectively ensure that the processes start automatically
after rebooting the board, or in the unlikely case that the process might've crashed.

We also outline some necessary prerequisites for some SBCs (single board computer) models like the Raspberry Pi for this guide.

*We used a Raspberry Pi to create this guide but all steps can be done on other board types as well if the prerequisites are guaranteed.*

## Prerequisites

In order to install Skywire Mainnet you need ensure that the following prerequisites are present:

 - Armbian or Raspbian has been flashed on the micro SD card of the board. You can find the [Armbian image here](https://www.armbian.com/download/) and the latest [Raspbian image here](https://www.raspberrypi.org/downloads/raspbian/).
 - To enable SSH on Raspbian, an extra step is necessary: creating an empty file named `SSH.txt` on the `/boot` partition after flashing the Raspbian image on the micro SD card. Only once that's done must the micro SD card be inserted into the board. 
 - The board is running properly using either the Armbian or Raspbian image.
 - The board is connected to a router/switch within your home network + the board's IP address is known. You can use the DHCP lease page of your router or an IP subnet scan tool like [Nmap/Zenmap](https://nmap.org/zenmap/) or [IP scanner](https://www.advanced-ip-scanner.com/)  etc. to obtain the board's IP address.


## Installation

Log into your board via SSH using either [PuTTY](https://www.putty.org/) if you're using Windows, or the regular terminal if you're a Mac/Linux user.

The terminal command to use SSH for Mac/Linux users is: `ssh username@YOURBOARDIP`:
- where `YOURBOARDIP` must be replaced with the previously obtained IP of your board.
- and `username` must be replaced with the actual username: the default username and password for Raspbian is `pi` (password `raspberry`) and for Armbian it's `root` (password `1234`).

First thing you need to do is to create the folders `/var/skywire-hypervisor`, `/var/skywire-hypervisor` and a temp folder in `/tmp` `/tmp/bin`:
```bash
	sudo mkdir -p /var/skywire-hypervisor
	
	sudo mkdir -p /etc/skywire-hypervisor
	
	sudo mkdir -p /tmp/bin
```

Next, download the latest version of the skywire-mainnet package using the following command in the `/tmp` folder.

_NOTICE that for different architecture boards you need to download the appropriate package build, for example on Raspberry Pi we need the `...linux-arm.tar.gz` while on an Orange Pi PC2 we would need `...linux-arm64.tar.gz` file. If you are unsure on what architecture your board is based on, please ask in the [Skywire Mainnet](https://t.me/skywire) channel on Telegram._
```bash
	sudo wget -c https://github.com/SkycoinProject/skywire-mainnet/releases/download/v0.2.3/skywire-v0.2.3-linux-arm.tar.gz -O /tmp/skywire.tar.gz
```
Extract the downloaded package in the `/tmp/bin` folder and remove the unnecessary files:
```bash
	sudo tar xvzf /tmp/skywire.tar.gz -C /tmp/bin

	sudo rm -rf /tmp/bin/*.md
```
Rename the `hypervisor` binary to `skywire-hypervisor`:
```bash
	sudo mv /tmp/bin/hypervisor /tmp/bin/skywire-hypervisor
```
Copy the extracted files from `/tmp/bin/` to `/usr/bin/`:
```bash
	sudo cp -rf /tmp/bin/* /usr/bin/
```

#### Hypervisor Board
*Perform these steps ONLY on the hypervisor board.*

The next step is to generate the hypervisor and visor config files and adjust them accordingly. 
First, we will generate the hypervisor config:
```bash
	sudo /usr/bin/skywire-hypervisor gen-config -o /etc/skywire-hypervisor.json
```
By default, the authentication on the hypervisor UI is disabled so we will enable it by:

```bash
	sudo sed -i 's+"enable_auth": false+"enable_auth": true+g' /etc/skywire-hypervisor.json
	
	sudo sed -i 's+.*"db_path".*+"db_path": "/var/skywire-hypervisor/users.db",+' /etc/skywire-hypervisor.json
```
The second command from above simply specifies a new path where the `users.db` file should be located in(`/var/skywire-hypervisor/`).

Also, TLS is disabled by default which can be enabled for secure HTTP. The details are covered in the [Enhancement](#enhancement) section of this guide.

The intented purpose of the hypervisor board is to only run the hypervisor and NOT the visor. Running a Skywire visor process along the Skywire Hypervisor is possible but it depends whether you want to:
- [run the the hypervisor on one of your boards](https://github.com/SkycoinProject/skywire-mainnet/wiki/Run-HypervisorUI-on-manager-board)
- or [run the hypervisor locally on your personal computer](https://github.com/SkycoinProject/skywire-mainnet/wiki/Run-HypervisorUI-on-local-machine) thus gaining access to your nodes from anywhere in the world.

The following steps include notes if you've chosen to run the visor process along with the hypervisor process on one of your boards.


#### All Boards
*Perform these steps on all of your boards.*

Generate the visor config file:
```bash
	sudo /usr/bin/skywire-cli visor gen-config -o /etc/skywire-visor.json
```
Add the hypervisor public key to each visor config file. This is necessary to that the boards connect to the hypervisor and appear in the hypervisor UI.

The hypervisor public key can be found in the hypervisor config file. Simply print it using the `cat` command (`cat skywire-hypervisor.json`). The public key should be located right at the beginning of the file marked via `public_key`, looking as follows

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/hypervisor-key.png)

Alternatively, you can simply perform the following command
```bash
	cat /etc/skywire-hypervisor.json | grep "public_key" | awk '{print substr($2,2,66)}'
```
Copy this public key and paste it in to the visor config files.
```bash
	sudo sed -i 's/"hypervisors".*/"hypervisors": [{"public_key": "PUT YOUR HYPERVISOR KEY HERE"}],/' /etc/skywire-visor.json
```
Where `PUT YOUR HYPERVISOR KEY HERE` is your hypervisor key.

Here is an example of how the command should look like when the key is added to it.
```bash
	sudo sed -i 's/"hypervisors".*/"hypervisors": [{"public_key": "03cde1e8e494e8c442e320d1477105fae5815861e8b07977ccd8492185e0053950"}],/' /etc/skywire-visor.json
```

That's it, the installation and configuration is done. The next step is to create & enable the systemd services so that the hypervisor & visor processes start automatically upon reboot.


## Systemd Services

Now that we have our hypervisor and visors all set up, we have to continue with the systemd services. Since the systemd service files are included in the skybian image, we'll use it as source to download them.

_Please note:_
- If you are running the visor on the hypervisor board you will need both systemd services, one for the skywire-hypervisor (`skywire-hypervisor.service`) and one for the skywire-visor (`skywire-visor.service`). 
- Standalone skywire-visor boards should just configure the skywire-visor's systemd service `skywire-visor.service`.

Get the `skywire-hypervisor.service` systemd service:
```bash
	sudo wget -c https://raw.githubusercontent.com/SkycoinProject/skybian/develop/static/skywire-hypervisor.service -O /etc/systemd/system/skywire-hypervisor.service
```
Get the `skywire-visor.service` systemd service:
```
	sudo wget -c https://raw.githubusercontent.com/SkycoinProject/skybian/develop/static/skywire-visor.service -O /etc/systemd/system/skywire-visor.service
```

Next, we need to enable the systemd service(s); make sure to enable both the skywire-hypervisor and the skywire-visor service on your skywire-hypervisor board and only the skywire-visor service on any standalone skywire-visor board.

Enable the `skywire-hypervisor.service` systemd service:
```bash
	sudo systemctl daemon-reload
	
	sudo systemctl enable skywire-hypervisor.service
```
Enable the `skywire-visor.service` systemd service:
```bash
	sudo systemctl daemon-reload
	
	sudo systemctl enable skywire-visor.service
```
Next, we need to start the systemd service(s); same reminder as in the previous step: make sure to start both the skywire-hypervisor and the skywire-visor service on your skywire-hypervisor board and only the skywire-visor service on any standalone skywire-visor board.

Start the `skywire-hypervisor.service` systemd service:
```bash
	sudo systemctl start skywire-hypervisor.service
```
Start the `skywire-visor.service` systemd service:
```bash
	sudo systemctl start skywire-visor.service
```

Restarting the services, if necessary. can be accomplished using the following commands:
- for the skywire-hypervisor, use:
```bash
sudo systemctl restart skywire-hypervisor.service
```
and for the skywire-visor, use:
```bash
sudo systemctl restart skywire-visor.service
```


## Configure Initial Launch

After starting the skywire-hypervisor and skywire-visors services, we will open the hypervisor UI and configure the password that we want to use to login.

Open the UI by visiting the hypervisor's board IP on port 8000 in a web browser tab. If your hypervisor's board IP would be `192.168.1.10` you'd have to enter `http://192.168.1.10:8000` in the browser tab. Special note regarding the skywire-hypervisor TLS configuration: use `https` instead of `http`, sp `https://192.168.1.10:8000`.

Once the UI shows up, select the `Configure Initial Launch` found just below the password field. This will open a pop-up where you can enter your individual password; confirm the changes `Set password`

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/conf-init-lunch.png)

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/setpasswdinit.png)

Once the password has been set you can simply login to the hypervisorUI using the new password.

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/setpasswdsuccess.png)


## Enhancement

### Enable TLS

Before enabling TLS in the skywire-hypervisor config file, we need to generate a certificate for the hypervisor.

Download the `generate.sh` script and the `certificate.cnf` configuration file to `/tmp`.
```bash
sudo wget -c https://raw.githubusercontent.com/SkycoinProject/skywire-mainnet/master/static/skywire-manager-src/ssl/generate.sh -O /tmp/generate.sh

sudo wget -c https://raw.githubusercontent.com/SkycoinProject/skywire-mainnet/master/static/skywire-manager-src/ssl/certificate.cnf -O /tmp/certificate.cnf
```
Adjust the `generate.sh` script to generate the certificate in `/etc/skywire-hypervisor` folder
```bash
	sudo nano /tmp/generate.sh
```
Replace `server.key` with `/etc/skywire-hypervisor/key.pem` and `server.crt` with `/etc/skywire-hypervisor/cert.pem`; the script should look like this:

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/tlskey.png)

Save it using `CTRL+x`, type `Y` and press the `ENTER` key.

Optionally, you can check and adjust the `certificate.cnf` config file to change the Country State and some other information. For example, we've adjusted it as follows:

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/certconf.png)

Lastly, change the permissions of the scripts to enable its execution:
```bash
	sudo chmod +x /tmp/generate.sh
```
 Execute the script.
```bash
	cd /tmp

	sudo ./generate.sh
```
Now that we have our certificate, let's enable TLS in the hypervisor config file
```bash
	sudo sed -i 's+"enable_tls": false,+"enable_tls": true,+g' /etc/skywire-hypervisor.json
	
	sudo sed -i 's+"tls_cert_file": "",+"tls_cert_file": "/etc/skywire-hypervisor/cert.pem",+g' /etc/skywire-hypervisor.json
	
	sudo sed -i 's+"tls_key_file": ""+"tls_key_file": "/etc/skywire-hypervisor/key.pem"+g' /etc/skywire-hypervisor.json
```
After you enabled it, restart the hypervisor service using:
```bash
	sudo systemctl restart skywire-hypervisor.service
```
Now, please open the hypervisor UI using https:

![start_window](https://github.com/asxtree/User-Manuals/blob/master/Skywire/httpsui.png)
