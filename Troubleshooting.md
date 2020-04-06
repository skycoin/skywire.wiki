# Troubleshooting 

### Table Of Content

- [Introduction](#introduction)
- [Missing Visor in HypervisorUI](#missing-visor-in-hypervisorui)

***

## Introduction
This guide includes several steps that may be relevant/helpful for troubleshooting Skywire mainnet issues.

## Missing Visor in HypervisorUI

If you can visually confirm that the orange pi prime is running by checking for the green and red led on board but it doesn't appear in the manager, please restart it first and see if it fixes the issue. 

If not proceed as follows:
Login to your manager pi to gain ssh access to the renegade pi. To do this, use putty or any other SSH tool, mac and Linux users can just use a terminal. The following screenshots assume that your Skyminer router has the IP 192.168.220.146 inside your home network, just replace it in the commands with the IP you obtained during executing the steps in 'Setup'.

In Linux type in ```ssh root@192.168.220.146``` 

![ssh_connect](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/networking_guide_pictures/ssh_connect.png)

Type 'yes' to continue, then enter your password. 

![logged_in](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/networking_guide_pictures/ssh_logged_in.png)

You should be looking at the screen shown above.

Now you are logged into the manager pi. This is because of the port forwarding rules we established in 'Setup' for port 22 (default SSH port) of the IP address 192.168.0.2, which is the IP of the manager. 

You obtained the IP address of the pi that is not working by performing the steps in 'Foundation'. In the example, the IP of the pi that isn't working can be accessed it via ssh by typing: ```ssh root@192.168.0.3```

Same steps as above, type yes and enter your password. You are now logged into the renegade pi via SSH session. Please execute ```systemctl status skywire-startup.service``` to check if the node process is running properly. If everything is working correctly then it should look like this: 

![service_output](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/troubleshooting/service_output.png)

If you receive a different output then it's necessary to obtain further information via `journalctl -u skywire-startup.service`.
Reviewing/providing the resulting output may be key in finding the issue. Note that you can scroll down for further output!

![journal_output](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/troubleshooting/journal_output.png)