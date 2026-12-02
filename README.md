# yomi-connect-sdk-go

The Go SDK for [Yomi Connect](https://connect.yomi.watch), the service that gives a Yomi server a
name and a certificate, and pairs TVs with it.

- `protocol`: the shared request and response types, the error codes, request signing and
  verification (Ed25519), and the validation of addresses and pairing codes. Used by both
  the Connect service and its clients.
- `client`: the HTTP client a server uses to talk to Connect. Every request except
  `Register` is signed with the server's key.

[yomi-server](https://github.com/yomiwatch/yomi-server) uses both. No dependencies outside the
Go standard library.

```sh
go get github.com/yomiwatch/yomi-connect-sdk-go@latest
```

```go
import (
	"github.com/yomiwatch/yomi-connect-sdk-go/client"
	"github.com/yomiwatch/yomi-connect-sdk-go/protocol"
)
```

## Development

Requires Go 1.27.

```sh
go vet ./...
go test -race ./...
gofmt -l .     # prints nothing when everything is formatted
```

A change to the protocol is a change for both sides: release a new version here, then update
yomi-connect and yomi-server to it.

## License

[Mozilla Public License 2.0](LICENSE). You may use this SDK in any program, open or closed;
changes to the files of this SDK itself must be shared under the same license. MPL-2.0 is
compatible with the (A)GPL, so it can be used in yomi-server (AGPL-3.0).
