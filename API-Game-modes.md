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

| Function | Returns | Description |
|---|---|---|
| <code><a href="#mode"><b>mode</b></a>(name: str, *, title: str, subtitle: str, image: str &#124; None = None, tooltip: str &#124; None = None, hue: float &#124; None = None, info: str &#124; None = None, info_popup: str &#124; None = None, map: str &#124; None = None, players: int &#124; None = None, assets: list[str] &#124; None = None)</code> | <code>Callable[[<a href="#setup">Setup</a>], <a href="#setup">Setup</a>]</code> | Registers a game mode of this plugin; decorates its `setup(game)`. |
| <code><a href="#on"><b>on</b></a>(event: str, pre: bool = False, priority: int = 0)</code> | <code>Callable[[<a href="#serverhandler">ServerHandler</a>], <a href="#serverhandler">ServerHandler</a>]</code> | Subscribes a server-scope handler, called while this plugin's mode runs. |
| <code><a href="#play"><b>play</b></a>(name: str)</code> | <code>None</code> | Starts a local game with this plugin's mode `name`; raises `ModeError` with the reason. |
| <code><a href="#list_modes"><b>list_modes</b></a>()</code> | <code>list[dict]</code> | Every mode: the default game first, then each plugin's, as dicts (id, owner, name, title, map, players). |
| <code><a href="#game"><b>game</b></a>()</code> | <code><a href="#game-class">Game</a></code> | The running mode's game (server scope only). |

## Values

| Value | Type | Description |
|---|---|---|
| <code><a href="#setup"><b>Setup</b></a></code> | <code>type</code> | A mode's `setup(game)`, run once on the server before the first client connects. |
| <code><a href="#serverhandler"><b>ServerHandler</b></a></code> | <code>type</code> | A server-scope handler: it gets one [ServerEvent](API-Game-modes#serverevent-class). |

## Detailed description

A mode runs in two places. Its client-scope code is the rest of your plugin (`proleak.on`,
`ui`, ...). Its server scope is the code this module calls: the `setup` given to `mode`, the
handlers given to `on`, and the policies and timers they set. Only server-scope code of the mode
the server runs reaches the server; anything else raises `NotAllowedHere`.

Server scope must be deterministic: use `game.random` and the server clock (`game.tick`,
`game.after`, `game.every`), never `random` or `time`, so a game replays the same.

## Function documentation

<a id="mode"></a>

<div class="api-signature" markdown="1">

```python
# Registers a game mode of this plugin; decorates its setup(game).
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

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

`setup` runs on the server once, before the first client connects: it sets the lanes, switches
systems off and replaces policies. The mode gets a card on the game's Solo & Co-op screen, after
the game's own cards, made of `title`, `subtitle`, `image`, `tooltip`, `hue` and the info link.

Without `map`, the game plays `local_map` when it is set, and otherwise the map its lanes call
for: the 2v2 map when `setup` seats two lanes a side or fewer, all of them lanes of that map,
and the classic map otherwise. To find out, `setup` runs on the classic map first, then again on the
2v2 map when the lanes fit there, so it should do nothing but set the game up.

The game loads the mode's `assets` as its server starts, its loading screen waits for them,
and the plugin may use them while its mode plays. `play(name)` starts the mode from code.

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

<a id="on"></a>

<div class="api-signature" markdown="1">

```python
# Subscribes a server-scope handler, called while this plugin's mode runs.
def on(
    event: str,
    pre: bool = False,
    priority: int = 0,
) -> Callable[[ServerHandler], ServerHandler]
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

`ev` is a server event: its units are server units (`Unit`), its players `Player`, and
`ev.game` is the game.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>event</code> | <code>str</code> | required | A server event's name, such as `"wave.started"`. |
| <code>pre</code> | <code>bool</code> | <code>False</code> | True runs the handler before the server acts, where it may change editable fields or cancel. |
| <code>priority</code> | <code>int</code> | <code>0</code> | Higher runs first; ties go by plugin load order. |

</details>

<a id="play"></a>

<div class="api-signature" markdown="1">

```python
# Starts a local game with this plugin's mode name; raises ModeError with
# the reason.
def play(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The mode's name, as [mode](API-Game-modes#mode) registered it. |

</details>

<a id="list_modes"></a>

<div class="api-signature" markdown="1">

```python
# Every mode: the default game first, then each plugin's, as dicts (id,
# owner, name, title, map, players).
def list_modes() -> list[dict]
```

</div>

<a id="game"></a>

<div class="api-signature" markdown="1">

```python
# The running mode's game (server scope only).
def game() -> Game
```

</div>

## Value documentation

<a id="setup"></a>

<div class="api-signature" markdown="1">

```python
# A mode's setup(game), run once on the server before the first client
# connects.
Setup = Callable[[Game], None]
```

</div>

<a id="serverhandler"></a>

<div class="api-signature" markdown="1">

```python
# A server-scope handler: it gets one ServerEvent.
ServerHandler = Callable[[ServerEvent], None]
```

</div>

<a id="bot-class"></a>

<div class="api-signature" markdown="1">

```python
# A bot to seat on a lane with Lane.bot; bots makes them.
class Bot
```

</div>

<a id="bots-class"></a>

<div class="api-signature" markdown="1">

```python
# The bots a mode seats on its lanes.
class bots
```

</div>

| Method | Returns | Description |
|---|---|---|
| <code><a href="#bots-basic"><b>basic</b></a>(king_heal: float = 0.0)</code> | <code><a href="#bot-class">Bot</a></code> | ProLeak's basic bot: it picks a legion, builds for the next wave, buys workers, sends with Auto Income (Auto Power once a teammate sends) and heals its king with King Regen after a wave took more than `king_heal` of its life. |

### Method documentation

<a id="bots-basic"></a>

<div class="api-signature" markdown="1">

```python
# ProLeak's basic bot: it picks a legion, builds for the next wave, buys
# workers, sends with Auto Income (Auto Power once a teammate sends) and
# heals its king with King Regen after a wave took more than king_heal of
# its life.
def basic(king_heal: float = 0.0) -> Bot
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>king_heal</code> | <code>float</code> | <code>0.0</code> | The share of its king's life, 0 to 1, a wave may take before the bot buys King Regen; 0 heals after any loss. |

</details>

<a id="lane-class"></a>

<div class="api-signature" markdown="1">

```python
# One lane, set during setup: who holds it.
class Lane
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#lane-kind"><b>kind</b></a></code> <sub>read-only</sub> | <code>str</code> | Who holds it: `"human"`, `"bot"`, `"idle"` or `"closed"`. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#lane-human"><b>human</b></a>()</code> | <code>None</code> | The player takes it. |
| <code><a href="#lane-bot"><b>bot</b></a>(ai: <a href="#bot-class">Bot</a>)</code> | <code>None</code> | A bot takes it, such as `bots.basic()`. |
| <code><a href="#lane-idle"><b>idle</b></a>()</code> | <code>None</code> | The lane plays: its waves come, nobody builds. |
| <code><a href="#lane-closed"><b>closed</b></a>()</code> | <code>None</code> | The lane is shut: its waves never come. |

### Property documentation

<a id="lane-kind"></a>

<div class="api-signature" markdown="1">

```python
# Who holds it: "human", "bot", "idle" or "closed".
kind: str  # read-only
```

</div>

### Method documentation

<a id="lane-human"></a>

<div class="api-signature" markdown="1">

```python
# The player takes it.
def human() -> None
```

</div>

<a id="lane-bot"></a>

<div class="api-signature" markdown="1">

```python
# A bot takes it, such as bots.basic().
def bot(ai: Bot) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>ai</code> | <code><a href="#bot-class">Bot</a></code> | required | The bot, such as `bots.basic()`. |

</details>

<a id="lane-idle"></a>

<div class="api-signature" markdown="1">

```python
# The lane plays: its waves come, nobody builds. Its player never readies,
# so wave 1 waits for its timer.
def idle() -> None
```

</div>

<a id="lane-closed"></a>

<div class="api-signature" markdown="1">

```python
# The lane is shut: its waves never come.
def closed() -> None
```

</div>

<a id="lanes-class"></a>

<div class="api-signature" markdown="1">

```python
# The lanes of a game, by slot: game.lanes[1] is the Lane of slot 1.
class Lanes
```

</div>

<a id="player-class"></a>

<div class="api-signature" markdown="1">

```python
# A player by slot. Setting a resource shows it at once.
class Player
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#player-slot"><b>slot</b></a></code> <sub>read-only</sub> | <code>int</code> | Its slot, 1 to 8. |
| <code><a href="#player-gold"><b>gold</b></a></code> | <code>int</code> | Gold in hand. |
| <code><a href="#player-mythium"><b>mythium</b></a></code> | <code>int</code> | Mythium in hand. |
| <code><a href="#player-income"><b>income</b></a></code> | <code>int</code> | Gold it earns each wave. |
| <code><a href="#player-workers"><b>workers</b></a></code> | <code>int</code> | Workers it has. |
| <code><a href="#player-value"><b>value</b></a></code> <sub>read-only</sub> | <code>int</code> | The value of its fighters. |

### Property documentation

<a id="player-slot"></a>

<div class="api-signature" markdown="1">

```python
# Its slot, 1 to 8.
slot: int  # read-only
```

</div>

<a id="player-gold"></a>

<div class="api-signature" markdown="1">

```python
# Gold in hand.
gold: int
```

</div>

<a id="player-mythium"></a>

<div class="api-signature" markdown="1">

```python
# Mythium in hand.
mythium: int
```

</div>

<a id="player-income"></a>

<div class="api-signature" markdown="1">

```python
# Gold it earns each wave.
income: int
```

</div>

<a id="player-workers"></a>

<div class="api-signature" markdown="1">

```python
# Workers it has.
workers: int
```

</div>

<a id="player-value"></a>

<div class="api-signature" markdown="1">

```python
# The value of its fighters.
value: int  # read-only
```

</div>

<a id="unit-class"></a>

<div class="api-signature" markdown="1">

```python
# A server unit by id.
class Unit
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#unit-id"><b>id</b></a></code> <sub>read-only</sub> | <code>int</code> | Its id. |
| <code><a href="#unit-type"><b>type</b></a></code> <sub>read-only</sub> | <code>str</code> | Its unit type id, such as `crab_unit_id`. |
| <code><a href="#unit-owner"><b>owner</b></a></code> <sub>read-only</sub> | <code>int</code> | Its owner's slot. |
| <code><a href="#unit-lane"><b>lane</b></a></code> <sub>read-only</sub> | <code>int</code> | The slot of the lane it is in; 0 for none. |
| <code><a href="#unit-x"><b>x</b></a></code> <sub>read-only</sub> | <code>float</code> | Map x position. |
| <code><a href="#unit-z"><b>z</b></a></code> <sub>read-only</sub> | <code>float</code> | Map z position. |
| <code><a href="#unit-alive"><b>alive</b></a></code> <sub>read-only</sub> | <code>bool</code> | True while it is alive. |
| <code><a href="#unit-life"><b>life</b></a></code> <sub>read-only</sub> | <code>float</code> | Its life now; setting it shows the change at once. |
| <code><a href="#unit-controlled"><b>controlled</b></a></code> <sub>read-only</sub> | <code>bool</code> | True: the mode drives it, it follows only the mode's orders. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#unit-order_move"><b>order_move</b></a>(x: float, z: float)</code> | <code>None</code> | Walk to map point <code>(x,&nbsp;z)</code>. |
| <code><a href="#unit-order_attack"><b>order_attack</b></a>(target: <a href="#unit-class">Unit</a>)</code> | <code>None</code> | Attack `target`, even one this unit ignores (the order lifts the ignore). |
| <code><a href="#unit-ignore"><b>ignore</b></a>(target: <a href="#unit-class">Unit</a>)</code> | <code>None</code> | Never take `target` as a target, and drop it at once if attacking it. |
| <code><a href="#unit-unignore"><b>unignore</b></a>(target: <a href="#unit-class">Unit</a>)</code> | <code>None</code> | Let the unit take `target` as a target again. |
| <code><a href="#unit-kill"><b>kill</b></a>()</code> | <code>None</code> | It dies at once; nobody earns its bounty. |

### Property documentation

<a id="unit-id"></a>

<div class="api-signature" markdown="1">

```python
# Its id.
id: int  # read-only
```

</div>

<a id="unit-type"></a>

<div class="api-signature" markdown="1">

```python
# Its unit type id, such as crab_unit_id.
type: str  # read-only
```

</div>

<a id="unit-owner"></a>

<div class="api-signature" markdown="1">

```python
# Its owner's slot.
owner: int  # read-only
```

</div>

<a id="unit-lane"></a>

<div class="api-signature" markdown="1">

```python
# The slot of the lane it is in; 0 for none.
lane: int  # read-only
```

</div>

<a id="unit-x"></a>

<div class="api-signature" markdown="1">

```python
# Map x position.
x: float  # read-only
```

</div>

<a id="unit-z"></a>

<div class="api-signature" markdown="1">

```python
# Map z position.
z: float  # read-only
```

</div>

<a id="unit-alive"></a>

<div class="api-signature" markdown="1">

```python
# True while it is alive.
alive: bool  # read-only
```

</div>

<a id="unit-life"></a>

<div class="api-signature" markdown="1">

```python
# Its life now; setting it shows the change at once.
life: float  # read-only
```

</div>

<a id="unit-controlled"></a>

<div class="api-signature" markdown="1">

```python
# True: the mode drives it, it follows only the mode's orders.
controlled: bool  # read-only
```

</div>

### Method documentation

<a id="unit-order_move"></a>

<div class="api-signature" markdown="1">

```python
# Walk to map point (x, z).
def order_move(x: float, z: float) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |

</details>

<a id="unit-order_attack"></a>

<div class="api-signature" markdown="1">

```python
# Attack target, even one this unit ignores (the order lifts the ignore).
def order_attack(target: Unit) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>target</code> | <code><a href="#unit-class">Unit</a></code> | required | A server [Unit](API-Game-modes#unit-class) of the game. |

</details>

<a id="unit-ignore"></a>

<div class="api-signature" markdown="1">

```python
# Never take target as a target, and drop it at once if attacking it.
def ignore(target: Unit) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

The unit picks another target or walks on. A later unit given `target`'s id is not
ignored.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>target</code> | <code><a href="#unit-class">Unit</a></code> | required | A server [Unit](API-Game-modes#unit-class) of the game. |

</details>

<a id="unit-unignore"></a>

<div class="api-signature" markdown="1">

```python
# Let the unit take target as a target again.
def unignore(target: Unit) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>target</code> | <code><a href="#unit-class">Unit</a></code> | required | A server [Unit](API-Game-modes#unit-class) of the game. |

</details>

<a id="unit-kill"></a>

<div class="api-signature" markdown="1">

```python
# It dies at once; nobody earns its bounty.
def kill() -> None
```

</div>

<a id="system-class"></a>

<div class="api-signature" markdown="1">

```python
# One system of the server, such as game.economy.
class System
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#system-enabled"><b>enabled</b></a></code> <sub>read-only</sub> | <code>bool</code> | Whether the system runs; assign False to switch it off. |

### Detailed description

`enabled` switches the whole system on or off. Each policy the system has is an attribute:
assign a function to replace the game's rule, or None to bring it back. The [Game](API-Game-modes#game-class)
properties list each system's policies, and the [Policies](Game-modes#policies) section of the
Game modes guide gives each policy's arguments and answer.

### Property documentation

<a id="system-enabled"></a>

<div class="api-signature" markdown="1">

```python
# Whether the system runs; assign False to switch it off.
enabled: bool  # read-only
```

</div>

<a id="commands-class"></a>

<div class="api-signature" markdown="1">

```python
# The chat commands of the mode's server (game.commands): the game's -
# commands.
class Commands
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#commands-cheats"><b>cheats</b></a></code> <sub>read-only</sub> | <code>str</code> | `"off"` (the default): never. |
| <code><a href="#commands-names"><b>names</b></a></code> <sub>read-only</sub> | <code>list[str]</code> | Every command the server answers, without its `-`. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#commands-allow"><b>allow</b></a>(fn: Callable[[<a href="#player-class">Player</a>], bool &#124; None] &#124; None)</code> | <code>None</code> | Decides who may cheat and type `-debug`. |
| <code><a href="#commands-enabled"><b>enabled</b></a>(name: str)</code> | <code>bool</code> | Whether the command `name` (without its `-`) answers. |
| <code><a href="#commands-enable"><b>enable</b></a>(name: str)</code> | <code>None</code> | Switches the command `name` back on. |
| <code><a href="#commands-disable"><b>disable</b></a>(name: str)</code> | <code>None</code> | Switches the command `name` off: typed, it does nothing, as an unknown command. |

### Detailed description

The cheats (`-gold`, `-wave`, `-maphack`, ...) work only while the game's debug mode is on, and
[cheats](API-Game-modes#commands-cheats) decides when that is. The [Chat commands](Game-modes#chat-commands)
section of the Game modes guide lists every command.

### Property documentation

<a id="commands-cheats"></a>

<div class="api-signature" markdown="1">

```python
# "off" (the default): never. "debug": once a player types -debug, as in an
# official custom game. "on": from the start.
cheats: str  # read-only
```

</div>

<a id="commands-names"></a>

<div class="api-signature" markdown="1">

```python
# Every command the server answers, without its -.
names: list[str]  # read-only
```

</div>

### Method documentation

<a id="commands-allow"></a>

<div class="api-signature" markdown="1">

```python
# Decides who may cheat and type -debug.
def allow(fn: Callable[[Player], bool | None] | None) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable[[<a href="#player-class">Player</a>], bool &#124; None] &#124; None</code> | required | Called with each [Player](API-Game-modes#player-class); True or None allows the player, False refuses. None: every player may. |

</details>

<a id="commands-enabled"></a>

<div class="api-signature" markdown="1">

```python
# Whether the command name (without its -) answers.
def enabled(name: str) -> bool
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The command's name without its `-`, such as `"gold"`. |

</details>

<a id="commands-enable"></a>

<div class="api-signature" markdown="1">

```python
# Switches the command name back on.
def enable(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The command's name without its `-`, such as `"gold"`. |

</details>

<a id="commands-disable"></a>

<div class="api-signature" markdown="1">

```python
# Switches the command name off: typed, it does nothing, as an unknown
# command.
def disable(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The command's name without its `-`, such as `"gold"`. |

</details>

<a id="gate-class"></a>

<div class="api-signature" markdown="1">

```python
# A side's corridor gate (the 2v2 map has one each side).
class Gate
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#gate-is_open"><b>is_open</b></a></code> <sub>read-only</sub> | <code>bool</code> | True while units walk through it. |
| <code><a href="#gate-life"><b>life</b></a></code> <sub>read-only</sub> | <code>float &#124; None</code> | None, or the life of a closed gate the waiting wave must break: it opens when the life is gone. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#gate-open"><b>open</b></a>()</code> | <code>None</code> | Opens it now: the units it held go on. |
| <code><a href="#gate-close"><b>close</b></a>()</code> | <code>None</code> | Closes it: the next units to reach it wait. |

### Property documentation

<a id="gate-is_open"></a>

<div class="api-signature" markdown="1">

```python
# True while units walk through it.
is_open: bool  # read-only
```

</div>

<a id="gate-life"></a>

<div class="api-signature" markdown="1">

```python
# None, or the life of a closed gate the waiting wave must break: it opens
# when the life is gone.
life: float | None  # read-only
```

</div>

### Method documentation

<a id="gate-open"></a>

<div class="api-signature" markdown="1">

```python
# Opens it now: the units it held go on.
def open() -> None
```

</div>

<a id="gate-close"></a>

<div class="api-signature" markdown="1">

```python
# Closes it: the next units to reach it wait.
def close() -> None
```

</div>

<a id="game-class"></a>

<div class="api-signature" markdown="1">

```python
# The server-side game of the running mode.
class Game
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#game-economy"><b>economy</b></a></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | Income, kill bounty and mythium. |
| <code><a href="#game-building"><b>building</b></a></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | Building fighters. |
| <code><a href="#game-waves"><b>waves</b></a></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | The waves: what comes, and the build time before it. |
| <code><a href="#game-movement"><b>movement</b></a></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | How units walk their lane. |
| <code><a href="#game-combat"><b>combat</b></a></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | Damage and target choice. |
| <code><a href="#game-mercenaries"><b>mercenaries</b></a></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | Hiring and sending mercenaries. |
| <code><a href="#game-spells"><b>spells</b></a></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | The legion spells offered at wave 11. |
| <code><a href="#game-notices"><b>notices</b></a></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | The messages and sounds that tell players what happens. |
| <code><a href="#game-bots"><b>bots</b></a></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | The bots on the lanes. |
| <code><a href="#game-gates"><b>gates</b></a></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | The corridor gates of the 2v2 map. |
| <code><a href="#game-commands"><b>commands</b></a></code> <sub>read-only</sub> | <code><a href="#commands-class">Commands</a></code> | The chat commands: when the cheats work, who may use them, which commands answer. |
| <code><a href="#game-lanes"><b>lanes</b></a></code> <sub>read-only</sub> | <code><a href="#lanes-class">Lanes</a></code> | The lanes by slot, 1 to 8: `game.lanes[1]`. |
| <code><a href="#game-players"><b>players</b></a></code> <sub>read-only</sub> | <code>list[<a href="#player-class">Player</a>]</code> | The players in the game. |
| <code><a href="#game-wave"><b>wave</b></a></code> <sub>read-only</sub> | <code>int</code> | The wave being played or built for. |
| <code><a href="#game-tick"><b>tick</b></a></code> <sub>read-only</sub> | <code>int</code> | The server clock, in milliseconds. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#game-units"><b>units</b></a>(owner: int &#124; None = None, lane: int &#124; None = None, type: str &#124; None = None)</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | The units alive; given `owner` (a slot), `lane` (a slot) or `type`, only those that match. |
| <code><a href="#game-gate"><b>gate</b></a>(side: str)</code> | <code><a href="#gate-class">Gate</a></code> | The `"west"` or `"east"` corridor gate. |
| <code><a href="#game-unit"><b>unit</b></a>(id: int)</code> | <code><a href="#unit-class">Unit</a></code> | The unit with this id. |
| <code><a href="#game-random"><b>random</b></a>(n: int)</code> | <code>int</code> | A number from 0 to n - 1 from the game's own seeded stream. |
| <code><a href="#game-random_float"><b>random_float</b></a>()</code> | <code>float</code> | A number from 0 up to 1 from the game's own seeded stream. |
| <code><a href="#game-after"><b>after</b></a>(ms: int, fn: Callable[[], None])</code> | <code>int</code> | Runs fn() once, ms from now on the server clock; returns the timer. |
| <code><a href="#game-every"><b>every</b></a>(ms: int, fn: Callable[[], None])</code> | <code>int</code> | Runs fn() every ms until cancelled or the game ends; returns the timer. |
| <code><a href="#game-cancel"><b>cancel</b></a>(timer: int)</code> | <code>None</code> | Stops a timer from `after` or `every`. |
| <code><a href="#game-spawn"><b>spawn</b></a>(type: str, owner: int, x: float, z: float)</code> | <code><a href="#unit-class">Unit</a></code> | A new unit of `type` for the `owner` slot at (x, z); it stands until ordered. |

### Property documentation

<a id="game-economy"></a>

<div class="api-signature" markdown="1">

```python
# Income, kill bounty and mythium. Policies: income, bounty, mythium_rate.
economy: System  # read-only
```

</div>

<a id="game-building"></a>

<div class="api-signature" markdown="1">

```python
# Building fighters. Policies: can_build, cost.
building: System  # read-only
```

</div>

<a id="game-waves"></a>

<div class="api-signature" markdown="1">

```python
# The waves: what comes, and the build time before it. Policies: units,
# build_seconds, next_wave.
waves: System  # read-only
```

</div>

<a id="game-movement"></a>

<div class="api-signature" markdown="1">

```python
# How units walk their lane. Policies: route.
movement: System  # read-only
```

</div>

<a id="game-combat"></a>

<div class="api-signature" markdown="1">

```python
# Damage and target choice. Policies: damage, target.
combat: System  # read-only
```

</div>

<a id="game-mercenaries"></a>

<div class="api-signature" markdown="1">

```python
# Hiring and sending mercenaries. Policies: stock, delivery.
mercenaries: System  # read-only
```

</div>

<a id="game-spells"></a>

<div class="api-signature" markdown="1">

```python
# The legion spells offered at wave 11. Policies: offer.
spells: System  # read-only
```

</div>

<a id="game-notices"></a>

<div class="api-signature" markdown="1">

```python
# The messages and sounds that tell players what happens. It has no
# policies.
notices: System  # read-only
```

</div>

<a id="game-bots"></a>

<div class="api-signature" markdown="1">

```python
# The bots on the lanes. It has no policies.
bots: System  # read-only
```

</div>

<a id="game-gates"></a>

<div class="api-signature" markdown="1">

```python
# The corridor gates of the 2v2 map. Policies: holds, opens.
gates: System  # read-only
```

</div>

<a id="game-commands"></a>

<div class="api-signature" markdown="1">

```python
# The chat commands: when the cheats work, who may use them, which commands
# answer.
commands: Commands  # read-only
```

</div>

<a id="game-lanes"></a>

<div class="api-signature" markdown="1">

```python
# The lanes by slot, 1 to 8: game.lanes[1]. Set who holds each one in setup.
lanes: Lanes  # read-only
```

</div>

<a id="game-players"></a>

<div class="api-signature" markdown="1">

```python
# The players in the game.
players: list[Player]  # read-only
```

</div>

<a id="game-wave"></a>

<div class="api-signature" markdown="1">

```python
# The wave being played or built for.
wave: int  # read-only
```

</div>

<a id="game-tick"></a>

<div class="api-signature" markdown="1">

```python
# The server clock, in milliseconds.
tick: int  # read-only
```

</div>

### Method documentation

<a id="game-units"></a>

<div class="api-signature" markdown="1">

```python
# The units alive; given owner (a slot), lane (a slot) or type, only those
# that match.
def units(
    owner: int | None = None,
    lane: int | None = None,
    type: str | None = None,
) -> list[Unit]
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>owner</code> | <code>int &#124; None</code> | <code>None</code> | Keeps the units this slot owns. None: any owner. |
| <code>lane</code> | <code>int &#124; None</code> | <code>None</code> | Keeps the units on this slot's lane. None: any lane. |
| <code>type</code> | <code>str &#124; None</code> | <code>None</code> | Keeps the units of this unit type id, such as `peewee_unit_id`. None: any type. |

</details>

<a id="game-gate"></a>

<div class="api-signature" markdown="1">

```python
# The "west" or "east" corridor gate.
def gate(side: str) -> Gate
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>side</code> | <code>str</code> | required | `"west"` or `"east"`. |

</details>

<a id="game-unit"></a>

<div class="api-signature" markdown="1">

```python
# The unit with this id.
def unit(id: int) -> Unit
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>id</code> | <code>int</code> | required | The unit's id. |

</details>

<a id="game-random"></a>

<div class="api-signature" markdown="1">

```python
# A number from 0 to n - 1 from the game's own seeded stream.
def random(n: int) -> int
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>n</code> | <code>int</code> | required | How many numbers to draw from; above 0. |

</details>

<a id="game-random_float"></a>

<div class="api-signature" markdown="1">

```python
# A number from 0 up to 1 from the game's own seeded stream.
def random_float() -> float
```

</div>

<a id="game-after"></a>

<div class="api-signature" markdown="1">

```python
# Runs fn() once, ms from now on the server clock; returns the timer.
def after(ms: int, fn: Callable[[], None]) -> int
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>ms</code> | <code>int</code> | required | How long from now, in milliseconds of the server clock. |
| <code>fn</code> | <code>Callable[[], None]</code> | required | The function to call, without arguments. |

</details>

<a id="game-every"></a>

<div class="api-signature" markdown="1">

```python
# Runs fn() every ms until cancelled or the game ends; returns the timer.
def every(ms: int, fn: Callable[[], None]) -> int
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>ms</code> | <code>int</code> | required | The time between two calls, in milliseconds of the server clock. |
| <code>fn</code> | <code>Callable[[], None]</code> | required | The function to call, without arguments. |

</details>

<a id="game-cancel"></a>

<div class="api-signature" markdown="1">

```python
# Stops a timer from after or every.
def cancel(timer: int) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>timer</code> | <code>int</code> | required | The timer [after](API-Game-modes#game-after) or [every](API-Game-modes#game-every) returned. |

</details>

<a id="game-spawn"></a>

<div class="api-signature" markdown="1">

```python
# A new unit of type for the owner slot at (x, z); it stands until ordered.
def spawn(type: str, owner: int, x: float, z: float) -> Unit
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>type</code> | <code>str</code> | required | The unit type id, such as `peewee_unit_id`. |
| <code>owner</code> | <code>int</code> | required | The slot that owns the unit. |
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |

</details>

<a id="serverevent-class"></a>

<div class="api-signature" markdown="1">

```python
# A server event: its units are server units, its players Player, and
# ev.game the game.
class ServerEvent(Event)
```

</div>

Inherits <code><a href="API#event-class">Event</a></code>.

| Property | Type | Description |
|---|---|---|
| <code><a href="#serverevent-game"><b>game</b></a></code> <sub>read-only</sub> | <code><a href="#game-class">Game</a></code> | The game of the running mode. |

### Property documentation

<a id="serverevent-game"></a>

<div class="api-signature" markdown="1">

```python
# The game of the running mode.
game: Game  # read-only
```

</div>

---

[Previous: Game data](API-Game-data) | [Next: Game state](API-Game-state)
