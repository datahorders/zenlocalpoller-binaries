# zenlocalpoller-binaries

**Releases-only artifact host.** This repository contains *no source code* — only
compiled binaries and the config reference for [ZenLocalPoller].

The source of truth lives on GitLab: **`zendrive-users/zenlocalpoller`**.

## What's published

Every release attaches:

| Asset | Description |
|-------|-------------|
| `zenlocalpoller` | Linux `amd64` static binary (CGO disabled) |
| `zenlocalpoller-darwin-arm64` | macOS Apple Silicon binary |
| `sample.yml` | Annotated config reference for that version — copy to `config.yml` and edit |

The `sample.yml` shipped with a release matches the config schema understood by the
binaries in that same release, so download both together.

## Install

Grab the latest from the [Releases] page:

```bash
# Linux
curl -L -o zenlocalpoller \
  https://github.com/datahorders/zenlocalpoller-binaries/releases/latest/download/zenlocalpoller
chmod +x zenlocalpoller

# Config
curl -L -o config.yml \
  https://github.com/datahorders/zenlocalpoller-binaries/releases/latest/download/sample.yml
$EDITOR config.yml
```

## Configuration

ZenLocalPoller reads `config.yml` from its working directory. Start from the
`sample.yml` bundled with the matching release — it documents every option
(MQTT, CephFS monitor, autoscan servers, rclone, logging).

[ZenLocalPoller]: https://gitlab.zenterprise.org/zendrive-users/zenlocalpoller
[Releases]: https://github.com/datahorders/zenlocalpoller-binaries/releases
