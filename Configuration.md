# Default Configuration

`services/common/load.go`

```
const (
	defaultConfigFilename         = "qitmeer.conf"
	defaultDataDirname            = "data"
	defaultLogLevel               = "info"
	defaultDebugPrintOrigins      = false
	defaultLogDirname             = "logs"
	defaultLogFilename            = "qitmeer.log"
	defaultGenerate               = false
	defaultBlockMinSize           = 0
	defaultBlockMaxSize           = 375000
	defaultMaxRPCClients          = 10
	defaultMaxRPCWebsockets       = 25
	defaultMaxRPCConcurrentReqs   = 20
	defaultMaxPeers               = 30
	defaultMiningStateSync        = false
	defaultMaxInboundPeersPerHost = 10 // The default max total of inbound peer for host
	defaultTrickleInterval        = 10 * time.Second
	defaultCacheInvalidTx         = false
)
const (
	defaultSigCacheMaxSize = 100000
)
const (
	defaultMaxOrphanTxSize = 5000
)

var (
	defaultHomeDir     = util.AppDataDir("qitmeerd", false)
	defaultConfigFile  = filepath.Join(defaultHomeDir, defaultConfigFilename)
	defaultDataDir     = filepath.Join(defaultHomeDir, defaultDataDirname)
	defaultDbType      = "ffldb"
	defaultLogDir      = filepath.Join(defaultHomeDir, defaultLogDirname)
	defaultRPCKeyFile  = filepath.Join(defaultHomeDir, "rpc.key")
	defaultRPCCertFile = filepath.Join(defaultHomeDir, "rpc.cert")
	defaultDAGType     = "phantom"
)
```

The location of default configuration file: `/Users/sshu/Library/Application Support/Qitmeerd/qitmeer.conf`. It's an INI file.