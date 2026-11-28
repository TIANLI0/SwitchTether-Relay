# Working on SwitchTether Relay (humans and coding agents)

Optional self-hosted relay for SwitchTether (phone ↔ desktop when no direct path exists). The
protocol is specified in the desktop repository: https://github.com/TIANLI0/SwitchTether,
`docs/RELAY.md`; the desktop client is `src-tauri/crates/switchtether-core/src/relay.rs` there.
A protocol change is made in that spec first, then here and in the desktop client together.

## Hard rules

1. The relay is a byte pipe: it never terminates the end-to-end TLS, holds no TLS keys and
   stores nothing. Never add endpoints beyond `/v1/tunnel` and `/healthz`.
2. Never log relay keys, MACs or access tokens; fingerprints are shortened to 8 hex chars.
3. Do not commit keys (`.env`, `relay-keys.txt`, `*.keys`), tokens or certificates.
4. Never fake test results.

## Checks before committing

```bash
gofmt -l .        # must print nothing
go vet ./...
go test -race -count=1 ./...
docker build -t switchtether-relay .
```
