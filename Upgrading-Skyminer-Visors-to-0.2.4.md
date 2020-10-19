## Upgrading Skyminer Visors to 0.2.4

__Note: This guide is intended only for Skyminer users that flashed their boards with Skybian release 0.1.2 or earlier.__

Users running version 0.2.3 on their Skyminer boards are strongly encouraged to update their Visors to Skywire version 0.2.4. Skywire version 0.2.4 includes a host of new features, bug fixes and performance improvements. Most notably, it includes a VPN application runnning over Skywire. 

Due to technical issues with release 0.2.3, this update needs to be performed manually for all Visors. In the future, updates will be performed in a more streamlined manner via an inbuilt update mechanism. 

It is recommended to start with updating the Skywire Visors before updating the Hypervisor. 

### Updating Skywire Visors

Start by accessing the Hypervisor UI and select the first of your registered Visors. 



![Bildschirmfoto 2020-10-18 um 19.03.05](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 19.03.05.png)



Next, click on the `Terminal` button. Inside the popup, select `Full Terminal`

 ![Bildschirmfoto 2020-10-18 um 19.03.55](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 19.03.55.png)



![Bildschirmfoto 2020-10-18 um 19.04.18](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 19.04.18.png)



Selecting `Full Terminal` will open up a second browser tab/window. Depending on your settings, you will have to manually confirm that you want to allow a second window/tab to be opened. This second tab allows you to execute commands on your Visor. Check that the newly opened window looks similar to the below image:

![Bildschirmfoto 2020-10-18 um 19.04.50](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 19.04.50.png)



Once opened, copy and paste the following command into the command line and hit `Enter`:

```bash
 curl https://raw.githubusercontent.com/SkycoinProject/skybian/feature/update-manually/static/update-manually.sh | bash -s v0.2.4-test-55015ac
```

**Note:** In certain browsers using shortcuts to paste into the command will not work. If pasting via shortcut does not work, you can try to use the browser's menu to select `Paste`. 

![Bildschirmfoto 2020-10-18 um 19.06.53](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 19.06.53.png)



After hitting enter, a script will be executed that updates the binaries of your Visor and restarts it. The window will become black after the download of the binaries which does not indicate a problem. This is part of the updating process.

After executing the command above, you can continue with updating the next Visor until you have updated all Visors in your Skyminer cluster. 

In order to confirm that the update was successful, check the version number in the Visor page. It should state 0.2.4.

### Updating Skywire Hypervisor 

The Hypervisor should be updated last. Make sure you have updated all your Visors before you update the Hypervisor.

In order to update the Hypervisor, open the terminal on your computer. Once opened, enter the following command and swap out the IP used with the IP of the Hypervisor board:

```bash
ssh root@192.168.0.10
```

Once you hit enter, insert the password for the board. By default that password is `skybian`. 

Once you are logged into the skybian board, paste the following command and hit `Enter`:

```bash
 curl https://raw.githubusercontent.com/SkycoinProject/skybian/feature/update-manually/static/update-manually.sh | bash -s v0.2.4-test-55015ac
```

After the script executed, return to the Hypervisor UI and log in. The UI should now be updated and look similar to the below image:

![Bildschirmfoto 2020-10-18 um 19.50.48](/Users/rudikleine/Desktop/Bildschirmfoto 2020-10-18 um 19.50.48.png)
