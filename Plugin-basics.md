# Plugin basics

A plugin is a folder in `ProLeak/plugins/` holding a `plugin.yml` and Python files. The folder
name equals the plugin id. [Your first plugin](Your-first-plugin) walks through making one; this
page describes each part.

```
ProLeak/plugins/kidev.twitch-names/
  plugin.yml        the manifest
  main.py           the entry file
  names.py          more modules, imported with relative imports
  vendor/           pure-Python dependencies (optional)
```

**Contents**

- [plugin.yml](#pluginyml)
- [Loading and unloading](#loading-and-unloading)
- [Threads](#threads)
- [Time budgets and faults](#time-budgets-and-faults)
- [Logging](#logging)

## plugin.yml

```yaml
# ProLeak/plugins/kidev.twitch-names/plugin.yml
id: kidev.twitch-names
name: Twitch names
version: 1.2.0
author: kidev
description: Shows Twitch follower names above your units.
proleak: ">=0.1,<0.2"
entry: main.py
depends:
  - kidev.utils >=1.0
update:
  github: kidev/ltd2-twitch-names
settings:
  refresh_seconds: {type: int, min: 10, max: 600, default: 60, label: Refresh every}
  channel:         {type: string, default: "", label: Channel}
  style:           {type: choice, values: [small, large], default: small}
```

| Key | Required | Meaning |
|---|---|---|
| `id` | yes | Lowercase letters and digits, with single `.` or `-` between them; at most 64 characters. |
| `name` | yes | Display name. |
| `version` | yes | Semantic version of the plugin. |
| `author` | yes | Author name. |
| `description` | no | One line for the Mods menu. |
| `proleak` | yes | Range of ProLeak versions the plugin works with. Outside it the plugin is `unavailable`. |
| `entry` | no | Python file to import, `main.py` by default. |
| `depends` | no | List of `<id> <range>`. Dependencies load first. |
| `update` | no | `github: owner/repo`, where releases are published. A registry install checks it against the registry entry (see [Publishing plugins](Publishing-plugins)). |
| `settings` | no | Settings declared in the manifest, as an alternative to `settings.add` (see [Plugin settings](Plugin-settings#settings-in-pluginyml)). |

ProLeak validates the manifest before running any Python. An unknown key, a missing required
key or a bad value refuses the plugin, and the Mods menu shows the key and the reason.

> [!NOTE]
> **Two ids, one module**
>
> Two plugin ids can map to the same Python module name (`a.b` and `a-b` both become
> `proleak_plugins.a_b`). The plugin later in load order is then refused, with a reason naming
> the other one.

## Loading and unloading

ProLeak imports the entry file inside the package `proleak_plugins.<id>` (with `.` and `-` in
the id turned into `_`), so files in the plugin folder import each other with relative imports
(`from .names import parse`). A `vendor/` folder inside the plugin goes on `sys.path` for
pure-Python dependencies.

Two optional functions in the entry file run as the plugin loads and unloads:

```python
def on_load(ctx):
    ctx.log.info(f"loaded from {ctx.dir}")


def on_unload():
    pass
```

| `ctx` member | Meaning |
|---|---|
| `id` | The plugin id. |
| `dir` | The plugin folder. |
| `settings` | The plugin's settings, read as attributes (`ctx.settings.channel`) or with `get`, `set` and `as_dict`. |
| `log` | The plugin's logger. |
| `data_dir` | A folder the plugin may write to: `ProLeak/data/<id>`. |

On unload ProLeak calls `on_unload()`, then releases everything the plugin registered, newest
first: handlers, commands, timers, threads, menu items, pages, popups, panels, scripts,
nameplates, key watches and patches. Unloading a plugin unloads its dependents first.

The Mods menu reloads, enables and disables plugins. `proleak.plugins.reload()` reloads the
calling plugin at the next frame boundary; the handler that called it finishes first. In dev
mode (`dev: true` in [Settings](Settings)) a plugin also reloads when a file in its folder
changes.

## Threads

Handlers, UI callbacks and timers run on the game's main thread. Game APIs, `proleak.on`,
`chat` and `ui` work there only, and raise `WrongThread` elsewhere. `log` and
`tasks.call_soon_main` work from any thread.

Long work goes to a worker thread with `tasks.run_in_thread` (see [Chat, camera, input and
more](Chat-camera-input-and-more#tasks)). Sleeping, waiting or blocking on a socket in a main-thread handler
raises `BlockingCallOnMainThread`.

## Time budgets and faults

| Code | Budget |
|---|---|
| Handlers, UI callbacks, timers | 50 ms |
| `on_load`, `on_unload` | 2 s |

Past the budget ProLeak raises `PluginTimeout` inside the handler, lets the game continue with
the event unchanged, and unloads the plugin as `faulted`. The player can raise a plugin's
budgets in [Settings](Settings) (`budgets:`).

An exception in a handler is logged with its traceback, and the event goes on as if that
handler had done nothing. Five exceptions from one plugin within 10 s unload it as `faulted`.

> [!WARNING]
> **What ProLeak cannot contain**
>
> A crash inside a C extension takes the game down with it. A loop that catches
> `BaseException` swallows `PluginTimeout`, and a call blocked inside native code sees the
> timeout only when it returns.

## Logging

`log.debug`, `log.info`, `log.warning` and `log.error` write as the calling plugin to the
BepInEx console, `ProLeak/logs/<id>.log` and the **Logs** tab of the Mods page. `print` and the
`logging` module inside a plugin go to the same place.

```python
from proleak import log

log.info("ready")
```

---

[Previous: Your first plugin](Your-first-plugin) | [Next: Handling events](Handling-events)
