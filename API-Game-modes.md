# Game modes

```python
from proleak import modes
```

Game modes: your own rules on ProLeak's local server.

## Classes

| Class | Description |
|---|---|
| <code><a href="#bot-class"><b>Bot</b></a></code> | A bot to seat on a lane with [Lane.bot](API-Game-modes#lane-bot); [bots](API-Game-modes#bots-class) makes them. |
| <code><a href="#bots-class"><b>bots</b></a></code> | The bots a mode seats on its lanes. |
| <code><a href="#lane-class"><b>Lane</b></a></code> | One lane, set during setup: who holds it. |
| <code><a href="#lanes-class"><b>Lanes</b></a></code> | The lanes of a game, by slot: `game.lanes[1]` is the [Lane](API-Game-modes#lane-class) of slot 1. |
| <code><a href="#player-class"><b>Player</b></a></code> | A player by slot. |
| <code><a href="#unit-class"><b>Unit</b></a></code> | A server unit by id. |
| <code><a href="#system-class"><b>System</b></a></code> | One system of the server, such as `game.economy`. |
| <code><a href="#commands-class"><b>Commands</b></a></code> | The chat commands of the mode's server (`game.commands`): the game's `-` commands. |
| <code><a href="#gate-class"><b>Gate</b></a></code> | A side's corridor gate (the 2v2 map has one each side). |
| <code><a href="#game-class"><b>Game</b></a></code> | The server-side game of the running mode. |
| <code><a href="#serverevent-class"><b>ServerEvent</b></a></code> | A server event: its units are server units, its players `Player`, and `ev.game` the game. |

## Functions

| Returns | Function | Description |
|---|---|---|
| <code>Callable[[<a href="#setup">Setup</a>], <a href="#setup">Setup</a>]</code> | <code><a href="#mode"><b>mode</b></a>(name: str, *, title: str, subtitle: str, image: str &#124; None = None, tooltip: str &#124; None = None, hue: float &#124; None = None, info: str &#124; None = None, info_popup: str &#124; None = None, map: str &#124; None = None, players: int &#124; None = None, assets: list[str] &#124; None = None)</code> | Registers a game mode of this plugin; decorates its `setup(game)`. |
| <code>Callable[[<a href="#serverhandler">ServerHandler</a>], <a href="#serverhandler">ServerHandler</a>]</code> | <code><a href="#on"><b>on</b></a>(event: str, pre: bool = False, priority: int = 0)</code> | Subscribes a server-scope handler, called while this plugin's mode runs. |
| <code>None</code> | <code><a href="#play"><b>play</b></a>(name: str)</code> | Starts a local game with this plugin's mode `name`; raises `ModeError` with the reason. |
| <code>list[dict]</code> | <code><a href="#list_modes"><b>list_modes</b></a>()</code> | Every mode: the default game first, then each plugin's, as dicts (id, owner, name, title, map, players). |
| <code><a href="#game-class">Game</a></code> | <code><a href="#game"><b>game</b></a>()</code> | The running mode's game (server scope only). |

## Values

| Type | Value | Description |
|---|---|---|
| <code>type</code> | <code><a href="#setup"><b>Setup</b></a></code> | A mode's `setup(game)`, run once on the server before the first client connects. |
| <code>type</code> | <code><a href="#serverhandler"><b>ServerHandler</b></a></code> | A server-scope handler: it gets one [ServerEvent](API-Game-modes#serverevent-class). |

## Detailed description

A mode runs in two places. Its client-scope code is the rest of your plugin (`proleak.on`,
`ui`, ...). Its server scope is the code this module calls: the `setup` given to `mode`, the
handlers given to `on`, and the policies and timers they set. Only server-scope code of the mode
the server runs reaches the server; anything else raises `NotAllowedHere`.

Server scope must be deterministic: use `game.random` and the server clock (`game.tick`,
`game.after`, `game.every`), never `random` or `time`, so a game replays the same.

## Function documentation

<a id="mode"></a>

### `mode`

<details class="api-signature" markdown="1">
<summary><code><b>mode</b>(name, *, title, subtitle, image, tooltip, hue, info, info_popup, map, players, assets) -&gt; Callable[[Setup], Setup]</code></summary>

```python
def mode(
    name: str,
    *,
    title: str,
    subtitle: str,
    image: str | None = None,
    tooltip: str | None = None,
    hue: float | None = None,
    info: str | None = None,
    info_popup: str | None = None,
    map: str | None = None,
    players: int | None = None,
    assets: list[str] | None = None,
) -> Callable[[Setup], Setup]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The mode's name within the plugin: letters, digits, `_` and `-`. |
| <code>title</code> | <code>str</code> | required | The card's title, the mode's name as players see it. |
| <code>subtitle</code> | <code>str</code> | required | The line under the title. |
| <code>image</code> | <code>str &#124; None</code> | <code>None</code> | A PNG or JPG in the plugin's folder, at most 2 MB. None: ProLeak's helmet. |
| <code>tooltip</code> | <code>str &#124; None</code> | <code>None</code> | Shown below the subtitle while the pointer is on the card. |
| <code>hue</code> | <code>float &#124; None</code> | <code>None</code> | The colour of the glow round the card under the pointer, in degrees on the colour wheel (0 red, 120 green, 240 blue). None: purple, 275. |
| <code>info</code> | <code>str &#124; None</code> | <code>None</code> | The text of a link under the card, as the game's Ranked FAQ; give it with `info_popup`. |
| <code>info_popup</code> | <code>str &#124; None</code> | <code>None</code> | The text the link opens in a popup. A blank line starts a paragraph, and a paragraph whose lines all start with <code>-&nbsp;</code> is a list. |
| <code>map</code> | <code>str &#124; None</code> | <code>None</code> | `"legiontd2"` (the classic map) or `"legiontd2_2v2"`. None: `local_map` when set, otherwise the map the lanes call for. |
| <code>players</code> | <code>int &#124; None</code> | <code>None</code> | The players a side the mode is made for. None: it does not say. |
| <code>assets</code> | <code>list[str] &#124; None</code> | <code>None</code> | The game's sounds, models and effects only the mode uses, as [assets.register](API-Game-assets#register) takes them. |

</details>

Registers a game mode of this plugin; decorates its `setup(game)`.

`setup` runs on the server once, before the first client connects: it sets the lanes, switches
systems off and replaces policies. The mode gets a card on the game's Solo & Co-op screen, after
the game's own cards, made of `title`, `subtitle`, `image`, `tooltip`, `hue` and the info link.

Without `map`, the game plays `local_map` when it is set, and otherwise the map its lanes call
for: the 2v2 map when `setup` seats two lanes a side or fewer, all of them lanes of that map,
and the classic map otherwise. To find out, `setup` runs on the classic map first, then again on the
2v2 map when the lanes fit there, so it should do nothing but set the game up.

The game loads the mode's `assets` as its server starts, its loading screen waits for them,
and the plugin may use them while its mode plays. `play(name)` starts the mode from code.

<a id="on"></a>

### `on`

<details class="api-signature" markdown="1">
<summary><code><b>on</b>(event, pre, priority) -&gt; Callable[[ServerHandler], ServerHandler]</code></summary>

```python
def on(
    event: str,
    pre: bool = False,
    priority: int = 0,
) -> Callable[[ServerHandler], ServerHandler]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>event</code> | <code>str</code> | required | A server event's name, such as `"wave.started"`. |
| <code>pre</code> | <code>bool</code> | <code>False</code> | True runs the handler before the server acts, where it may change editable fields or cancel. |
| <code>priority</code> | <code>int</code> | <code>0</code> | Higher runs first; ties go by plugin load order. |

</details>

Subscribes a server-scope handler, called while this plugin's mode runs.

`ev` is a server event: its units are server units (`Unit`), its players `Player`, and
`ev.game` is the game.

<a id="play"></a>

### `play`

<details class="api-signature" markdown="1">
<summary><code><b>play</b>(name) -&gt; None</code></summary>

```python
def play(name: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The mode's name, as [mode](API-Game-modes#mode) registered it. |

</details>

Starts a local game with this plugin's mode `name`; raises `ModeError` with the reason.

<a id="list_modes"></a>

### `list_modes`

<div class="api-signature" markdown="1">

```python
def list_modes() -> list[dict]
```

</div>

Every mode: the default game first, then each plugin's, as dicts (id, owner, name, title, map, players).

<a id="game"></a>

### `game`

<div class="api-signature" markdown="1">

```python
def game() -> Game
```

</div>

The running mode's game (server scope only).

## Value documentation

<a id="setup"></a>

### `Setup`

<div class="api-signature" markdown="1">

```python
Setup = Callable[[Game], None]
```

</div>

A mode's `setup(game)`, run once on the server before the first client connects.

<a id="serverhandler"></a>

### `ServerHandler`

<div class="api-signature" markdown="1">

```python
ServerHandler = Callable[[ServerEvent], None]
```

</div>

A server-scope handler: it gets one [ServerEvent](API-Game-modes#serverevent-class).

<a id="bot-class"></a>

## Bot class

A bot to seat on a lane with [Lane.bot](API-Game-modes#lane-bot); [bots](API-Game-modes#bots-class) makes them.

<a id="bots-class"></a>

## bots class

The bots a mode seats on its lanes.

| Returns | Method | Description |
|---|---|---|
| <code><a href="#bot-class">Bot</a></code> | <code><a href="#bots-basic"><b>basic</b></a>(king_heal: float = 0.0)</code> | ProLeak's basic bot: it picks a legion, builds for the next wave, buys workers, sends with Auto Income (Auto Power once a teammate sends) and heals its king with King Regen after a wave took more than `king_heal` of its life. |

### Method documentation

<a id="bots-basic"></a>

#### `basic`

<details class="api-signature" markdown="1">
<summary><code><b>basic</b>(king_heal) -&gt; Bot</code></summary>

```python
def basic(king_heal: float = 0.0) -> Bot
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>king_heal</code> | <code>float</code> | <code>0.0</code> | The share of its king's life, 0 to 1, a wave may take before the bot buys King Regen; 0 heals after any loss. |

</details>

ProLeak's basic bot: it picks a legion, builds for the next wave, buys workers, sends with
Auto Income (Auto Power once a teammate sends) and heals its king with King Regen after a
wave took more than `king_heal` of its life.

<a id="lane-class"></a>

## Lane class

One lane, set during setup: who holds it.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#lane-kind"><b>kind</b></a></code> <sub>read-only</sub> | Who holds it: `"human"`, `"bot"`, `"idle"` or `"closed"`. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#lane-human"><b>human</b></a>()</code> | The player takes it. |
| <code>None</code> | <code><a href="#lane-bot"><b>bot</b></a>(ai: <a href="#bot-class">Bot</a>)</code> | A bot takes it, such as `bots.basic()`. |
| <code>None</code> | <code><a href="#lane-idle"><b>idle</b></a>()</code> | The lane plays: its waves come, nobody builds. |
| <code>None</code> | <code><a href="#lane-closed"><b>closed</b></a>()</code> | The lane is shut: its waves never come. |

### Property documentation

<a id="lane-kind"></a>

#### `kind`

<div class="api-signature" markdown="1">

```python
kind: str  # read-only
```

</div>

Who holds it: `"human"`, `"bot"`, `"idle"` or `"closed"`.

### Method documentation

<a id="lane-human"></a>

#### `human`

<div class="api-signature" markdown="1">

```python
def human() -> None
```

</div>

The player takes it.

<a id="lane-bot"></a>

#### `bot`

<details class="api-signature" markdown="1">
<summary><code><b>bot</b>(ai) -&gt; None</code></summary>

```python
def bot(ai: Bot) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>ai</code> | <code><a href="#bot-class">Bot</a></code> | required | The bot, such as `bots.basic()`. |

</details>

A bot takes it, such as `bots.basic()`.

<a id="lane-idle"></a>

#### `idle`

<div class="api-signature" markdown="1">

```python
def idle() -> None
```

</div>

The lane plays: its waves come, nobody builds.

<a id="lane-closed"></a>

#### `closed`

<div class="api-signature" markdown="1">

```python
def closed() -> None
```

</div>

The lane is shut: its waves never come.

<a id="lanes-class"></a>

## Lanes class

The lanes of a game, by slot: `game.lanes[1]` is the [Lane](API-Game-modes#lane-class) of slot 1.

<a id="player-class"></a>

## Player class

A player by slot. Setting a resource shows it at once.

| Type | Property | Description |
|---|---|---|
| <code>int</code> | <code><a href="#player-slot"><b>slot</b></a></code> <sub>read-only</sub> | Its slot, 1 to 8. |
| <code>int</code> | <code><a href="#player-gold"><b>gold</b></a></code> | Gold in hand. |
| <code>int</code> | <code><a href="#player-mythium"><b>mythium</b></a></code> | Mythium in hand. |
| <code>int</code> | <code><a href="#player-income"><b>income</b></a></code> | Gold it earns each wave. |
| <code>int</code> | <code><a href="#player-workers"><b>workers</b></a></code> | Workers it has. |
| <code>int</code> | <code><a href="#player-value"><b>value</b></a></code> <sub>read-only</sub> | The value of its fighters. |

### Property documentation

<a id="player-slot"></a>

#### `slot`

<div class="api-signature" markdown="1">

```python
slot: int  # read-only
```

</div>

Its slot, 1 to 8.

<a id="player-gold"></a>

#### `gold`

<div class="api-signature" markdown="1">

```python
gold: int
```

</div>

Gold in hand.

<a id="player-mythium"></a>

#### `mythium`

<div class="api-signature" markdown="1">

```python
mythium: int
```

</div>

Mythium in hand.

<a id="player-income"></a>

#### `income`

<div class="api-signature" markdown="1">

```python
income: int
```

</div>

Gold it earns each wave.

<a id="player-workers"></a>

#### `workers`

<div class="api-signature" markdown="1">

```python
workers: int
```

</div>

Workers it has.

<a id="player-value"></a>

#### `value`

<div class="api-signature" markdown="1">

```python
value: int  # read-only
```

</div>

The value of its fighters.

<a id="unit-class"></a>

## Unit class

A server unit by id.

| Type | Property | Description |
|---|---|---|
| <code>int</code> | <code><a href="#unit-id"><b>id</b></a></code> <sub>read-only</sub> | Its id. |
| <code>str</code> | <code><a href="#unit-type"><b>type</b></a></code> <sub>read-only</sub> | Its unit type id, such as `crab_unit_id`. |
| <code>int</code> | <code><a href="#unit-owner"><b>owner</b></a></code> <sub>read-only</sub> | Its owner's slot. |
| <code>int</code> | <code><a href="#unit-lane"><b>lane</b></a></code> <sub>read-only</sub> | The slot of the lane it is in; 0 for none. |
| <code>float</code> | <code><a href="#unit-x"><b>x</b></a></code> <sub>read-only</sub> | Map x position. |
| <code>float</code> | <code><a href="#unit-z"><b>z</b></a></code> <sub>read-only</sub> | Map z position. |
| <code>bool</code> | <code><a href="#unit-alive"><b>alive</b></a></code> <sub>read-only</sub> | True while it is alive. |
| <code>float</code> | <code><a href="#unit-life"><b>life</b></a></code> <sub>read-only</sub> | Its life now; setting it shows the change at once. |
| <code>bool</code> | <code><a href="#unit-controlled"><b>controlled</b></a></code> <sub>read-only</sub> | True: the mode drives it, it follows only the mode's orders. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#unit-order_move"><b>order_move</b></a>(x: float, z: float)</code> | Walk to map point <code>(x,&nbsp;z)</code>. |
| <code>None</code> | <code><a href="#unit-order_attack"><b>order_attack</b></a>(target: <a href="#unit-class">Unit</a>)</code> | Attack `target`, even one this unit ignores (the order lifts the ignore). |
| <code>None</code> | <code><a href="#unit-ignore"><b>ignore</b></a>(target: <a href="#unit-class">Unit</a>)</code> | Never take `target` as a target, and drop it at once if attacking it. |
| <code>None</code> | <code><a href="#unit-unignore"><b>unignore</b></a>(target: <a href="#unit-class">Unit</a>)</code> | Let the unit take `target` as a target again. |
| <code>None</code> | <code><a href="#unit-kill"><b>kill</b></a>()</code> | It dies at once; nobody earns its bounty. |

### Property documentation

<a id="unit-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: int  # read-only
```

</div>

Its id.

<a id="unit-type"></a>

#### `type`

<div class="api-signature" markdown="1">

```python
type: str  # read-only
```

</div>

Its unit type id, such as `crab_unit_id`.

<a id="unit-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: int  # read-only
```

</div>

Its owner's slot.

<a id="unit-lane"></a>

#### `lane`

<div class="api-signature" markdown="1">

```python
lane: int  # read-only
```

</div>

The slot of the lane it is in; 0 for none.

<a id="unit-x"></a>

#### `x`

<div class="api-signature" markdown="1">

```python
x: float  # read-only
```

</div>

Map x position.

<a id="unit-z"></a>

#### `z`

<div class="api-signature" markdown="1">

```python
z: float  # read-only
```

</div>

Map z position.

<a id="unit-alive"></a>

#### `alive`

<div class="api-signature" markdown="1">

```python
alive: bool  # read-only
```

</div>

True while it is alive.

<a id="unit-life"></a>

#### `life`

<div class="api-signature" markdown="1">

```python
life: float  # read-only
```

</div>

Its life now; setting it shows the change at once.

<a id="unit-controlled"></a>

#### `controlled`

<div class="api-signature" markdown="1">

```python
controlled: bool  # read-only
```

</div>

True: the mode drives it, it follows only the mode's orders.

### Method documentation

<a id="unit-order_move"></a>

#### `order_move`

<details class="api-signature" markdown="1">
<summary><code><b>order_move</b>(x, z) -&gt; None</code></summary>

```python
def order_move(x: float, z: float) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |

</details>

Walk to map point <code>(x,&nbsp;z)</code>.

<a id="unit-order_attack"></a>

#### `order_attack`

<details class="api-signature" markdown="1">
<summary><code><b>order_attack</b>(target) -&gt; None</code></summary>

```python
def order_attack(target: Unit) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>target</code> | <code><a href="#unit-class">Unit</a></code> | required | A server [Unit](API-Game-modes#unit-class) of the game. |

</details>

Attack `target`, even one this unit ignores (the order lifts the ignore).

<a id="unit-ignore"></a>

#### `ignore`

<details class="api-signature" markdown="1">
<summary><code><b>ignore</b>(target) -&gt; None</code></summary>

```python
def ignore(target: Unit) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>target</code> | <code><a href="#unit-class">Unit</a></code> | required | A server [Unit](API-Game-modes#unit-class) of the game. |

</details>

Never take `target` as a target, and drop it at once if attacking it.

The unit picks another target or walks on. A later unit given `target`'s id is not
ignored.

<a id="unit-unignore"></a>

#### `unignore`

<details class="api-signature" markdown="1">
<summary><code><b>unignore</b>(target) -&gt; None</code></summary>

```python
def unignore(target: Unit) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>target</code> | <code><a href="#unit-class">Unit</a></code> | required | A server [Unit](API-Game-modes#unit-class) of the game. |

</details>

Let the unit take `target` as a target again.

<a id="unit-kill"></a>

#### `kill`

<div class="api-signature" markdown="1">

```python
def kill() -> None
```

</div>

It dies at once; nobody earns its bounty.

<a id="system-class"></a>

## System class

One system of the server, such as `game.economy`.

| Type | Property | Description |
|---|---|---|
| <code>bool</code> | <code><a href="#system-enabled"><b>enabled</b></a></code> <sub>read-only</sub> | Whether the system runs; assign False to switch it off. |

### Detailed description

`enabled` switches the whole system on or off. Each policy the system has is an attribute:
assign a function to replace the game's rule, or None to bring it back. The [Game](API-Game-modes#game-class)
properties list each system's policies, and the [Policies](Game-modes#policies) section of the
Game modes guide gives each policy's arguments and answer.

### Property documentation

<a id="system-enabled"></a>

#### `enabled`

<div class="api-signature" markdown="1">

```python
enabled: bool  # read-only
```

</div>

Whether the system runs; assign False to switch it off.

<a id="commands-class"></a>

## Commands class

The chat commands of the mode's server (`game.commands`): the game's `-` commands.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#commands-cheats"><b>cheats</b></a></code> <sub>read-only</sub> | `"off"` (the default): never. |
| <code>list[str]</code> | <code><a href="#commands-names"><b>names</b></a></code> <sub>read-only</sub> | Every command the server answers, without its `-`. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#commands-allow"><b>allow</b></a>(fn: Callable[[<a href="#player-class">Player</a>], bool &#124; None] &#124; None)</code> | Decides who may cheat and type `-debug`. |
| <code>bool</code> | <code><a href="#commands-enabled"><b>enabled</b></a>(name: str)</code> | Whether the command `name` (without its `-`) answers. |
| <code>None</code> | <code><a href="#commands-enable"><b>enable</b></a>(name: str)</code> | Switches the command `name` back on. |
| <code>None</code> | <code><a href="#commands-disable"><b>disable</b></a>(name: str)</code> | Switches the command `name` off: typed, it does nothing, as an unknown command. |

### Detailed description

The cheats (`-gold`, `-wave`, `-maphack`, ...) work only while the game's debug mode is on, and
[cheats](API-Game-modes#commands-cheats) decides when that is. The [Chat commands](Game-modes#chat-commands)
section of the Game modes guide lists every command.

### Property documentation

<a id="commands-cheats"></a>

#### `cheats`

<div class="api-signature" markdown="1">

```python
cheats: str  # read-only
```

</div>

`"off"` (the default): never. `"debug"`: once a player types `-debug`, as in an official
custom game. `"on"`: from the start.

<a id="commands-names"></a>

#### `names`

<div class="api-signature" markdown="1">

```python
names: list[str]  # read-only
```

</div>

Every command the server answers, without its `-`.

### Method documentation

<a id="commands-allow"></a>

#### `allow`

<details class="api-signature" markdown="1">
<summary><code><b>allow</b>(fn) -&gt; None</code></summary>

```python
def allow(fn: Callable[[Player], bool | None] | None) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable[[<a href="#player-class">Player</a>], bool &#124; None] &#124; None</code> | required | Called with each [Player](API-Game-modes#player-class); True or None allows the player, False refuses. None: every player may. |

</details>

Decides who may cheat and type `-debug`.

<a id="commands-enabled"></a>

#### `enabled`

<details class="api-signature" markdown="1">
<summary><code><b>enabled</b>(name) -&gt; bool</code></summary>

```python
def enabled(name: str) -> bool
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The command's name without its `-`, such as `"gold"`. |

</details>

Whether the command `name` (without its `-`) answers.

<a id="commands-enable"></a>

#### `enable`

<details class="api-signature" markdown="1">
<summary><code><b>enable</b>(name) -&gt; None</code></summary>

```python
def enable(name: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The command's name without its `-`, such as `"gold"`. |

</details>

Switches the command `name` back on.

<a id="commands-disable"></a>

#### `disable`

<details class="api-signature" markdown="1">
<summary><code><b>disable</b>(name) -&gt; None</code></summary>

```python
def disable(name: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The command's name without its `-`, such as `"gold"`. |

</details>

Switches the command `name` off: typed, it does nothing, as an unknown command.

<a id="gate-class"></a>

## Gate class

A side's corridor gate (the 2v2 map has one each side).

| Type | Property | Description |
|---|---|---|
| <code>bool</code> | <code><a href="#gate-is_open"><b>is_open</b></a></code> <sub>read-only</sub> | True while units walk through it. |
| <code>float &#124; None</code> | <code><a href="#gate-life"><b>life</b></a></code> <sub>read-only</sub> | None, or the life of a closed gate the waiting wave must break: it opens when the life is gone. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#gate-open"><b>open</b></a>()</code> | Opens it now: the units it held go on. |
| <code>None</code> | <code><a href="#gate-close"><b>close</b></a>()</code> | Closes it: the next units to reach it wait. |

### Property documentation

<a id="gate-is_open"></a>

#### `is_open`

<div class="api-signature" markdown="1">

```python
is_open: bool  # read-only
```

</div>

True while units walk through it.

<a id="gate-life"></a>

#### `life`

<div class="api-signature" markdown="1">

```python
life: float | None  # read-only
```

</div>

None, or the life of a closed gate the waiting wave must break: it opens when the life is gone.

### Method documentation

<a id="gate-open"></a>

#### `open`

<div class="api-signature" markdown="1">

```python
def open() -> None
```

</div>

Opens it now: the units it held go on.

<a id="gate-close"></a>

#### `close`

<div class="api-signature" markdown="1">

```python
def close() -> None
```

</div>

Closes it: the next units to reach it wait.

<a id="game-class"></a>

## Game class

The server-side game of the running mode.

| Type | Property | Description |
|---|---|---|
| <code><a href="#system-class">System</a></code> | <code><a href="#game-economy"><b>economy</b></a></code> <sub>read-only</sub> | Income, kill bounty and mythium. |
| <code><a href="#system-class">System</a></code> | <code><a href="#game-building"><b>building</b></a></code> <sub>read-only</sub> | Building fighters. |
| <code><a href="#system-class">System</a></code> | <code><a href="#game-waves"><b>waves</b></a></code> <sub>read-only</sub> | The waves: what comes, and the build time before it. |
| <code><a href="#system-class">System</a></code> | <code><a href="#game-movement"><b>movement</b></a></code> <sub>read-only</sub> | How units walk their lane. |
| <code><a href="#system-class">System</a></code> | <code><a href="#game-combat"><b>combat</b></a></code> <sub>read-only</sub> | Damage and target choice. |
| <code><a href="#system-class">System</a></code> | <code><a href="#game-mercenaries"><b>mercenaries</b></a></code> <sub>read-only</sub> | Hiring and sending mercenaries. |
| <code><a href="#system-class">System</a></code> | <code><a href="#game-spells"><b>spells</b></a></code> <sub>read-only</sub> | The legion spells offered at wave 11. |
| <code><a href="#system-class">System</a></code> | <code><a href="#game-notices"><b>notices</b></a></code> <sub>read-only</sub> | The messages and sounds that tell players what happens. |
| <code><a href="#system-class">System</a></code> | <code><a href="#game-bots"><b>bots</b></a></code> <sub>read-only</sub> | The bots on the lanes. |
| <code><a href="#system-class">System</a></code> | <code><a href="#game-gates"><b>gates</b></a></code> <sub>read-only</sub> | The corridor gates of the 2v2 map. |
| <code><a href="#commands-class">Commands</a></code> | <code><a href="#game-commands"><b>commands</b></a></code> <sub>read-only</sub> | The chat commands: when the cheats work, who may use them, which commands answer. |
| <code><a href="#lanes-class">Lanes</a></code> | <code><a href="#game-lanes"><b>lanes</b></a></code> <sub>read-only</sub> | The lanes by slot, 1 to 8: `game.lanes[1]`. |
| <code>list[<a href="#player-class">Player</a>]</code> | <code><a href="#game-players"><b>players</b></a></code> <sub>read-only</sub> | The players in the game. |
| <code>int</code> | <code><a href="#game-wave"><b>wave</b></a></code> <sub>read-only</sub> | The wave being played or built for. |
| <code>int</code> | <code><a href="#game-tick"><b>tick</b></a></code> <sub>read-only</sub> | The server clock, in milliseconds. |

| Returns | Method | Description |
|---|---|---|
| <code>list[<a href="#unit-class">Unit</a>]</code> | <code><a href="#game-units"><b>units</b></a>(owner: int &#124; None = None, lane: int &#124; None = None, type: str &#124; None = None)</code> | The units alive; given `owner` (a slot), `lane` (a slot) or `type`, only those that match. |
| <code><a href="#gate-class">Gate</a></code> | <code><a href="#game-gate"><b>gate</b></a>(side: str)</code> | The `"west"` or `"east"` corridor gate. |
| <code><a href="#unit-class">Unit</a></code> | <code><a href="#game-unit"><b>unit</b></a>(id: int)</code> | The unit with this id. |
| <code>int</code> | <code><a href="#game-random"><b>random</b></a>(n: int)</code> | A number from 0 to n - 1 from the game's own seeded stream. |
| <code>float</code> | <code><a href="#game-random_float"><b>random_float</b></a>()</code> | A number from 0 up to 1 from the game's own seeded stream. |
| <code>int</code> | <code><a href="#game-after"><b>after</b></a>(ms: int, fn: Callable[[], None])</code> | Runs fn() once, ms from now on the server clock; returns the timer. |
| <code>int</code> | <code><a href="#game-every"><b>every</b></a>(ms: int, fn: Callable[[], None])</code> | Runs fn() every ms until cancelled or the game ends; returns the timer. |
| <code>None</code> | <code><a href="#game-cancel"><b>cancel</b></a>(timer: int)</code> | Stops a timer from `after` or `every`. |
| <code><a href="#unit-class">Unit</a></code> | <code><a href="#game-spawn"><b>spawn</b></a>(type: str, owner: int, x: float, z: float)</code> | A new unit of `type` for the `owner` slot at (x, z); it stands until ordered. |

### Property documentation

<a id="game-economy"></a>

#### `economy`

<div class="api-signature" markdown="1">

```python
economy: System  # read-only
```

</div>

Income, kill bounty and mythium. Policies: `income`, `bounty`, `mythium_rate`.

<a id="game-building"></a>

#### `building`

<div class="api-signature" markdown="1">

```python
building: System  # read-only
```

</div>

Building fighters. Policies: `can_build`, `cost`.

<a id="game-waves"></a>

#### `waves`

<div class="api-signature" markdown="1">

```python
waves: System  # read-only
```

</div>

The waves: what comes, and the build time before it. Policies: `units`, `build_seconds`, `next_wave`.

<a id="game-movement"></a>

#### `movement`

<div class="api-signature" markdown="1">

```python
movement: System  # read-only
```

</div>

How units walk their lane. Policies: `route`.

<a id="game-combat"></a>

#### `combat`

<div class="api-signature" markdown="1">

```python
combat: System  # read-only
```

</div>

Damage and target choice. Policies: `damage`, `target`.

<a id="game-mercenaries"></a>

#### `mercenaries`

<div class="api-signature" markdown="1">

```python
mercenaries: System  # read-only
```

</div>

Hiring and sending mercenaries. Policies: `stock`, `delivery`.

<a id="game-spells"></a>

#### `spells`

<div class="api-signature" markdown="1">

```python
spells: System  # read-only
```

</div>

The legion spells offered at wave 11. Policies: `offer`.

<a id="game-notices"></a>

#### `notices`

<div class="api-signature" markdown="1">

```python
notices: System  # read-only
```

</div>

The messages and sounds that tell players what happens. It has no policies.

<a id="game-bots"></a>

#### `bots`

<div class="api-signature" markdown="1">

```python
bots: System  # read-only
```

</div>

The bots on the lanes. It has no policies.

<a id="game-gates"></a>

#### `gates`

<div class="api-signature" markdown="1">

```python
gates: System  # read-only
```

</div>

The corridor gates of the 2v2 map. Policies: `holds`, `opens`.

<a id="game-commands"></a>

#### `commands`

<div class="api-signature" markdown="1">

```python
commands: Commands  # read-only
```

</div>

The chat commands: when the cheats work, who may use them, which commands answer.

<a id="game-lanes"></a>

#### `lanes`

<div class="api-signature" markdown="1">

```python
lanes: Lanes  # read-only
```

</div>

The lanes by slot, 1 to 8: `game.lanes[1]`. Set who holds each one in `setup`.

<a id="game-players"></a>

#### `players`

<div class="api-signature" markdown="1">

```python
players: list[Player]  # read-only
```

</div>

The players in the game.

<a id="game-wave"></a>

#### `wave`

<div class="api-signature" markdown="1">

```python
wave: int  # read-only
```

</div>

The wave being played or built for.

<a id="game-tick"></a>

#### `tick`

<div class="api-signature" markdown="1">

```python
tick: int  # read-only
```

</div>

The server clock, in milliseconds.

### Method documentation

<a id="game-units"></a>

#### `units`

<details class="api-signature" markdown="1">
<summary><code><b>units</b>(owner, lane, type) -&gt; list[Unit]</code></summary>

```python
def units(
    owner: int | None = None,
    lane: int | None = None,
    type: str | None = None,
) -> list[Unit]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>owner</code> | <code>int &#124; None</code> | <code>None</code> | Keeps the units this slot owns. None: any owner. |
| <code>lane</code> | <code>int &#124; None</code> | <code>None</code> | Keeps the units on this slot's lane. None: any lane. |
| <code>type</code> | <code>str &#124; None</code> | <code>None</code> | Keeps the units of this unit type id, such as `peewee_unit_id`. None: any type. |

</details>

The units alive; given `owner` (a slot), `lane` (a slot) or `type`, only those that match.

<a id="game-gate"></a>

#### `gate`

<details class="api-signature" markdown="1">
<summary><code><b>gate</b>(side) -&gt; Gate</code></summary>

```python
def gate(side: str) -> Gate
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>side</code> | <code>str</code> | required | `"west"` or `"east"`. |

</details>

The `"west"` or `"east"` corridor gate.

<a id="game-unit"></a>

#### `unit`

<details class="api-signature" markdown="1">
<summary><code><b>unit</b>(id) -&gt; Unit</code></summary>

```python
def unit(id: int) -> Unit
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>id</code> | <code>int</code> | required | The unit's id. |

</details>

The unit with this id.

<a id="game-random"></a>

#### `random`

<details class="api-signature" markdown="1">
<summary><code><b>random</b>(n) -&gt; int</code></summary>

```python
def random(n: int) -> int
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>n</code> | <code>int</code> | required | How many numbers to draw from; above 0. |

</details>

A number from 0 to n - 1 from the game's own seeded stream.

<a id="game-random_float"></a>

#### `random_float`

<div class="api-signature" markdown="1">

```python
def random_float() -> float
```

</div>

A number from 0 up to 1 from the game's own seeded stream.

<a id="game-after"></a>

#### `after`

<details class="api-signature" markdown="1">
<summary><code><b>after</b>(ms, fn) -&gt; int</code></summary>

```python
def after(ms: int, fn: Callable[[], None]) -> int
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>ms</code> | <code>int</code> | required | How long from now, in milliseconds of the server clock. |
| <code>fn</code> | <code>Callable[[], None]</code> | required | The function to call, without arguments. |

</details>

Runs fn() once, ms from now on the server clock; returns the timer.

<a id="game-every"></a>

#### `every`

<details class="api-signature" markdown="1">
<summary><code><b>every</b>(ms, fn) -&gt; int</code></summary>

```python
def every(ms: int, fn: Callable[[], None]) -> int
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>ms</code> | <code>int</code> | required | The time between two calls, in milliseconds of the server clock. |
| <code>fn</code> | <code>Callable[[], None]</code> | required | The function to call, without arguments. |

</details>

Runs fn() every ms until cancelled or the game ends; returns the timer.

<a id="game-cancel"></a>

#### `cancel`

<details class="api-signature" markdown="1">
<summary><code><b>cancel</b>(timer) -&gt; None</code></summary>

```python
def cancel(timer: int) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>timer</code> | <code>int</code> | required | The timer [after](API-Game-modes#game-after) or [every](API-Game-modes#game-every) returned. |

</details>

Stops a timer from `after` or `every`.

<a id="game-spawn"></a>

#### `spawn`

<details class="api-signature" markdown="1">
<summary><code><b>spawn</b>(type, owner, x, z) -&gt; Unit</code></summary>

```python
def spawn(type: str, owner: int, x: float, z: float) -> Unit
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>type</code> | <code>str</code> | required | The unit type id, such as `peewee_unit_id`. |
| <code>owner</code> | <code>int</code> | required | The slot that owns the unit. |
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |

</details>

A new unit of `type` for the `owner` slot at (x, z); it stands until ordered.

<a id="serverevent-class"></a>

## ServerEvent class

A server event: its units are server units, its players `Player`, and `ev.game` the game.

Inherits <code><a href="API#event-class">Event</a></code>.

| Type | Property | Description |
|---|---|---|
| <code><a href="#game-class">Game</a></code> | <code><a href="#serverevent-game"><b>game</b></a></code> <sub>read-only</sub> | The game of the running mode. |

### Property documentation

<a id="serverevent-game"></a>

#### `game`

<div class="api-signature" markdown="1">

```python
game: Game  # read-only
```

</div>

The game of the running mode.

---

[Previous: Game data](API-Game-data) | [Next: Game state](API-Game-state)
