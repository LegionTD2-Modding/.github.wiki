# Settings

ProLeak's own settings live in `ProLeak/config/proleak.yml` in the game folder. The Mods menu
changes the common ones (recording, the stream, disabled plugins); the rest are edited in the
file. Each plugin keeps its settings in its own file, `ProLeak/config/<id>.yml`, edited from the
plugin's **Settings** button.

```yaml
dev: false            # true: developer mode
chat_prefix: "!"      # prefix of chat commands
disabled: []          # plugin ids that stay unloaded
budgets:              # per-plugin time budgets
  kidev.twitch-names: {handler_ms: 50, load_ms: 2000}
record: false         # true: record every game to ProLeak/recordings
stream: false         # true: start the event stream with the game
```

A value of the wrong type falls back to the default for that key, with a warning in the log; the
rest of the file still applies. An unknown key is ignored with a warning.

**Contents**

- [General](#general)
- [Features](#features)
- [Developer mode](#developer-mode)

## General

| Key | Default | Meaning |
|---|---|---|
| `chat_prefix` | `"!"` | The prefix of chat commands: 1 to 3 characters, no spaces. |
| `disabled` | `[]` | Plugin ids that stay unloaded. The Mods menu's **Disable** adds to it. |
| `budgets` | none | Per-plugin time budgets: `handler_ms` for handlers (50 by default) and `load_ms` for loading and unloading (2000). See [Plugin basics](Plugin-basics#time-budgets-and-faults). |
| `run_anyway` | `[]` | Parts of ProLeak to run on a changed game version anyway; Mods > Advanced > Game version keeps it. See [Troubleshooting](Troubleshooting#another-game-version). |

## Features

| Key | Default | Meaning |
|---|---|---|
| `record` | `false` | Record every game. See [Replaying your games](Replaying-your-games). |
| `stream` | `false` | Start the event stream with the game. See [Streaming events](Streaming-events). |
| `stream_port` | `47600` | The stream's port on `127.0.0.1`, from 1024 to 65535. |
| `stream_origins` | `[]` | Browser pages allowed to connect to the stream. |
| `stream_token` | made at first start | The stream's token; Mods > Advanced > **New token** replaces it. |

## Developer mode

`dev: true` turns on developer mode:

- a plugin reloads when a file in its folder changes;
- the main menu shows **ProLeak modes**, which starts [local games](Local-games), and the
  `local_*` keys set them up;
- the [developer options](Developer-options) apply: captures, drift dumps, and local installs and
  updates.

---

[Previous: Installing](Installing) | [Next: Server rules](Server-rules)
