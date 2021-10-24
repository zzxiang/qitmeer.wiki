`node/node.go`

```
// Node works as a server container for all service can be registered.
// such as p2p, rpc, ws etc.
type Node struct {
    // ...
    // network server
    peerServer *p2p.Service
```

`p2p/service.go`

How to determine which peer server to connect?

`config/config.go`

```
BootstrapNodes []string `long:"bootstrapnode" description:"The address of bootstrap node."`
```