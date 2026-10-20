# API reference

Generated from the docstrings by [tools/gen_api_pages.py](https://github.com/LegionTD2-Modding/ProLeak/blob/main/tools/gen_api_pages.py).

| Module | |
|---|---|
| [`proleak.actions`](API-actions) | Act as the player. Needs the `actions` capability (casual and local servers). |
| [`proleak.advanced`](API-advanced) | Raw access to the game, for what the event API does not cover. |
| [`proleak.camera`](API-camera) | Read the game camera; moving it, and riding a unit in first person, needs the `actions` capability. |
| [`proleak.chat`](API-chat) | Chat commands and messages. |
| [`proleak.data`](API-data) | The game's data: units, legions, waves, mercenaries, legion spells, masterminds, king upgrades. |
| [`proleak.errors`](API-errors) | Exceptions raised by the ProLeak API. |
| [`proleak.game`](API-game) | Read-only view of the game: players and units. Main thread only. |
| [`proleak.input`](API-input) | Mouse and keyboard hooks. Handlers observe; they cannot block the game's own input. |
| [`proleak.log`](API-log) | Unified logging. `from proleak import log` then `log.info("...")`. |
| [`proleak.modes`](API-modes) | Game modes: your own rules on ProLeak's local server. |
| [`proleak.plugins`](API-plugins) | The calling plugin's own lifecycle. |
| [`proleak.server`](API-server) | What kind of server the game is connected to, and what that allows. |
| [`proleak.settings`](API-settings) | Plugin settings: declared with [add](API-settings#add) (or in plugin.yml), saved between sessions and editable from the plugin's Settings form in the Mods menu. |
| [`proleak.sfx`](API-sfx) | Play sounds on this client only. |
| [`proleak.tasks`](API-tasks) | Background work that never blocks the game. |
| [`proleak.timers`](API-timers) | Timers driven by the game's frame loop. All callbacks run on the main thread. |
| [`proleak.ui`](API-ui) | Game UI without HTML: menu entries, pages built from widgets, popups and toasts. |
| [`proleak.world`](API-world) | The game world as live objects: players, teams, units and areas. Read-only. Main thread only. |

## Event handlers

### on

```python
on(event, pre=False, priority=0)
```

Decorator: call the function for each dispatch of `event`.

`pre=True` runs before the game acts; the handler may edit fields or `ev.cancel()`.
Post handlers (the default) run after, see final values, and never run for a cancelled
event. Higher `priority` runs first; ties go by plugin load order.

### off

```python
off(fn)
```

Remove every subscription made for `fn` with [on](API#on).
