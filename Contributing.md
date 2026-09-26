# Contributing

Pull requests are welcome.

For large changes, open an issue first.

When **user-facing** behavior changes:

- Update [README.md](https://github.com/HardDie/ytmemchat_wails/blob/main/README.md).
  - Short facts only.
- Update the matching wiki page.

When the **window UI** changes, run `make screenshots`.

[CURSOR.md](https://github.com/HardDie/ytmemchat_wails/blob/main/CURSOR.md) describes:

- Porting a module.
- Tests.
- Godoc.
- ADRs.

Match Go style in [HardDie/ytmemchat](https://github.com/HardDie/ytmemchat).

How to clone and build is in the repository [README](https://github.com/HardDie/ytmemchat_wails/blob/main/README.md#from-source).

```bash
make help              # all targets
make dev
make build
make screenshots       # refresh docs/screenshots/window.gif
make test              # unit tests (race); CI runs these commands then integration
make test-integration
make test-all
make doc PKG=./internal/tts
make doc-all PKG=./internal/tts
```

GitHub Actions (`.github/workflows/test.yml`) runs, in order:

1. The same `go test` commands as `make test`.
2. Then `make test-integration`.

When it runs:

- On every push and pull request.
- It does not invoke `make`.

A release tag publishes archives:

- Push a `vMAJOR.MINOR.PATCH` tag.
- Example: `ytmemchat-v0.1.0-linux-amd64.tar.gz`.
- Workflow: `.github/workflows/release.yml`.

## Package documentation

Each Go package needs:

- A package comment.
- Comments on all exports.

How to check:

- From the repository root: `make doc-all PKG=./internal/<package>`.
- Optional HTML: `go run golang.org/x/pkgsite/cmd/pkgsite@latest -http localhost:8081`.

| Package | Status | Check docs |
|---|---|---|
| `internal/config` | Implemented | `go doc -all ./internal/config` |
| `internal/youtube` | Ported | `go doc -all ./internal/youtube` |
| `internal/youtube/quota` | Implemented | `go doc -all ./internal/youtube/quota` |
| `internal/youtube/nokey` | Ported | `go doc -all ./internal/youtube/nokey` |
| `internal/obs` | Ported | `go doc -all ./internal/obs` |
| `internal/alerts` | Ported | `go doc -all ./internal/alerts` |
| `internal/tts` | Ported | `go doc -all ./internal/tts` |
| `internal/hotkey` | Implemented | `go doc -all ./internal/hotkey` |
| `internal/secret` | Implemented | `go doc -all ./internal/secret` |
| `internal/update` | Implemented | `go doc -all ./internal/update` |
| `package main` (App core) | Implemented | `go doc -all .` |
