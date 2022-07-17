<div align="center">
<h1>Welcome to the Skywire wiki!</h1>
</div>

## Organization
<ul>
    <li>
        <strong>
            <a href="https://github.com/SkycoinProject/skywire-mainnet/blob/master/mainnet_rules.md">Important: Skywire Mainnet Rules Article</a>
        </strong>
    </li>
    <li>
        <a href="https://github.com/SkycoinProject/skywire-mainnet/wiki/Skywire-Whitelisting-System">Skywire Whitelisting System</a>
    </li>
    <li>
        <a href="https://github.com/SkycoinProject/skywire-mainnet/wiki/Skywire-Authentication-System">Skywire Authentication System</a>
    </li>
</ul>

***

## Setup

### Official Skyminer
- [Official Skyminer Guide](https://github.com/SkycoinProject/skywire-mainnet/wiki/Official-Skyminer-Guide)
- [Official Skyminer Wiring](https://github.com/SkycoinProject/skywire-mainnet/wiki/Official-Skyminer-Wiring)
- [Networking Guide Official Skyminer](https://github.com/SkycoinProject/skywire-mainnet/wiki/Networking-Guide-Official-Skyminer)

### Software
- [Skybian User Guide](https://github.com/skycoin/skywire/wiki/Skybian-User-Guide)
- [Skywire Package Installation](https://github.com/skycoin/skywire/wiki/Skywire-Package-Installation)
- [Skywire Binary Installation](https://github.com/skycoin/skywire/wiki/Skywire-Binary-Installation)
- [Run Skywire from Source](https://github.com/skycoin/skywire/wiki/Run-Skywire-from-Source)

### Hypervisor
- [Run HypervisorUI on local machine](https://github.com/SkycoinProject/skywire-mainnet/wiki/Run-HypervisorUI-on-local-machine)
- [Run HypervisorUI on manager board](https://github.com/SkycoinProject/skywire-mainnet/wiki/Run-HypervisorUI-on-manager-board)

### VPN
- [Skywire VPN Client](https://github.com/skycoin/skywire/wiki/Skywire-VPN-Client)
- [Skywire VPN Server](https://github.com/skycoin/skywire/wiki/Skywire-VPN-Server)

### Socks Proxy
- [Skywire SOCKS5 Proxy User Guide](https://github.com/SkycoinProject/skywire-mainnet/wiki/Skywire-SOCKS5-Proxy-User-Guide)

### Other 
- [Troubleshooting](https://github.com/SkycoinProject/skywire-mainnet/wiki/Troubleshooting)
- [Skywire Mainnet Update FAQ](https://github.com/SkycoinProject/skywire-mainnet/wiki/Skywire-Mainnet-Update-FAQ)
- [Skyminer setup from base Armbian or Raspbian](https://github.com/skycoin/skywire/wiki/Skyminer-Setup-from-Base-Armbian-Image)

### Old Documentation
- [Upgrading Skyminer Visors to Skybian v0.4.1](https://github.com/skycoin/skywire/wiki/Upgrade-Guide-v0.4.1)
- [Skyimager User Guide](https://github.com/SkycoinProject/skywire-mainnet/wiki/Skyimager-User-Guide)

***

## Skywire Mainnet Overview

Skywire is a Software Defined Network. It separates the Data Plane from the Control Plane of the network.  Skywire currently functions as an overlay network that allows nodes to establish routes to each other by PubKey but it will be able to establish local networks that function independently of the Internet. There are several prototype applications built that use the Skywire network such as [Skychat](https://github.com/SkycoinProject/skywire-mainnet/tree/master/cmd/apps/skychat) and a [SOCKS5](https://github.com/SkycoinProject/skywire-mainnet/tree/master/cmd/apps/therealproxy) proxy. 

### Skywire Data Plane

The main software module making up the Skywire network is called the visor. A visor is identified by a unique PubKey. A visor is a gateway to the Skywire network - it can establish [transports](https://github.com/skycoin/skywire/wiki/Transports) to other visors, request routes to remote visors or be a hop along a route over the Skywire network. A visor can host apps and exposes an API for applications to use the network. 

### Skywire Control Plane

The Skywire Control Plane is responsible for establishing routes between Skywire visors. It consists of 3 separate services:

- [Transport Discovery](https://github.com/skycoin/skywire/wiki/Transport-Discovery)
- [Route Finder](https://github.com/skycoin/skywire/wiki/Route-Finder)
- [Setup Node](https://github.com/skycoin/skywire/wiki/Setup-Node)

Visors request routes from the control plane and the control plane is responsible for determining efficient paths through the network and establishing a route by delivering routing rules to the visors along a route. The control plane, more specifically the transport discovery, maintains an overview over the network topology by storing the transports between visors that currently exist in a given network. 
