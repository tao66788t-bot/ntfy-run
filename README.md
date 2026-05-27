# ntfy-run

Run a command, get notified on your phone when it finishes.

Supports **Feishu/Lark** (push via bot), **[Bark](https://github.com/Finb/Bark)** (iOS), and **[ntfy.sh](https://ntfy.sh)** (iOS + Android).

## Quick start

### Feishu (default)

```bash
# Prerequisite: lark-cli installed and configured
curl -sSL https://raw.githubusercontent.com/tao66788t-bot/ntfy-run/main/install.sh | bash

# Edit ~/.ntfy-run/config, set your Feishu open_id:
#   FEISHU_USER_ID="ou_xxx"

# Restart terminal, then:
ntfy-run -m "hello world"
```

### Bark

```bash
# 1. Install Bark from iOS App Store, copy your key
# 2. Run:
curl -sSL https://raw.githubusercontent.com/tao66788t-bot/ntfy-run/main/install.sh | bash -s BARK_KEY
```

## Usage

### Wrap a command

```bash
ntfy-run make build
ntfy-run -T "Training done" python train.py
ntfy-run --fail-only ./run-tests.sh
ntfy-run --click "https://ci.example.com" ./deploy.sh
```

### Send a message

```bash
ntfy-run -m "deploy complete"
ntfy-run -T "Alert" -m "pipeline down"
```

### Options

| Option | Description |
|--------|-------------|
| `-T, --title` | Notification title |
| `-m, --message` | Send a message directly (no command) |
| `-p, --priority` | ntfy: min/low/default/high/max; bark: active/timeSensitive/passive |
| `--fail-only` | Only notify on failure |
| `--click URL` | Open URL on tap (bark/ntfy only) |
| `--backend feishu/bark/ntfy` | Switch backend |
| `-u, --user-id` | Feishu user open_id |
| `--key` | Bark device key |
| `-t, --topic` | ntfy topic |

## Backends

| Backend | Platforms | Push | Setup |
|---------|-----------|------|-------|
| **Feishu** | iOS, Android | Yes (bot push) | lark-cli + open_id |
| [Bark](https://github.com/Finb/Bark) | iOS | Yes | Install app, copy key |
| [ntfy](https://ntfy.sh) | iOS, Android, Web | Yes | Install app, subscribe |

## Requirements

- bash 3.0+
- curl
- Feishu: [lark-cli](https://github.com/larksuite/lark-cli)
- Bark: Bark iOS app
- ntfy: ntfy app (iOS/Android)
