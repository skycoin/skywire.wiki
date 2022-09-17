<details><summary>

## Installing Skywire as a Package

</summary>
<hr>

Using a package of skywire allows the package manager to handle the installation and updates.

This guide will always reflect the latest / current procedure for package installation and updating.

<details><summary>

#### APT repository

</summary>
<hr>

Skywire is available to install as a package on .deb based linux distros from the apt repo at [https://deb.skywire.skycoin.com](https://deb.skywire.skycoin.com) using the <code>apt</code> command on .deb based linux distros<br><br>
Pre-release and release candidate packages are made available from the apt repo at [https://deb.skywire.dev](https://deb.skywire.dev)<br><br>
Configuring the package repository in the software sources allows packages provided by the APT repo to be updated with the rest of the system software as new versions become available or revisions to packaging and scripts are made (i.e. minor release).
</details>
<details><summary>

#### AUR repository

</summary>
<hr>

the [skycoin/AUR](https://github.com/skycoin/AUR) contains builds for both the debian and archlinux packages.<br><br>
This repo is a collection of [AUR](aur.archlinux.org) repositories.<br><br>
Several types of build for skywire are maintained there.<br><br>
The skywire or skywire-bin package can be built and installed from the AUR with tools such as <code>yay</code>

</details>

<hr>
</details>

<!-- MarkdownTOC autolink="true" bracket="round" levels="1,2,3" -->
- [0) One-line installation via apt](#1-download-and-install-the-apt-repository-configuration-and-signing-key)
- [1) Repository Configuration & Signing Key](#1-download-and-install-the-apt-repository-configuration-and-signing-key)
- [2) Resync package database](#2-resync-the-package-database)
- [3) install skywire](#3-install-skywire)
- [4) Remote Hypervisor](#4-remote-hypervisor-configuration)
- [5) Enabling the VPN Server](#5-enable-vpn-server)
- [6) Enable Public Visor](#6-enable-public-visor)
- [7) Updating](#7-updating)
- [8) Troubleshooting](#8-troubleshooting)
- [9) Uninstalling](#9-uninstalling)
- [10) Using `dpkg`](#10-using-dpkg)
- [11) Automatic Updates](#11-automatic-updates)
- [12) Support and Issue Reporting](#12-support-and-issue-reporting)
- [13) Debug logging endpoint](#13-debug-logging-endpoint)
- [Archlinux](#arch-based-systems--endeavouros--manjaro-)
<!-- /MarkdownTOC -->

#### 0) One-line installation via apt
steps 1, 2, and 3 are accomplished by the following command

<details><summary>

```
sudo dpkg -i $(curl https://deb.skywire.skycoin.com/archive/skybian-$(dpkg --print-architecture).deb -o skybian-$(dpkg --print-architecture).deb && echo -e skybian-$(dpkg --print-architecture).deb) && rm skybian-*.deb && install-skywire
```

_proceed to step [4](#4-remote-hypervisor-configuration)_
</summary>
<hr>

![one line skywire installation via apt](https://user-images.githubusercontent.com/36607567/190867086-c95cc9e6-0ac4-4413-a6e9-7a419c0dd0b9.gif)

</details>



<details><summary>

#### 1) Download and install the apt repository configuration and signing key

```
curl https://deb.skywire.skycoin.com/archive/skybian-$(dpkg --print-architecture).deb -o skybian-$(dpkg --print-architecture).deb
sudo dpkg -i skybian-*.deb
rm skybian-*.deb
```

</summary>
<hr>

Installing the skybian package will allow skywire to be installed or updated with `apt`

**This has already been done in the skybian images (>v1.0.0)**

<details><summary><b>Important note about previous configuations</b></summary>
<hr>

### Previously, the APT repo was configured in `/etc/apt/sources.list`

This is no longer recommended; as the skybian package provides both the repository configuration and the signing key.

If you have previously configured the skycoin APT repo in `/etc/apt/sources.list`, installing the skybian package will cause an updating conflict, as the repository will seem to be configured twice.

It's recommended to remove the configuration from `/etc/apt/sources.list` and use the skybian package to accomplish this configuration.
</details>

<details><summary><b>Testing repository configuration</b></summary>
<hr>

```
curl https://deb.skywire.dev/archive/skybian-$(dpkg --print-architecture).deb -o skybian-$(dpkg --print-architecture).deb
sudo dpkg -i skybian-*.deb
rm skybian-*.deb
```

</details>


</details>
<hr>
<details><summary>

#### 2) Resync the package database


```
sudo apt update
```

</summary>
<hr>


![apt_update](https://user-images.githubusercontent.com/36607567/153953668-2e888c20-fddd-4fe8-8952-70996ca1f0a0.png)


</details>
<hr>
<details><summary>

#### 3) Install skywire
<details><summary>

```
sudo apt install skywire-bin
```
</summary>
<hr>

![apt_install_skywire-bin-0 6 0](https://user-images.githubusercontent.com/36607567/153953919-aa7d0cd9-cb70-4d7d-a6d4-d3fa88c3c601.png)

</summary>
<hr>

**Note: The default config from skybian was used automatically if it existed**

<details><summary>To use keys from a previous config:</summary>
<hr>

* place the config file at `/etc/skywire-config.json`
* remove any existing config which was generated by installing the package: `rm /opt/skywire/skywire.json`
* then run: `skywire-autoconfig`
<hr>
</details>

Skywire is now installed and a hypervisor configuration is generated by default.

<details><summary>Controlling skywire with systemd services</summary>
<hr>

Until recently, <code>skywire.service</code> was started by default upon installation of the skywire package.

This was an atypical behavior, for a package to start it's own service.

If you have installed skywire and it isn't running; start the skywire systemd service

```
sudo systemctl start skywire
```

one may simultaneously start and enable the service to start on boot:

```
sudo systemctl enable --now skywire
```

updating skywire from this point (outside of the skyminer) will not change the running state of any service; except to restart it.

The previous behavior, starting the service on installation or updates, has been maintained for the skybian installation by use of the environmental variable `SKYBIAN=true`

<hr>
</details>

Navigate to the hypervisor UI via one of the links which printed out in the terminal to ensure it worked as expected.

All additional configuration is optional

</details>
<hr>
<details><summary>

#### 4) Remote Hypervisor Configuration
<details><summary>

Assuming the previous steps have been completed on more than one machine, provide the public key of the hypervisor as an argument to the `skywire-autoconfig` command

```
skywire-autoconfig 924b125136a9eeac0ceb079005846e02500d26129e073ef0d913bcd364795e8377
```

</summary>
<hr>

![remote_hypervisor-0 6 0](https://user-images.githubusercontent.com/36607567/153953883-b36c9f87-f1c1-4034-bb56-364a66819984.png)
<hr>
</details>

</summary>
<hr>


To subsequently reset to a local hypervisor configuration and remove any remote hypervisors
```
skywire-autoconfig 0
```

To reset both local and remote hypervisor configurations
```
skywire-autoconfig 1
```

</details>
<hr>
<details><summary>

#### 5) Enable VPN server
<details><summary>

```
sudo VPNSERVER=1 skywire-autoconfig
```
</summary>
<hr>

![image](https://user-images.githubusercontent.com/36607567/161843610-8ac5be2f-4ad1-451b-a91c-f2b55de48da8.png)
<hr>
</details>

</summary>
<hr>

**Note: the VPN server is enabled in this way for the new skybian images**

The VPN server will be enabled by the `skywire-autocofig` script if `VPNSERVER=1`

To enable the VPN server persistently via skywire-autoconfig, execute the following commands:
```
echo "export VPNSERVER=1" | sudo tee -a /etc/profile.d/skyenv.sh
sudo skywire-autoconfig
```

In this way, the VPN server will not be disabled by updating skywire or re-running `sudo skywire-autoconfig` as it would have been

[Full list of envs used by skywire-autoconfig](https://github.com/skycoin/AUR/wiki/skywire-bin)

</details>
<hr>
<details><summary>

#### 6) Enable Public Visor

```
sudo VISORISPUBLIC=1 skywire-autoconfig
```

</summary>
<hr>


The visor will be configured as "public" by the `skywire-autocofig` script if `VISORISPUBLIC=1`

To enable the VPN server persistently via skywire-autoconfig, execute the following commands:
```
echo "export VISORISPUBLIC=1" | sudo tee -a /etc/profile.d/skyenv.sh
sudo skywire-autoconfig
```

In this way, the VPN server will not be disabled by updating skywire or re-running `sudo skywire-autoconfig` as it would have been

[Full list of envs used by skywire-autoconfig](https://github.com/skycoin/AUR/wiki/skywire-bin)

</details>
<hr>
<details><summary>

#### 7) Updating
Skywire will be updated along with the rest of the software on the system with apt
```
apt update
apt upgrade
```
</summary>
<hr>

Skywire alone can be explicitly updated with
```
apt update
apt install skywire
```


</details>
<hr>
<details><summary>

#### 8) Troubleshooting
Almost any issue with configuration may be solved by running:
```
skywire-autoconfig
```
</summary>
<hr>

The visor or hypervisor will be enabled appropriately with this command. Missing configs will be regenerated.<br>
Helpful text is printed with links to access the hypervisor UI, VPN, as well as links to the uptime tracker and whitelist.<br>
Any errors with the underlying skywire-cli commands encountered by the script will be printed to the terminal.<br>
It is safe to re-run this command at any time.


</details>
<hr>
<details><summary>

#### 9) Uninstalling
</summary>
<hr>

If the above troubleshooting procedure does not work, it may be necessary to uninstall and re-install the package.<br>
Uninstalling can be done with APT:
```
sudo apt remove skywire-bin
```


</details>
<hr>
<details><summary>

#### 10) Using DPKG
</summary>
<hr>

In the instance that the packages fail to download with `apt`, it is possible to install the package with `dpkg`<br>
The packages can be manually downloaded from [https://176.9.28.105/archive](https://176.9.28.105/archive).<br>
**Copy the URL of the latest versioned release into the curl command:**
```
sudo curl -L http://176.9.28.105/archive/skywire-bin.deb > skywire-bin.deb
```
and install with dpkg
```
sudo dpkg -i skywire-bin.deb
```
remove or uninstall a package with dpkg
```
sudo dpkg -r skywire-bin 
```

</details>
<hr>
<details><summary>

#### 11) Automatic Updates
</summary>
<hr>

By default, many deb-based linux distros now include the unattended-upgrades package, which can be enabled for use with the apt repository configured in the first step.<br>
If you do not have this package installed, first install unattended-upgrades
```
apt install unattended-upgrades
```
Edit the file at `/etc/apt/apt.conf.d/50unattended-upgrades`
```
nano /etc/apt/apt.conf.d/50unattended-upgrades
```
Add the following line at the first blank line (around line 33)
```
        "origin=skycoin,codename=sid,label=skycoin";
```
You may wish to uncomment some lines above it as well, this is left to the discretion of the user.<br>
Save and exit the file (`ctrl+x` type `y` press `return`)<br>
Run the following commands as root to enable the automatic updates<br>
```
echo unattended-upgrades unattended-upgrades/enable_auto_updates boolean true | debconf-set-selections
dpkg-reconfigure -f noninteractive unattended-upgrades
```

</details>
<hr>
<details><summary>

#### 12) Support and Issue Reporting
</summary>
<hr>

Issues related to the packaging should be reported in [the skycoin/AUR repository](https://github.com/skycoin/AUR)

If you need immediate help, please describe the issue you are having in [skywire telegram](https://t.me/skywire)


</details>
<hr>

<details><summary>

#### 13) Debug logging endpoint
</summary>
<hr>

serves on port :7998

```
cd /etc/systemd/system
wget https://github.com/skycoin/skybian/raw/master/script/skylog.service
systemctl daemon-reload
cd ~/
wget "https://fl.us.mirror.archlinuxarm.org/aarch64/extra/gnu-netcat-0.7.1-8-aarch64.pkg.tar.xz"
tar -xf *.pkg.tar.xz
install -Dm755 usr/bin/netcat /usr/bin/netcat
install -Dm755 usr/bin/nc /usr/bin/nc
rm -rf *.pkg.tar.* usr
nano /etc/systemd/system/skylog.service
systemctl daemon-reload
systemctl enable --now skylog
sed -i 's/info/debug/g' /opt/skywire/skywire.json
systemctl restart skywire
```

</details>
<hr>

<details><summary>

### Arch-based systems ( EndeavourOS / Manjaro )
</summary>
<hr>

Skywire is available to install from the Arch User Repos (AUR) with tools such as `yay` or `pamac`

for the binary release:
```
yay -S skywire-bin
```

using the latest source archive:
```
yay -S skywire
```

or manually, with `makepkg`

```
git clone https://aur.archlinux.org/skywire
cd skywire
makepkg -sif
#or build from cloned git sources
makepkg -sif -p git.PKGBUILD
```


</details>
<hr>