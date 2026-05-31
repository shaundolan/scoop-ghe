# scoop-ghe

A [Scoop](https://scoop.sh) bucket for **Dubhlan-Ghe** — a deterministic-first AI agent runtime
(CLI `ghe` + desktop app). Binaries are served from the public mirror
[`shaundolan/ghe-dist`](https://github.com/shaundolan/ghe-dist) so installs work without
authenticating to the private source repo.

## Install

```powershell
scoop bucket add ghe https://github.com/shaundolan/scoop-ghe
scoop install ghe            # the `ghe` command-line tool
scoop install dubhlan-ghe    # the desktop application
```

`ghe` ships with the Smior provider as the default (`GOOSE_PROVIDER=smior`,
`GOOSE_MODEL=dolan-three-tier`). Point it at your Smior cortex with `GOOSE_PROVIDER__HOST`
(default `http://127.0.0.1:9100`), or run `ghe configure` to pick a different provider.

## Update

```powershell
scoop update ghe
scoop update dubhlan-ghe
```

## Manifests

- `bucket/ghe.json` — the `ghe` CLI (extracted from the Windows zip release asset).
- `bucket/dubhlan-ghe.json` — the desktop app (portable, from the win32-x64 zip).

Manifest `hash` fields are refreshed against each release of `ghe-dist`
(`scoop update` / `checkver` keeps them current via the `autoupdate` block).
