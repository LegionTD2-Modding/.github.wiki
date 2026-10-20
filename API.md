# API reference

Generated from the docstrings by [tools/gen_api_pages.py](https://github.com/LegionTD2-Modding/ProLeak/blob/main/tools/gen_api_pages.py).

| Page | Module | |
|---|---|---|
| [Background tasks](API-Background-tasks) | `proleak.tasks` | Background work that never blocks the game. |
| [Camera](API-Camera) | `proleak.camera` | Read the game camera; moving it, and riding a unit in first person, needs the `actions` capability (local games only). |
| [Chat](API-Chat) | `proleak.chat` | Chat commands and messages. |
| [Errors](API-Errors) | `proleak.errors` | Exceptions raised by the ProLeak API. |
| [Game data](API-Game-data) | `proleak.data` | The game's data: units, legions, waves, mercenaries, legion spells, masterminds, king upgrades. |
| [Game modes](API-Game-modes) | `proleak.modes` | Game modes: your own rules on ProLeak's local server. |
| [Game state](API-Game-state) | `proleak.game` | Read-only view of the game: players and units. Main thread only. |
| [Logging](API-Logging) | `proleak.log` | Unified logging. `from proleak import log` then `log.info("...")`. |
| [Mouse and keyboard](API-Mouse-and-keyboard) | `proleak.input` | Mouse and keyboard hooks. Handlers observe; they cannot block the game's own input. |
| [Player actions](API-Player-actions) | `proleak.actions` | Act as the player. Needs the `actions` capability (local servers). |
| [Plugin lifecycle](API-Plugin-lifecycle) | `proleak.plugins` | The calling plugin's own lifecycle. |
| [Plugin settings](API-Plugin-settings) | `proleak.settings` | Plugin settings: declared with [add](API-Plugin-settings#add) (or in plugin.yml), saved between sessions and editable from the plugin's Settings form in the Mods menu. |
| [Raw game access](API-Raw-game-access) | `proleak.advanced` | Raw access to the game, for what the event API does not cover. |
| [Server kinds](API-Server-kinds) | `proleak.server` | What kind of server the game is connected to, and what that allows. |
| [Sounds](API-Sounds) | `proleak.sfx` | Play sounds on this client only. |
| [Timers](API-Timers) | `proleak.timers` | Timers driven by the game's frame loop. All callbacks run on the main thread. |
| [User interface](API-User-interface) | `proleak.ui` | Game UI: menu entries, pages built from widgets, popups and toasts, and raw HTML panels. |
| [World](API-World) | `proleak.world` | The game world as live objects: players, teams, units and areas. Read-only. Main thread only. |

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

---

[Previous: Developer options](Developer-options) | [Next: Background tasks](API-Background-tasks)
