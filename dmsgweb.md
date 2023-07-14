_Note; this feature is proposed in [#229](https://github.com/skycoin/dmsg/pull/229) and demonstrably working but as yet unreleased_



## Compile `dmsgweb`

![image](https://github.com/skycoin/skywire/assets/36607567/ac383796-d9e6-455a-a7d7-d1e8ca425a84)

```
$ go run dmsgweb.go --help

	┌┬┐┌┬┐┌─┐┌─┐┬ ┬┌─┐┌┐
	 │││││└─┐│ ┬│││├┤ ├┴┐
	─┴┘┴ ┴└─┘└─┘└┴┘└─┘└─┘

Usage:
  dmsgweb 

Flags:
  -a, --agent AGENT        identify as AGENT (default "dmsgget/unknown")
  -d, --dmsg-disc string   dmsg discovery url default:
                           http://dmsgd.skywire.skycoin.com
  -f, --filter string      domain suffix to filter (default ".dmsg")
  -l, --loglvl string      [ debug | warn | error | fatal | panic | trace | info ]
  -p, --port string        port to serve the web application (default "8080")
  -e, --sess int           number of dmsg servers to connect to (default 1)
  -s, --sk cipher.SecKey   a random key is generated if unspecified
 (default 0000000000000000000000000000000000000000000000000000000000000000)
  -q, --socks string       port to serve the socks5 proxy (default "4445")
  -v, --version            version for dmsgweb
```

This application is very simple and has two main parts, wrapped in a cobra cli framework to provide the help menu.

The application consists of a socks5 proxy which can be configured in a web browser, and a gin http server which translates requests to and copies responses from a dmsg(http) client.

```

// Package main dmsgweb.go
package main

import (
	"context"
	"fmt"
	"io"
	"log"
	"net"
	"net/http"
	"os"
	"strings"
	"time"

	"github.com/armon/go-socks5"
	"github.com/gin-gonic/gin"
	cc "github.com/ivanpirog/coloredcobra"
	"github.com/skycoin/skywire-utilities/pkg/buildinfo"
	"github.com/skycoin/skywire-utilities/pkg/cipher"
	"github.com/skycoin/skywire-utilities/pkg/cmdutil"
	"github.com/skycoin/skywire-utilities/pkg/logging"
	"github.com/skycoin/skywire-utilities/pkg/skyenv"
	"github.com/spf13/cobra"

	"github.com/skycoin/dmsg/pkg/disc"
	dmsg "github.com/skycoin/dmsg/pkg/dmsg"
	"github.com/skycoin/dmsg/pkg/dmsghttp"
)

type customResolver struct{}

func (r *customResolver) Resolve(ctx context.Context, name string) (context.Context, net.IP, error) {
	// Handle custom name resolution for .dmsg domains
	if strings.HasSuffix(name, filterDomainSuffix) {
		// Resolve .dmsg domains to the desired IP address
		ip := net.ParseIP("127.0.0.1") // Replace with your desired IP address
		if ip == nil {
			return ctx, nil, fmt.Errorf("failed to parse IP address for .dmsg domain")
		}
		return ctx, ip, nil
	}

	// Use default name resolution for other domains
	return ctx, nil, nil
}

var (
	httpC              http.Client
	dmsgDisc           string
	dmsgSessions       int
	filterDomainSuffix string
	sk                 cipher.SecKey
	dmsggetLog         *logging.Logger
	dmsggetAgent       string
	logLvl             string
	webPort            string
	proxyPort          string
)

func init() {
	RootCmd.Flags().StringVarP(&filterDomainSuffix, "filter", "f", ".dmsg", "domain suffix to filter")
	RootCmd.Flags().StringVarP(&proxyPort, "socks", "q", "4445", "port to serve the socks5 proxy")
	RootCmd.Flags().StringVarP(&webPort, "port", "p", "8080", "port to serve the web application")
	RootCmd.Flags().StringVarP(&dmsgDisc, "dmsg-disc", "d", "", "dmsg discovery url default:\n"+skyenv.DmsgDiscAddr)
	RootCmd.Flags().IntVarP(&dmsgSessions, "sess", "e", 1, "number of dmsg servers to connect to")
	RootCmd.Flags().StringVarP(&logLvl, "loglvl", "l", "", "[ debug | warn | error | fatal | panic | trace | info ]\033[0m")
	RootCmd.Flags().StringVarP(&dmsggetAgent, "agent", "a", "dmsgweb/"+buildinfo.Version(), "identify as `AGENT`")
	if os.Getenv("DMSGGET_SK") != "" {
		sk.Set(os.Getenv("DMSGGET_SK")) //nolint
	}
	RootCmd.Flags().VarP(&sk, "sk", "s", "a random key is generated if unspecified\n\r")
	var helpflag bool
	RootCmd.SetUsageTemplate(help)
	RootCmd.PersistentFlags().BoolVarP(&helpflag, "help", "h", false, "help for dmsgweb")
	RootCmd.SetHelpCommand(&cobra.Command{Hidden: true})
	RootCmd.PersistentFlags().MarkHidden("help") //nolint
}

// RootCmd contains the root command for dmsgweb
var RootCmd = &cobra.Command{
	Use:   "dmsgweb",
	Short: "access websites over dmsg",
	Long: `
	┌┬┐┌┬┐┌─┐┌─┐┬ ┬┌─┐┌┐
	 │││││└─┐│ ┬│││├┤ ├┴┐
	─┴┘┴ ┴└─┘└─┘└┴┘└─┘└─┘`,
	SilenceErrors:         true,
	SilenceUsage:          true,
	DisableSuggestions:    true,
	DisableFlagsInUseLine: true,
	Version:               buildinfo.Version(),
	Run: func(cmd *cobra.Command, _ []string) {
		if dmsggetLog == nil {
			dmsggetLog = logging.MustGetLogger("dmsgweb")
		}
		if logLvl != "" {
			if lvl, err := logging.LevelFromString(logLvl); err == nil {
				logging.SetLevel(lvl)
			}
		}

		if filterDomainSuffix == "" {
			dmsggetLog.Fatal("domain suffix to filter cannot be an empty string")
		}
		if dmsgDisc == "" {
			dmsgDisc = skyenv.DmsgDiscAddr
		}
		ctx, cancel := cmdutil.SignalContext(context.Background(), dmsggetLog)
		defer cancel()

		pk, err := sk.PubKey()
		if err != nil {
			pk, sk = cipher.GenerateKeyPair()
		}

		dmsgC, closeDmsg, err := startDmsg(ctx, pk, sk)
		if err != nil {
			dmsggetLog.WithError(err).Fatal("failed to start dmsg")
		}
		defer closeDmsg()

		httpC = http.Client{Transport: dmsghttp.MakeHTTPTransport(ctx, dmsgC)}

		// Create a SOCKS5 server with custom name resolution
		conf := &socks5.Config{
			Resolver: &customResolver{},
			Dial: func(ctx context.Context, network, addr string) (net.Conn, error) {
				host, _, err := net.SplitHostPort(addr)
				if err != nil {
					return nil, err
				}

				if strings.HasSuffix(host, ".dmsg") {
					// Change the address to redirect to port 8080 on localhost
					addr = "localhost:" + webPort
				}

				fmt.Println(addr)
				return net.Dial(network, addr)
			},
		}

		// Start the SOCKS5 server
		socksAddr := "127.0.0.1:" + proxyPort
		log.Printf("SOCKS5 proxy server started on %s", socksAddr)

		server, err := socks5.New(conf)
		if err != nil {
			log.Fatalf("Failed to create SOCKS5 server: %v", err)
		}

		go func() {
			err := server.ListenAndServe("tcp", socksAddr)
			if err != nil {
				log.Fatalf("Failed to start SOCKS5 server: %v", err)
			}
		}()

		r := gin.New()

		r.Use(gin.Recovery())

		r.Use(loggingMiddleware())

		r.Any("/*path", func(c *gin.Context) {
			fmt.Println(c.Request.Host)
			urlStr := "dmsg://" + strings.TrimRight(strings.TrimRight(c.Request.Host, "dmsg"), ".") + ":80" + c.Param("path")
			maxSize := int64(0)

			fmt.Println(urlStr)
			req, err := http.NewRequest(http.MethodGet, urlStr, nil)
			if err != nil {
				c.String(http.StatusInternalServerError, "Failed to create HTTP request")
				return
			}

			resp, err := httpC.Do(req)
			if err != nil {
				c.String(http.StatusInternalServerError, "Failed to connect to HTTP server")
				return
			}
			defer resp.Body.Close() //nolint

			if maxSize > 0 {
				if resp.ContentLength > maxSize*1024 {
					c.String(http.StatusRequestEntityTooLarge, "Requested file size exceeds the allowed limit")
					return
				}
			}
			c.Status(http.StatusOK)
			io.Copy(c.Writer, resp.Body) //nolint
		})
		r.Run(":" + webPort) //nolint
	},
}

func startDmsg(ctx context.Context, pk cipher.PubKey, sk cipher.SecKey) (dmsgC *dmsg.Client, stop func(), err error) {
	dmsgC = dmsg.NewClient(pk, sk, disc.NewHTTP(dmsgDisc, &http.Client{}, dmsggetLog), &dmsg.Config{MinSessions: dmsgSessions})
	go dmsgC.Serve(context.Background())

	stop = func() {
		err := dmsgC.Close()
		dmsggetLog.WithError(err).Debug("Disconnected from dmsg network.")
		fmt.Printf("\n")
	}
	dmsggetLog.WithField("public_key", pk.String()).WithField("dmsg_disc", dmsgDisc).
		Debug("Connecting to dmsg network...")

	select {
	case <-ctx.Done():
		stop()
		return nil, nil, ctx.Err()

	case <-dmsgC.Ready():
		dmsggetLog.Debug("Dmsg network ready.")
		return dmsgC, stop, nil
	}
}

func loggingMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		start := time.Now()
		c.Next()
		latency := time.Since(start)
		if latency > time.Minute {
			latency = latency.Truncate(time.Second)
		}
		statusCode := c.Writer.Status()
		method := c.Request.Method
		path := c.Request.URL.Path
		// Get the background color based on the status code
		statusCodeBackgroundColor := getBackgroundColor(statusCode)
		// Get the method color
		methodColor := getMethodColor(method)
		// Print the logging in a custom format which includes the publickeyfrom c.Request.RemoteAddr ex.:
		// [DMSGHTTP] 2023/05/18 - 19:43:15 | 200 |    10.80885ms |                 | 02b5ee5333aa6b7f5fc623b7d5f35f505cb7f974e98a70751cf41962f84c8c4637:49153 | GET      /node-info.json
		fmt.Printf("[DMSGHTTP] %s |%s %3d %s| %13v | %15s | %72s |%s %-7s %s %s\n",
			time.Now().Format("2006/01/02 - 15:04:05"),
			statusCodeBackgroundColor,
			statusCode,
			resetColor(),
			latency,
			c.ClientIP(),
			c.Request.RemoteAddr,
			methodColor,
			method,
			resetColor(),
			path,
		)
	}
}
func getBackgroundColor(statusCode int) string {
	switch {
	case statusCode >= http.StatusOK && statusCode < http.StatusMultipleChoices:
		return green
	case statusCode >= http.StatusMultipleChoices && statusCode < http.StatusBadRequest:
		return white
	case statusCode >= http.StatusBadRequest && statusCode < http.StatusInternalServerError:
		return yellow
	default:
		return red
	}
}

func getMethodColor(method string) string {
	switch method {
	case http.MethodGet:
		return blue
	case http.MethodPost:
		return cyan
	case http.MethodPut:
		return yellow
	case http.MethodDelete:
		return red
	case http.MethodPatch:
		return green
	case http.MethodHead:
		return magenta
	case http.MethodOptions:
		return white
	default:
		return reset
	}
}

func resetColor() string {
	return reset
}

const (
	green   = "\033[97;42m"
	white   = "\033[90;47m"
	yellow  = "\033[90;43m"
	red     = "\033[97;41m"
	blue    = "\033[97;44m"
	magenta = "\033[97;45m"
	cyan    = "\033[97;46m"
	reset   = "\033[0m"
)

// Execute executes root CLI command.
func Execute() {
	cc.Init(&cc.Config{
		RootCmd:       RootCmd,
		Headings:      cc.HiBlue + cc.Bold, //+ cc.Underline,
		Commands:      cc.HiBlue + cc.Bold,
		CmdShortDescr: cc.HiBlue,
		Example:       cc.HiBlue + cc.Italic,
		ExecName:      cc.HiBlue + cc.Bold,
		Flags:         cc.HiBlue + cc.Bold,
		//FlagsDataType: cc.HiBlue,
		FlagsDescr:      cc.HiBlue,
		NoExtraNewlines: true,
		NoBottomNewline: true,
	})
	if err := RootCmd.Execute(); err != nil {
		log.Fatal("Failed to execute command: ", err)
	}
}
func main() {
	Execute()
}
const help = "Usage:\r\n" +
	"  {{.UseLine}}{{if .HasAvailableSubCommands}}{{end}} {{if gt (len .Aliases) 0}}\r\n\r\n" +
	"{{.NameAndAliases}}{{end}}{{if .HasAvailableSubCommands}}\r\n\r\n" +
	"Available Commands:{{range .Commands}}{{if (or .IsAvailableCommand)}}\r\n  " +
	"{{rpad .Name .NamePadding }} {{.Short}}{{end}}{{end}}{{end}}{{if .HasAvailableLocalFlags}}\r\n\r\n" +
	"Flags:\r\n" +
	"{{.LocalFlags.FlagUsages | trimTrailingWhitespaces}}{{end}}{{if .HasAvailableInheritedFlags}}\r\n\r\n" +
	"Global Flags:\r\n" +
	"{{.InheritedFlags.FlagUsages | trimTrailingWhitespaces}}{{end}}\r\n\r\n"
```

to compile, please ensure you have golang installed

```
mkdir dmsgweb
cd dmsgweb
nano dmsgweb.go
```

paste the code from above and run

```
go mod init ; go mod tidy ; go mod vendor
```

execute the application with

```
go run dmsgweb.go
```

## Browse Dmsghttp websites

To browse websites inside dmsg, configure your web browser to use HTTP proxy 127.0.0.1:4445 (default in dmsgweb).

In Firefox: Preferences -> Advanced -> Network tab -> Connection Settings -> choose Manual proxy configuration, Enter HTTP proxy 127.0.0.1, Port 4445

In Chromium: run chromium executable with key

chromium --proxy-server="http://127.0.0.1:4445"

A few experimental websites over dmsg exist, including fiber.skywire.dev which can be accessed here:

http://036a70e6956061778e1883e928c1236189db14dfd446df23d83e45c321b330c91f.dmsg

**The [dmsghttp log server](https://github.com/skycoin/skywire/wiki/DMSGHTTP-logserver) can be accessed over dmsg for any skywire visor.**

 The custom dmsghttp path field in the visor's config specifies a custom path which is by default called "custom" inside the `local_path` or local folder of the skywire installation. Any files added there may be accessed over dmsghttp. If an `index.html` is added, a static website is readily possible for a skywire visor.

For advanced integration of websites over dmsg with existing websites, see the [dmsghttp](https://github.com/skycoin/skywire/wiki/dmsghttp) article