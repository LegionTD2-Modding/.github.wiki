# API reference

Generated from the docstrings by [tools/gen_api_pages.py](https://github.com/LegionTD2-Modding/ProLeak/blob/main/tools/gen_api_pages.py).

| Page | Module | Description |
|---|---|---|
| [Background tasks](API-Background-tasks) | `proleak.tasks` | Background work that never blocks the game. |
| [Camera](API-Camera) | `proleak.camera` | Read the game camera; moving it, and riding a unit in first person, needs the `actions` capability (local games only). |
| [Chat](API-Chat) | `proleak.chat` | Chat commands and messages. |
| [Errors](API-Errors) | `proleak.errors` | Exceptions raised by the ProLeak API. |
| [Game assets](API-Game-assets) | `proleak.assets` | The game's assets as this player hears and sees them: sounds, music, models, the map, effects and lighting. |
| [Game data](API-Game-data) | `proleak.data` | The game's data: units, legions, waves, mercenaries, legion spells, masterminds, king upgrades. |
| [Game modes](API-Game-modes) | `proleak.modes` | Game modes: your own rules on ProLeak's local server. |
| [Game state](API-Game-state) | `proleak.game` | Read-only view of the game: players and units. Main thread only. |
| [Logging](API-Logging) | `proleak.log` | Unified logging. <code>from&nbsp;proleak&nbsp;import&nbsp;log</code> then `log.info("...")`. |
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

<a id="on"></a>

<div class="api-signature" markdown="1">

```python
# Decorator: call the function for each dispatch of event.
def on(event: str, pre: bool = False, priority: int = 0) -> Callable[[Handler], Handler]
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

`pre=True` runs before the game acts; the handler may edit fields or `ev.cancel()`.
Post handlers (the default) run after, see final values, and never run for a cancelled
event. Higher `priority` runs first; ties go by plugin load order.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>event</code> | <code>str</code> | required | The event's name, such as `"wave.started"`, as the Events pages list them. |
| <code>pre</code> | <code>bool</code> | <code>False</code> | True runs the handler before the game acts, where it may edit fields or call `ev.cancel()`. |
| <code>priority</code> | <code>int</code> | <code>0</code> | Higher runs first; ties go by plugin load order. |

</details>

<a id="off"></a>

<div class="api-signature" markdown="1">

```python
# Remove every subscription made for fn with on.
def off(fn: Handler) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code><a href="#handler">Handler</a></code> | required | A handler given to [on](API#on). |

</details>

<a id="handler"></a>

<div class="api-signature" markdown="1">

```python
# A function that handles one dispatch of an event.
Handler = Callable[[Event], None]
```

</div>

<a id="event-class"></a>

<div class="api-signature" markdown="1">

```python
# One dispatch of an event, given to each handler.
class Event
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#event-name"><b>name</b></a></code> <sub>read-only</sub> | <code>str</code> | Event name, for example `chat.send`. |
| <code><a href="#event-pre"><b>pre</b></a></code> <sub>read-only</sub> | <code>bool</code> | True in a pre handler, False in a post handler. |
| <code><a href="#event-cancelled"><b>cancelled</b></a></code> <sub>read-only</sub> | <code>bool</code> | True once a pre handler cancelled the event. |
| <code><a href="#event-result"><b>result</b></a></code> <sub>read-only</sub> | <code>bool &#124; int &#124; float &#124; str &#124; None</code> | Return value of the original call (post handlers only, when there is one). |
| <code><a href="#event-frame"><b>frame</b></a></code> <sub>read-only</sub> | <code>int</code> | Unity frame number of the dispatch. |
| <code><a href="#event-net_ticks"><b>net_ticks</b></a></code> <sub>read-only</sub> | <code>int</code> | Game network time of the dispatch in 100 ns ticks (0 for events that carry none). |
| <code><a href="#event-info"><b>info</b></a></code> <sub>read-only</sub> | <code><a href="API-Game-data#unitinfo-class">UnitInfo</a> &#124; <a href="API-Game-data#waveinfo-class">WaveInfo</a> &#124; None</code> | The game data record of the event's unit type or wave field, or None. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#event-cancel"><b>cancel</b></a>()</code> | <code>None</code> | Stop the remaining pre handlers and the original call. |
| <code><a href="#event-fields"><b>fields</b></a>()</code> | <code>dict[str, object]</code> | All field values as a dict (converts every field; prefer attribute reads). |

### Detailed description

Read and write the event's fields as attributes (`ev.unit`, <code>ev.gold&nbsp;=&nbsp;0</code>); the events pages
list each event's fields. The object is valid only while the handler runs.

### Property documentation

<a id="event-name"></a>

<div class="api-signature" markdown="1">

```python
# Event name, for example chat.send.
name: str  # read-only
```

</div>

<a id="event-pre"></a>

<div class="api-signature" markdown="1">

```python
# True in a pre handler, False in a post handler.
pre: bool  # read-only
```

</div>

<a id="event-cancelled"></a>

<div class="api-signature" markdown="1">

```python
# True once a pre handler cancelled the event.
cancelled: bool  # read-only
```

</div>

<a id="event-result"></a>

<div class="api-signature" markdown="1">

```python
# Return value of the original call (post handlers only, when there is one).
result: bool | int | float | str | None  # read-only
```

</div>

<a id="event-frame"></a>

<div class="api-signature" markdown="1">

```python
# Unity frame number of the dispatch.
frame: int  # read-only
```

</div>

<a id="event-net_ticks"></a>

<div class="api-signature" markdown="1">

```python
# Game network time of the dispatch in 100 ns ticks (0 for events that carry
# none).
net_ticks: int  # read-only
```

</div>

<a id="event-info"></a>

<div class="api-signature" markdown="1">

```python
# The game data record of the event's unit type or wave field, or None.
info: UnitInfo | WaveInfo | None  # read-only
```

</div>

### Method documentation

<a id="event-cancel"></a>

<div class="api-signature" markdown="1">

```python
# Stop the remaining pre handlers and the original call.
def cancel() -> None
```

</div>

<a id="event-fields"></a>

<div class="api-signature" markdown="1">

```python
# All field values as a dict (converts every field; prefer attribute reads).
def fields() -> dict[str, object]
```

</div>

---

[Previous: Developer options](Developer-options) | [Next: Background tasks](API-Background-tasks)
