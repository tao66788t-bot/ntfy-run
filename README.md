# ntfy-run

Run a command, get notified on your phone when it finishes.

Supports **[ntfy.sh](https://ntfy.sh)** (iOS + Android) and **[Bark](https://github.com/Finb/Bark)** (iOS).

## Quick start

```bash
# 1. Install Bark from iOS App Store (author: Finb), copy your key from the home screen
# 2. Run:
curl -sSL https://raw.githubusercontent.com/tao66788t-bot/ntfy-run/main/install.sh | bash -s BARK_KEY

# 3. Restart terminal, then:
ntfy-run -m "hello world"
```

## Usage

### Wrap a command

```bash
ntfy-run make build
ntfy-run -T "Training done" python train.py
ntfy-run --fail-only ./run-tests.sh         # only notify on failure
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
| `--click URL` | Open URL on tap |
| `--backend ntfy|bark` | Switch backend |
| `-t, --topic` | ntfy topic |
| `--key` | Bark device key |
| `-s, --server` | Server URL (for self-hosted) |

### Config

`~/.ntfy-run/config`:

```bash
NTFY_BACKEND="bark"          # or "ntfy"
BARK_KEY="your-key"          # Bark device key
NTFY_TOPIC="your-topic"      # ntfy topic
```

## Backends

| Backend | Platforms | Setup |
|---------|-----------|-------|
| [Bark](https://github.com/Finb/Bark) | iOS | Install app, copy key, done |
| [ntfy](https://ntfy.sh) | iOS, Android, Web | Install app, subscribe to topic |

## Requirements

- bash 3.0+
- curl
- A phone with Bark or ntfy installed
