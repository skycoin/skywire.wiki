## Setup Skywire on a Skyminer

If you want to setup Skywire on a Skyminer, continue with the [Skyimager guide](https://github.com/SkycoinProject/skywire-mainnet/wiki/Skyimager-User-Guide).

## Skywire Mainnet Overview


Skywire is a Software Defined Network. It separates the Data Plane from the Control Plane of the network.  Skywire currently functions as an overlay network that allows nodes to establish routes to each other by PubKey but it will be able to establish local networks that function independently of the Internet. There are several prototype applications built that use the Skywire network such as [Skychat](https://github.com/SkycoinProject/skywire-mainnet/tree/master/cmd/apps/skychat) and a [SOCKS5](https://github.com/SkycoinProject/skywire-mainnet/tree/master/cmd/apps/therealproxy) proxy. 

### Skywire Data Plane

The main software module making up the Skywire network is called the visor. A visor is identified by a unique PubKey. A visor is a gateway to the Skywire network - it can establish [transports]() to other visors, request routes to remote visors or be a hop along a route over the Skywire network. A visor can host apps and exposes an API for applications to use the network. 

### Skywire Control Plane

The Skywire Control Plane is responsible for establishing routes between Skywire visors. It consists of 3 separate services:

- [Transport Discovery]()
- [Route Finder]()
- [Setup Node]()

Visors request routes from the control plane and the control plane is responsible for determining efficient paths through the network and establishing a route by delivering routing rules to the visors along a route. The control plane, more specifically the transport discovery, maintains an overview over the network topology by storing the transports between visors that currently exist in a given network. 
