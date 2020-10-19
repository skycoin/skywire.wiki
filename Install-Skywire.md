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

You can now clone the `skywire` repo with:

`git clone https://github.com/skycoin/skywire.git`

Enter the directory with 

`cd skywire`

Build and install by running

`make build; make install`

Afterwards you can generate the *hypervisor* configuration file with 

`hypervisor gen-config`

Now generate the *visor* config with

`skywire-cli visor gen-config`