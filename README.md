# Mailcubby Scoop bucket

Official [Scoop](https://scoop.sh) bucket for [Mailcubby](https://mailcubby.dev) on Windows.

## Install

```powershell
scoop bucket add mailcubby https://github.com/mailcubby/scoop-bucket
scoop install mailcubby
```

## Upgrade

```powershell
scoop update mailcubby
```

## Run

```powershell
mailcubby serve
```

Web UI: http://localhost:8025 · SMTP: `localhost:1025`.

See the [Mailcubby install guide](https://github.com/mailcubby/mailcubby/blob/main/docs/install.md#windows-winget-scoop-or-zip) for loopback-only settings and background startup via Windows Task Scheduler.
