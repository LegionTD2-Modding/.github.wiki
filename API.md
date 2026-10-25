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

### `on`

<details class="api-signature" markdown="1">
<summary><code><b>on</b>(event, pre, priority) -&gt; Callable[[Handler], Handler]</code></summary>

```python
def on(event: str, pre: bool = False, priority: int = 0) -> Callable[[Handler], Handler]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>event</code> | <code>str</code> | required | The event's name, such as `"wave.started"`, as the Events pages list them. |
| <code>pre</code> | <code>bool</code> | <code>False</code> | True runs the handler before the game acts, where it may edit fields or call `ev.cancel()`. |
| <code>priority</code> | <code>int</code> | <code>0</code> | Higher runs first; ties go by plugin load order. |

</details>

Decorator: call the function for each dispatch of `event`.

`pre=True` runs before the game acts; the handler may edit fields or `ev.cancel()`.
Post handlers (the default) run after, see final values, and never run for a cancelled
event. Higher `priority` runs first; ties go by plugin load order.

<a id="off"></a>

### `off`

<details class="api-signature" markdown="1">
<summary><code><b>off</b>(fn) -&gt; None</code></summary>

```python
def off(fn: Handler) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code><a href="#handler">Handler</a></code> | required | A handler given to [on](API#on). |

</details>

Remove every subscription made for `fn` with [on](API#on).

<a id="handler"></a>

### `Handler`

<div class="api-signature" markdown="1">

```python
Handler = Callable[[Event], None]
```

</div>

A function that handles one dispatch of an event.

<a id="event-class"></a>

## Event class

One dispatch of an event, given to each handler.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#event-name"><b>name</b></a></code> <sub>read-only</sub> | Event name, for example `chat.send`. |
| <code>bool</code> | <code><a href="#event-pre"><b>pre</b></a></code> <sub>read-only</sub> | True in a pre handler, False in a post handler. |
| <code>bool</code> | <code><a href="#event-cancelled"><b>cancelled</b></a></code> <sub>read-only</sub> | True once a pre handler cancelled the event. |
| <code>bool &#124; int &#124; float &#124; str &#124; None</code> | <code><a href="#event-result"><b>result</b></a></code> <sub>read-only</sub> | Return value of the original call (post handlers only, when there is one). |
| <code>int</code> | <code><a href="#event-frame"><b>frame</b></a></code> <sub>read-only</sub> | Unity frame number of the dispatch. |
| <code>int</code> | <code><a href="#event-net_ticks"><b>net_ticks</b></a></code> <sub>read-only</sub> | Game network time of the dispatch in 100 ns ticks (0 for events that carry none). |
| <code><a href="API-Game-data#unitinfo-class">UnitInfo</a> &#124; <a href="API-Game-data#waveinfo-class">WaveInfo</a> &#124; None</code> | <code><a href="#event-info"><b>info</b></a></code> <sub>read-only</sub> | The game data record of the event's unit type or wave field, or None. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#event-cancel"><b>cancel</b></a>()</code> | Stop the remaining pre handlers and the original call. |
| <code>dict[str, object]</code> | <code><a href="#event-fields"><b>fields</b></a>()</code> | All field values as a dict (converts every field; prefer attribute reads). |

### Detailed description

Read and write the event's fields as attributes (`ev.unit`, <code>ev.gold&nbsp;=&nbsp;0</code>); the events pages
list each event's fields. The object is valid only while the handler runs.

### Property documentation

<a id="event-name"></a>

#### `name`

<div class="api-signature" markdown="1">

```python
name: str  # read-only
```

</div>

Event name, for example `chat.send`.

<a id="event-pre"></a>

#### `pre`

<div class="api-signature" markdown="1">

```python
pre: bool  # read-only
```

</div>

True in a pre handler, False in a post handler.

<a id="event-cancelled"></a>

#### `cancelled`

<div class="api-signature" markdown="1">

```python
cancelled: bool  # read-only
```

</div>

True once a pre handler cancelled the event.

<a id="event-result"></a>

#### `result`

<div class="api-signature" markdown="1">

```python
result: bool | int | float | str | None  # read-only
```

</div>

Return value of the original call (post handlers only, when there is one).

<a id="event-frame"></a>

#### `frame`

<div class="api-signature" markdown="1">

```python
frame: int  # read-only
```

</div>

Unity frame number of the dispatch.

<a id="event-net_ticks"></a>

#### `net_ticks`

<div class="api-signature" markdown="1">

```python
net_ticks: int  # read-only
```

</div>

Game network time of the dispatch in 100 ns ticks (0 for events that carry none).

<a id="event-info"></a>

#### `info`

<div class="api-signature" markdown="1">

```python
info: UnitInfo | WaveInfo | None  # read-only
```

</div>

The game data record of the event's unit type or wave field, or None.

### Method documentation

<a id="event-cancel"></a>

#### `cancel`

<div class="api-signature" markdown="1">

```python
def cancel() -> None
```

</div>

Stop the remaining pre handlers and the original call.

<a id="event-fields"></a>

#### `fields`

<div class="api-signature" markdown="1">

```python
def fields() -> dict[str, object]
```

</div>

All field values as a dict (converts every field; prefer attribute reads).

---

[Previous: Developer options](Developer-options) | [Next: Background tasks](API-Background-tasks)
