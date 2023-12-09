## Compile `dmsgweb`

![image](https://github.com/skycoin/skywire/assets/36607567/60b893ca-cb24-4093-8794-7fa9b34e2cbd)


Dmsgweb is available from github.com/skycoin/dmsg and will be included in future binary releases.

To compile; first clone the dmsg repository and update the vendor dependencies

```
git clone https://github.com/skycoin/dmsg
cd dmsg
git checkout develop
go mod tidy ; go mod vendor
```

Now, either compile dmsgweb to a binary:
```
go build cmd/dmsgweb/dmsgweb.go
```
Or run it directly with `go run`

```
$ go run cmd/dmsgweb/dmsgweb.go --help

	┌┬┐┌┬┐┌─┐┌─┐┬ ┬┌─┐┌┐
	 │││││└─┐│ ┬│││├┤ ├┴┐
	─┴┘┴ ┴└─┘└─┘└┴┘└─┘└─┘

Usage:
  dmsgweb 

Available Commands:
  completion   Generate the autocompletion script for the specified shell
  gen-keys     generate public / secret keypair

Flags:
  -d, --dmsg-disc string   dmsg discovery url default:
                           http://dmsgd.skywire.skycoin.com
  -f, --filter string      domain suffix to filter (default ".dmsg")
  -l, --loglvl string      [ debug | warn | error | fatal | panic | trace | info ]
  -p, --port string        port to serve the web application (default "8080")
  -r, --proxy string       configure additional socks5 proxy for dmsgweb (i.e. 127.0.0.1:1080)
  -e, --sess int           number of dmsg servers to connect to (default 1)
  -s, --sk cipher.SecKey   a random key is generated if unspecified
 (default 0000000000000000000000000000000000000000000000000000000000000000)
  -q, --socks string       port to serve the socks5 proxy (default "4445")
  -v, --version            version for dmsgweb

```

This application is very simple and has two main parts which are wrapped in a cobra `cli` framework to provide the help menu.

The application consists of
* a __resolving__ socks5 proxy which can be configured in a web browser
* an http server which translates requests to and copies responses from a dmsg(http) client.

Another socks5 proxy (i.e. the skywire proxy client) can be configured via the `-r` flag to force both the regular http traffic as well as the dmsg client's connection to the dmsg network through another proxy.

## Browse Dmsghttp websites

It is suggested to first create a keypair for the dmsg client to connect with. This step is optional:

```
go run cmd/dmsgweb/dmsgweb.go gen-keys > dmsgweb.key
```

It is also suggested to use a locally running skywire visor's proxy client for this application.
refer to the [socks5 proxy user guide](https://github.com/skycoin/skywire/wiki/Skywire-SOCKS5-Proxy-User-Guide) article from this wiki for starting the proxy client

After completing the above two steps, start dmsgweb like this:

```
go run cmd/dmsgweb/dmsgweb.go -s $(tail -n1 dmsgweb.key) -r 127.0.0.1:1080
```

If you skipped the previous two steps, start dmsgweb like this:

```
go run cmd/dmsgweb/dmsgweb.go
```

To configure this application in your browser use SOCKS5 proxy 127.0.0.1:4445 (default in dmsgweb).

This process is described in the [socks5 proxy user guide](https://github.com/skycoin/skywire/wiki/Skywire-SOCKS5-Proxy-User-Guide) article. Simply change the port to 4445.

A few experimental websites over dmsg exist, including fiber.skywire.dev which can be accessed here:

http://036a70e6956061778e1883e928c1236189db14dfd446df23d83e45c321b330c91f.dmsg

[fiber.skywire.dev/health](https://fiber.skywire.dev/health) will indicate the dmsg address it is running on.

**please note:** While `dmsgcurl` and similar utilities use a custom URL scheme `dmsg://<pk>:<port>/` this is not supported by browsers.

To access websites over dmsg, use the following scheme:

`http://<pk>.dmsg:<port>/`

or simply

`http://<pk>.dmsg/`

for the default dmsg port 80

**The [dmsghttp log server](https://github.com/skycoin/skywire/wiki/DMSGHTTP-logserver)'s `/health` endpoint can be accessed over dmsg for any skywire visor.**

Additionally, the **custom dmsghttp path** field in the visor's config specifies a custom path served over dmsghttp which is by default called "custom" inside the `local_path` or local folder of the skywire installation. Any files added there may be accessed over dmsghttp. If an `index.html` is added, a static website is readily possible for a skywire visor.

For advanced integration of websites over dmsg with existing websites, see the [dmsghttp](https://github.com/skycoin/skywire/wiki/dmsghttp) article