## Dmsghttp utilities

The dmsg network allows for direct p2p connections between dmsg clients by public key.

HTTP Fileserver over dmsg has been implemented via the [`dmsghttp`](https://github.com/skycoin/dmsg/blob/develop/cmd/dmsghttp/dmsghttp.go) application binary provided by [dmsg](github.com/skycoin/dmsg).

![image](https://github.com/skycoin/skywire/assets/36607567/9ab93f4a-7db4-4b51-96d2-28f73a31f2b4)
```
dmsghttp --help

	┌┬┐┌┬┐┌─┐┌─┐┬ ┬┌┬┐┌┬┐┌─┐
	 │││││└─┐│ ┬├─┤ │  │ ├─┘
	─┴┘┴ ┴└─┘└─┘┴ ┴ ┴  ┴ ┴

Usage:
  dmsghttp 

Flags:
  -d, --dir string         local dir to serve via dmsghttp (default ".")
  -D, --dmsg-disc string   dmsg discovery url default:
                           http://dmsgd.skywire.skycoin.com
  -p, --port uint          dmsg port to serve from (default 80)
  -s, --sk string          secret key to use default:
                           0000000000000000000000000000000000000000000000000000000000000000
  -v, --version            version for dmsghttp


```

This is demonstrated in conjunction with [`dmsgget`](https://github.com/skycoin/dmsg/blob/develop/cmd/dmsghttp/dmsghttp.go)

![image](https://github.com/skycoin/skywire/assets/36607567/a6d58176-e822-44f6-a8f2-f6dbdaabb1d6)
```
dmsgget --help

	┌┬┐┌┬┐┌─┐┌─┐┌─┐┌─┐┌┬┐
	 │││││└─┐│ ┬│ ┬├┤  │
	─┴┘┴ ┴└─┘└─┘└─┘└─┘ ┴

Usage:
  dmsgget 

Flags:
  -a, --agent AGENT        identify as AGENT (default "dmsgget/unknown")
  -d, --dmsg-disc string   dmsg discovery url default:
                           http://dmsgd.skywire.skycoin.com
  -l, --loglvl string      [ debug | warn | error | fatal | panic | trace | info ]
  -o, --out string         output filepath (default ".")
  -e, --sess int           number of dmsg servers to connect to (default 1)
  -s, --sk cipher.SecKey   a random key is generated if unspecified
 (default 0000000000000000000000000000000000000000000000000000000000000000)
  -n, --stdout             output to STDOUT
  -t, --try int            download attempts (0 unlimits) (default 1)
  -v, --version            version for dmsgget
  -w, --wait int           time to wait between fetches
```

A file is created and served via `dmsghttp`

![image](https://github.com/skycoin/skywire/assets/36607567/4556b9d9-2ab0-47e7-ade8-21525daaf9b5)

The file is fetched, using `dmsgget`

![image](https://github.com/skycoin/skywire/assets/36607567/f6ad7c2a-0ae8-4bc6-899e-d925dcaf4398)


## Integration

