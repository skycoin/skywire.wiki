<div align="center">
<h1>Welcome to the Skywire wiki!</h1>
</div>

## Organization
<ul>
    <li>
        <strong>
            <a href="https://github.com/skycoin/skywire/blob/develop/mainnet_rules.md">Important: Skywire Mainnet Rules Article</a>
        </strong>
    </li>
    <li>
        <a href="https://github.com/skycoin/skywire/wiki/Skywire-Whitelisting-System"> ̶S̶k̶y̶w̶i̶r̶e̶ ̶W̶h̶i̶t̶e̶l̶i̶s̶t̶i̶n̶g̶ ̶S̶y̶s̶t̶e̶m̶</a>
    </li>
    <li>
        <a href="https://github.com/skycoin/skywire/wiki/Skywire-Authentication-System"> ̶S̶k̶y̶w̶i̶r̶e̶ ̶A̶u̶t̶h̶e̶n̶t̶i̶c̶a̶t̶i̶o̶n̶ ̶S̶y̶s̶t̶e̶m̶</a>
    </li>
</ul>

***

## Setup

### Software
- [Skywire Package Installation](https://github.com/skycoin/skywire/wiki/Skywire-Package-Installation)
- [Skywire Binary Installation](https://github.com/skycoin/skywire/wiki/Skywire-Binary-Installation)
- [Run Skywire from Source](https://github.com/skycoin/skywire/wiki/Run-Skywire-from-Source)

### Hypervisor
- [Run HypervisorUI on local machine](https://github.com/skycoin/skywire/wiki/Run-HypervisorUI-on-local-machine)
- [Run HypervisorUI on manager board](https://github.com/skycoin/skywire/wiki/Run-HypervisorUI-on-manager-board)

### VPN
- [Skywire VPN Client](https://github.com/skycoin/skywire/wiki/Skywire-VPN-Client)
- [Skywire VPN Server](https://github.com/skycoin/skywire/wiki/Skywire-VPN-Server)

### Socks Proxy
- [Skywire SOCKS5 Proxy User Guide](https://github.com/skycoin/skywire/wiki/Skywire-SOCKS5-Proxy-User-Guide)
- [SSH over SOCKS5 Proxy](https://github.com/skycoin/skywire/wiki/SSH-over-SOCKS5-Proxy)

### Skyfwding
- [Forward Ports Over Skywire](https://github.com/skycoin/skywire/wiki/Forward-Ports-Over-Skywire)

### Dmsg
- [dmsgpty-cli](https://github.com/skycoin/skywire/wiki/dmsgpty-cli)
- [dmsghttp](https://github.com/skycoin/skywire/wiki/dmsghttp)
- [dmsgweb](https://github.com/skycoin/skywire/wiki/dmsgweb) (proposed #[229](https://github.com/skycoin/dmsg/pull/229))
- [dmsghttp-logserver](https://github.com/skycoin/skywire/wiki/DMSGHTTP-logserver)

### Skyminer
- [Skybian User Guide](https://github.com/skycoin/skywire/wiki/Skybian-User-Guide)
- [Official Skyminer Guide](https://github.com/skycoin/skywire/wiki/Official-Skyminer-Guide)
- [Official Skyminer Wiring](https://github.com/skycoin/skywire/wiki/Official-Skyminer-Wiring)
- [Networking Guide Official Skyminer](https://github.com/skycoin/skywire/wiki/Networking-Guide-Official-Skyminer)

### Android
- [Skywire on android via termux](https://github.com/skycoin/skywire/wiki/skywire-on-android-via-termux)

### Other 
- [Troubleshooting](https://github.com/skycoin/skywire/wiki/Troubleshooting)
- [Skywire Mainnet Update FAQ](https://github.com/skycoin/skywire/wiki/Skywire-Mainnet-Update-FAQ)
- [Skyminer setup from base Armbian or Raspbian](https://github.com/skycoin/skywire/wiki/Skyminer-Setup-from-Base-Armbian-Image)

### Old Documentation
- [ ̶U̶p̶g̶r̶a̶d̶i̶n̶g̶ ̶S̶k̶y̶m̶i̶n̶e̶r̶ ̶V̶i̶s̶o̶r̶s̶ ̶t̶o̶ ̶S̶k̶y̶b̶i̶a̶n̶ ̶v̶0̶.̶4̶.̶1̶](https://github.com/skycoin/skywire/wiki/Upgrade-Guide-v0.4.1)
- [ ̶S̶k̶y̶i̶m̶a̶g̶e̶r̶ ̶U̶s̶e̶r̶ ̶G̶u̶i̶d̶e̶](https://github.com/skycoin/skywire/wiki/Skyimager-User-Guide)

***

## Skywire Overview

Skywire is a Software Defined Network. It separates the Data Plane from the Control Plane of the network. Skywire currently functions as an overlay network that allows nodes to establish routes to each other by PubKey but it will be able to establish local networks that function independently of the Internet. There are several prototype applications built that use the Skywire network such as:

* [Skychat](https://github.com/skycoin/skywire/tree/develop/cmd/apps/skychat)
* [SOCKS5 proxy client](https://github.com/skycoin/skywire/tree/develop/cmd/apps/skysocks-client) & server
* [VPN client](https://github.com/skycoin/skywire/tree/develop/cmd/apps/vpn-client) & server

### Skywire Data Plane

The main software module making up the Skywire network is called the skywire-visor.

* A visor is identified by a unique PubKey.

Data or connections may be encrypted to the visor's public key, which can then be decrypted with the secret key.

The public key of the visor represents a dmsg client. Dmsg clients can connect to each other over the dmsg network, and as such the visor is able to connect to the services directly over dmsghttp when using a dmsghttp-config.

* A visor acts as a gateway to the Skywire network

Visors can establish [transports](https://github.com/skycoin/skywire/wiki/Transports) to other visors and request or provide routes to remote visors over the Skywire network.

* A visor can host apps and exposes an API for applications to use the network.

Current applications include:
* vpn server
* vpn client
* proxy server
* proxy client
* skychat

### Skywire Control Plane

The Skywire Control Plane is responsible for establishing routes between Skywire visors. It consists of separate services. The deployment is currently documented in [skywire-deployment](https://github.com/skywire-deployment):

* [address-resolver](#address-resolver)
* [dmsg-discovery](#dmsg-discovery)
* [dmsg-server](#dmsg-server)
* [transport-discovery](#transport-discovery)
* [route-finder](#route-finder)
* [service-discovery](#service-discovery)
* [setup-node](#route-setup-node)

The visors requests routes from the control plane ; the control plane is responsible for:

* Determining efficient paths through the network and establishing a route by delivering routing rules to the visors along a route.

The control plane, specifically the transport discovery, maintains an overview over the network topology by storing the transports between visors that currently exist in a given network. The record of these transports is not persisted, except locally in transport logs, which are used for reward calculations.

