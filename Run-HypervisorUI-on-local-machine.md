# Run HypervisorUI on local machine

### Table Of Content

- [Introduction](#introduction)
- [Installing the Hypervisor](#Installing-the-Hypervisor)
- [Accessing the HypervisorUI](#Accessing-the-HypervisorUI)
- [Proxy Setup](#Proxy-Setup)

***

## Introduction

The *hypervisorUI* allows you to manage and monitor your *skywire-visor* nodes. These *skywire-visor* nodes run the Skywire protocol. They also host the applications that you can use over the Skywire network. The *hypervisorUI* facilitates and aggregates the management of the nodes into one user interface. 

If you want to setup the *hypervisorUI* on your own machine, you need to run the following steps before you flash the images for your Skyminer. That will allow you to manage and monitor your nodes from everywhere. You will not be restricted to using the *hypervisorUI* only from within the local network that the Skyminer is in. 

## Installing the Hypervisor

To install the *hypervisor* and use the *hypervisorUI*, make sure you have Git and Golang installed on your machine. You need Golang version 1.13+ for `go modules` support. Start by downloading the latest version of Go for your OS and architecture on [golang.org](https://golang.org/dl/) . 

Open the terminal and use `cd` to enter the directory that you downloaded the Go binary to. Run 

```sudo tar -C /usr/local -xzf $GO_BINARY``` (replace $GO_BINARY with the name of the file you downloaded)

Enter the password for your machine and hit `Enter`. 

Then add the Go installation to your $PATH with 

```bash
export PATH=$PATH:/usr/local/go/bin 
```

You can test whether Go was succesfully installed with 

```go version```

This command should return the version of Go you installed. 

Next, you need to install Git. This can be done with 

`git --version` (for MacOS users)

`sudo apt install git-all`(for users of Debian based Linux distributions)

You can now clone the `skywire-mainnet` repo with:

`git clone https://github.com/SkycoinProject/skywire-mainnet.git`

Enter the directory with 

`cd skywire-mainnet`

Build and install by running

`make build; make install`

Afterwards you can generate the *hypervisor* configuration file with 

`hypervisor gen-config`

Copy the Public Key of the *hypervisor* configuration file you just generated and input it into the *Skyimager* as described in {Put guide here}. 

Start the *hypervisor* with

`hypervisor`



## Accessing the HypervisorUI

In order to access the *hypervisorUI*, open a browser and go to `https://localhost:8000`. 

![access](https://github.com/SkycoinProject/User-Manuals/blob/master/Skywire/access.png)

When you access the UI the first time, click on `Configure initial launch`. You can now enter a password to restrict access to the UI from within the local network. If you forget the password, you will have to manually access the *hypervisor* node to gain access again. 

## Proxy Setup

*skywire-visor* allows you to setup proxy connections via remote *visors* to the Internet over the Skywire network. In order to setup a proxy connection, start by clicking on one of the visors that appear in your *hypervisorUI*. This will open up an overview page for the specific visor you chose. 

![visor list](https://github.com/SkycoinProject/User-Manuals/blob/master/Skywire/visor%20list.png)

Now click onto the `+` button next to the transport field. Input the `PublicKey` of the remote 

*visor* and select `dmsg` as the transport type. This should setup a `transport` to a remote *visor*. 

![add tp](https://github.com/SkycoinProject/User-Manuals/blob/master/Skywire/add-tp.png)

Next switch to the `Apps` tab of the UI and click on the gear icon next to the `skysocks-client` application and input the `PublicKey` of the remote visor again. Afterwards, start the `skysocks-client` by clicking on the triangle next to `skysocks-client `. 

![skysocks client](https://github.com/SkycoinProject/User-Manuals/blob/master/Skywire/skysocks%20client.png)

The proxy connection should now be succesfully setup. You can use the proxy by configuring your browser to use the connection exposed on `localhost:9443`. 