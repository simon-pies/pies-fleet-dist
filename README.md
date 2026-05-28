# pies-fleet (binaries)

Public release-asset mirror of [`pies-fleet`](https://github.com/simon-pies/pies-fleet) (source private).

`pies-fleet` is a Go CLI for remote management of PIES Studio installs — the remote analogue of `local-run.sh`. SSH-key auth, single static binary.

## Install

### macOS (Apple Silicon)

```bash
curl -sL https://github.com/simon-pies/pies-fleet-dist/releases/latest/download/pies-fleet-darwin-arm64.tar.gz | tar xz
sudo mv pies-fleet-darwin-arm64 /usr/local/bin/pies-fleet
pies-fleet --version
```

### macOS (Intel) / Linux / Windows

Pick the matching asset from the [latest release](https://github.com/simon-pies/pies-fleet-dist/releases/latest):

| OS | Arch | Asset |
|---|---|---|
| macOS | Apple Silicon | `pies-fleet-darwin-arm64.tar.gz` |
| macOS | Intel | `pies-fleet-darwin-amd64.tar.gz` |
| Linux | x86_64 | `pies-fleet-linux-amd64.tar.gz` |
| Linux | ARM64 | `pies-fleet-linux-arm64.tar.gz` |
| Windows | x86_64 | `pies-fleet-windows-amd64.zip` |

## First run

```bash
pies-fleet init                       # writes ~/.pies-fleet/servers.yaml
$EDITOR ~/.pies-fleet/servers.yaml
ssh-copy-id user@your-vm              # one-time per server
pies-fleet status <server>
```

See `pies-fleet --help` for the full command list.
