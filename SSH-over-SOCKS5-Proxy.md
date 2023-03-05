### SSH over SOCKS5 Proxy

To remotely access a machine running skywire via ssh, it is possible to use the socks5 proxy. This is useful for instances when you cannot otherwise ssh directly to that machine. This will require `openbsd-netcat` or `ncat` from `nmap`. 

First, connect the socks5 proxy to that machine, either via the hypervisor UI or from the cli using
```
skywire-cli skysocksc start --pk <remote-visor-public-key>
```

When the connection has been established, one of the following commands may be run, substituting `user@host` with the correct username & hostname. If you are attempting to access the machine serving the proxy connection, one can substitute 127.0.0.1 for the hostname

using `openbsd-netcat`
```
 ssh user@host -p 22 -o "ProxyCommand=nc -X 5 -x 127.0.0.1:1080 %h %p"
```

using `ncat` from `nmap`
```
ssh user@host -p 22 -o "ProxyCommand=ncat --proxy-type socks5 --proxy 127.0.0.1:1080 %h %p" 
```

_Note: don't forget to shut down the connection when you are done accessing the remote machine_
```
skywire-cli skysocksc stop
```