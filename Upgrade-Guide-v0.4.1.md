# Upgrade Guide Skywire v0.4.1

### Introduction
<div align="center">
<strong><u>Note:</u> This guide is intended only for Skyminer users that flashed their boards with <u>Skybian release v0.1.3 & v0.1.2</u>.<br>Skybian v0.1.0 is not supported and users are adviced to reflash by following the <a href="https://github.com/skycoin/skywire/wiki/Skyimager-User-Guide">Skyimager User Guide</a>.<strong>
</div><br>

The new Skywire v0.4.1 comes natively with the new Skybian v0.2.0 release. You can use Skyimager to flash these images on your micro sd cards if you decide to not follow this upgrade guide.
If you do not have access to the hypervisorUI and the hypervisor board is not accessible via SSH, please refer to the [Skyimager User Guide](https://github.com/skycoin/skywire/wiki/Skyimager-User-Guide) directly to apply the new upgrade.


Users running Skywire version 0.3.0 and below on their Skyminer boards are strongly encouraged to update their Visors to Skywire version 0.4.1. Skywire v0.4.1 includes:
- merged Skywire visor & Skywire hypervisor binaries
- Skywire VPN server security improvements
- Skywire VPN client killswitch features
- a lot of additional 'under-the-hood' improvements

Due to the binary merge of the Skywire visor and Skywire Hypervisor, the hypervisor upgrade must be performed one last time via script while the visor upgrades can be applied via the `upgrade-all` button in the hypervisorUI.

<strong>Important:</strong> It is recommended to start with updating the Skywire Visors <u>before</u> updating the Hypervisor. 


### Table Of Contents
  - [Skywire Visor Upgrade](#skywire-visor-upgrade)
  - [Skywire Hypervisor Upgrade](#skywire-hypervisor-upgrade)
  - [Upgrade Verification](#upgrade-verification)
***

## Skywire Visor Upgrade
Please visit the hypervisorUI and login with you credentials.

Next, please click on the `Update all visors` button by clicking on the menu button in the upper right:

![upgrade_all_button](https://raw.githubusercontent.com/skycoin/User-Manuals/master/Skywire/upgrade_guide_v040/upgrade_all_visors_button.png)

Apply the upgrade and wait for it to be downloaded and installed. Your visors will now be upgraded and will reboot themselves.
This might take a couple minutes depending on the speed of your network connection but in general it should not take much longer than 5 minutes.

Once the upgrade is done, the popup will look as follows:

![upgrade_popup](https://raw.githubusercontent.com/skycoin/User-Manuals/master/Skywire/upgrade_guide_v040/finished_upgrade_popup.png)

Please proceed with the hypervisor.

## Skywire Hypervisor Upgrade
The Hypervisor should be upgraded last. Make sure you have upgraded all your Skywire Visors before you upgrade the Hypervisor.

In order to upgrade the Hypervisor, open the terminal on your computer (use [PuTTY](https://putty.org/) on Windows). 
Once opened, enter the following command and swap out the IP used with the IP of the Hypervisor board (i.e. the IP assigned to the Skyminer router - this requires the [port forwarding rules to be in place](https://github.com/skycoin/skywire/wiki/Networking-Guide-Official-Skyminer#port-forwarding-rules)).

```bash
# Orange Pi Prime Users please execute
ssh root@192.168.1.10


# Raspberry Pi Users please execute
ssh pi@192.168.1.10 
sudo -i
```

Once you hit enter, insert the password for the board. By default that password is `skybian`. 

Once you are logged into the hypervisor board, paste the following command and hit `Enter`:

```bash
# Orange Pi Prime Users please execute
curl https://raw.githubusercontent.com/skycoin/skybian/master/static/migrate-single-binary.sh | bash
```

```bash
# Raspberry Pi Users please execute
curl https://raw.githubusercontent.com/asxtree/skybian/new-skyraspbian/static/migrate-single-binary.sh | bash
```

After the script executed, return to the Hypervisor UI and log in (*note that you might have to set a new password since the old `userdb` was not migrated and that the hypervisor board will now be running a Skywire visor by default*).

The UI should now be upgraded and look similar to the image below:

![upgraded_ui](https://raw.githubusercontent.com/skycoin/User-Manuals/master/Skywire/upgrade_guide_v040/visor_list_post_upgrade.png)

## Upgrade Verification
Please visit the individual visor details pages of your Skywire visors and ensure that they are running the `Visor version: v0.4.1`. 

Also, please check that all `HEALTH INFO` indicators are green and that your keys are listed on the [uptime tracker website](https://uptime-tracker.skywire.skycoin.com/uptimes).

![health_info](https://raw.githubusercontent.com/skycoin/User-Manuals/master/Skywire/upgrade_guide_v040/health_info.png)

![uptime_list](https://raw.githubusercontent.com/skycoin/User-Manuals/master/Skywire/upgrade_guide_v040/key_in_uptime_list.png)

Do not forget to register the additional visor running on the hypervisor to your [Skywire Whitelisting System user account](https://github.com/skycoin/skywire/wiki/Skywire-Whitelisting-System#modify-public-keys).