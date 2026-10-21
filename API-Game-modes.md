# Game modes

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;modes</code> |

Game modes: your own rules on ProLeak's local server.

## Classes

| Class | |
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

| Returns | Function | |
|---|---|---|
| <code>Callable[[<a href="#setup">Setup</a>], <a href="#setup">Setup</a>]</code> | <code><a href="#mode"><b>mode</b></a>(name: str, *, title: str, subtitle: str, image: str &#124; None = None, tooltip: str &#124; None = None, hue: float &#124; None = None, info: str &#124; None = None, info_popup: str &#124; None = None, map: str &#124; None = None, players: int &#124; None = None, assets: list[str] &#124; None = None)</code> | Registers a game mode of this plugin; decorates its `setup(game)`. |
| <code>Callable[[<a href="#serverhandler">ServerHandler</a>], <a href="#serverhandler">ServerHandler</a>]</code> | <code><a href="#on"><b>on</b></a>(event: str, pre: bool = False, priority: int = 0)</code> | Subscribes a server-scope handler, called while this plugin's mode runs. |
| <code>None</code> | <code><a href="#play"><b>play</b></a>(name: str)</code> | Starts a local game with this plugin's mode `name`; raises `ModeError` with the reason. |
| <code>list[dict]</code> | <code><a href="#list_modes"><b>list_modes</b></a>()</code> | Every mode: the default game first, then each plugin's, as dicts (id, owner, name, title, map, players). |
| <code><a href="#game-class">Game</a></code> | <code><a href="#game"><b>game</b></a>()</code> | The running mode's game (server scope only). |

## Values

| Type | Value | |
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

### mode

<pre><b>mode</b>(name: str, *, title: str, subtitle: str, image: str | None = None, tooltip: str | None = None, hue: float | None = None, info: str | None = None, info_popup: str | None = None, map: str | None = None, players: int | None = None, assets: list[str] | None = None) -&gt; Callable[[<a href="#setup">Setup</a>], <a href="#setup">Setup</a>]</pre>

Registers a game mode of this plugin; decorates its `setup(game)`.

`setup` runs on the server once, before the first client connects: it sets the lanes, switches
systems off and replaces policies. The mode gets a card on the game's Solo & Co-op screen, after
the game's own cards:

- `title` and `subtitle`, its name and the line under it;
- `image`, a PNG or JPG in the plugin's folder, at most 2 MB (ProLeak's helmet when none is
  given);
- `tooltip`, shown below the subtitle while the pointer is on it;
- `hue`, the colour of the glow round the card under the pointer, in degrees on the colour
  wheel (0 red, 120 green, 240 blue; purple, 275, when none is given);
- `info` and `info_popup`: a link under the card, as the game's Ranked FAQ, that opens
  `info_popup` in a popup. A blank line starts a paragraph, and a paragraph whose lines all
  start with <code>-&nbsp;</code> is a list. Each needs the other.

`map` is the map the mode plays (`legiontd2`, the classic map, or `legiontd2_2v2`). Left out,
the game plays `local_map` when it is set, and otherwise the map its lanes call for: the 2v2
map when `setup` seats two lanes a side or fewer, all of them lanes of that map, and the
classic map otherwise. To find out, `setup` runs on the classic map first, then again on the
2v2 map when the lanes fit there, so it should do nothing but set the game up.

`assets` lists the game's sounds, models and effects only the mode uses (as
[assets.register](API-Game-assets#register) takes them): the game loads them while the mode's
server starts, and the plugin may use them while its mode plays.

`play(name)` starts the mode from code. `players` is the players a side the mode is made for.

<a id="on"></a>

### on

<pre><b>on</b>(event: str, pre: bool = False, priority: int = 0) -&gt; Callable[[<a href="#serverhandler">ServerHandler</a>], <a href="#serverhandler">ServerHandler</a>]</pre>

Subscribes a server-scope handler, called while this plugin's mode runs.

`ev` is a server event: its units are server units (`Unit`), its players `Player`, and
`ev.game` is the game. `pre=True` handlers may change editable fields or cancel.

<a id="play"></a>

### play

<pre><b>play</b>(name: str) -&gt; None</pre>

Starts a local game with this plugin's mode `name`; raises `ModeError` with the reason.

<a id="list_modes"></a>

### list_modes

<pre><b>list_modes</b>() -&gt; list[dict]</pre>

Every mode: the default game first, then each plugin's, as dicts (id, owner, name, title, map, players).

<a id="game"></a>

### game

<pre><b>game</b>() -&gt; <a href="#game-class">Game</a></pre>

The running mode's game (server scope only).

## Value documentation

<a id="setup"></a>

### Setup

<pre><b>Setup</b> = Callable[[<a href="#game-class">Game</a>], None]</pre>

A mode's `setup(game)`, run once on the server before the first client connects.

<a id="serverhandler"></a>

### ServerHandler

<pre><b>ServerHandler</b> = Callable[[<a href="#serverevent-class">ServerEvent</a>], None]</pre>

A server-scope handler: it gets one [ServerEvent](API-Game-modes#serverevent-class).

<a id="bot-class"></a>

## Bot class

A bot to seat on a lane with [Lane.bot](API-Game-modes#lane-bot); [bots](API-Game-modes#bots-class) makes them.

<a id="bots-class"></a>

## bots class

The bots a mode seats on its lanes.

| Returns | Method | |
|---|---|---|
| <code><a href="#bot-class">Bot</a></code> | <code><a href="#bots-basic"><b>basic</b></a>(king_heal: float = 0.0)</code> | ProLeak's basic bot: it picks a legion, builds for the next wave, buys workers, sends with Auto Income (Auto Power once a teammate sends) and heals its king with King Regen after a wave took more than `king_heal` (a share, 0 to 1) of its life. |

### Method documentation

<a id="bots-basic"></a>

#### basic

<pre><b>basic</b>(king_heal: float = 0.0) -&gt; <a href="#bot-class">Bot</a></pre>

ProLeak's basic bot: it picks a legion, builds for the next wave, buys workers, sends with
Auto Income (Auto Power once a teammate sends) and heals its king with King Regen after a
wave took more than `king_heal` (a share, 0 to 1) of its life.

<a id="lane-class"></a>

## Lane class

One lane, set during setup: who holds it.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#lane-kind"><b>kind</b></a></code> <sub>read-only</sub> | Who holds it: `"human"`, `"bot"`, `"idle"` or `"closed"`. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#lane-human"><b>human</b></a>()</code> | The player takes it. |
| <code>None</code> | <code><a href="#lane-bot"><b>bot</b></a>(ai: <a href="#bot-class">Bot</a>)</code> | A bot takes it, such as `bots.basic()`. |
| <code>None</code> | <code><a href="#lane-idle"><b>idle</b></a>()</code> | The lane plays: its waves come, nobody builds. |
| <code>None</code> | <code><a href="#lane-closed"><b>closed</b></a>()</code> | The lane is shut: its waves never come. |

### Property documentation

<a id="lane-kind"></a>

#### kind

<pre><b>kind</b>: str [read-only]</pre>

Who holds it: `"human"`, `"bot"`, `"idle"` or `"closed"`.

### Method documentation

<a id="lane-human"></a>

#### human

<pre><b>human</b>() -&gt; None</pre>

The player takes it.

<a id="lane-bot"></a>

#### bot

<pre><b>bot</b>(ai: <a href="#bot-class">Bot</a>) -&gt; None</pre>

A bot takes it, such as `bots.basic()`.

<a id="lane-idle"></a>

#### idle

<pre><b>idle</b>() -&gt; None</pre>

The lane plays: its waves come, nobody builds.

<a id="lane-closed"></a>

#### closed

<pre><b>closed</b>() -&gt; None</pre>

The lane is shut: its waves never come.

<a id="lanes-class"></a>

## Lanes class

The lanes of a game, by slot: `game.lanes[1]` is the [Lane](API-Game-modes#lane-class) of slot 1.

<a id="player-class"></a>

## Player class

A player by slot. Setting a resource shows it at once.

| Type | Property | |
|---|---|---|
| <code>int</code> | <code><a href="#player-slot"><b>slot</b></a></code> <sub>read-only</sub> | Its slot, 1 to 8. |
| <code>int</code> | <code><a href="#player-gold"><b>gold</b></a></code> | Gold in hand. |
| <code>int</code> | <code><a href="#player-mythium"><b>mythium</b></a></code> | Mythium in hand. |
| <code>int</code> | <code><a href="#player-income"><b>income</b></a></code> | Gold it earns each wave. |
| <code>int</code> | <code><a href="#player-workers"><b>workers</b></a></code> | Workers it has. |
| <code>int</code> | <code><a href="#player-value"><b>value</b></a></code> <sub>read-only</sub> | The value of its fighters. |

### Property documentation

<a id="player-slot"></a>

#### slot

<pre><b>slot</b>: int [read-only]</pre>

Its slot, 1 to 8.

<a id="player-gold"></a>

#### gold

<pre><b>gold</b>: int</pre>

Gold in hand.

<a id="player-mythium"></a>

#### mythium

<pre><b>mythium</b>: int</pre>

Mythium in hand.

<a id="player-income"></a>

#### income

<pre><b>income</b>: int</pre>

Gold it earns each wave.

<a id="player-workers"></a>

#### workers

<pre><b>workers</b>: int</pre>

Workers it has.

<a id="player-value"></a>

#### value

<pre><b>value</b>: int [read-only]</pre>

The value of its fighters.

<a id="unit-class"></a>

## Unit class

A server unit by id.

| Type | Property | |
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

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#unit-order_move"><b>order_move</b></a>(x: float, z: float)</code> | Walk to map point <code>(x,&nbsp;z)</code>. |
| <code>None</code> | <code><a href="#unit-order_attack"><b>order_attack</b></a>(target: <a href="#unit-class">Unit</a>)</code> | Attack `target`, even one this unit ignores (the order lifts the ignore). |
| <code>None</code> | <code><a href="#unit-ignore"><b>ignore</b></a>(target: <a href="#unit-class">Unit</a>)</code> | Never take `target` as a target, and drop it at once if attacking it. |
| <code>None</code> | <code><a href="#unit-unignore"><b>unignore</b></a>(target: <a href="#unit-class">Unit</a>)</code> | Let the unit take `target` as a target again. |
| <code>None</code> | <code><a href="#unit-kill"><b>kill</b></a>()</code> | It dies at once; nobody earns its bounty. |

### Property documentation

<a id="unit-id"></a>

#### id

<pre><b>id</b>: int [read-only]</pre>

Its id.

<a id="unit-type"></a>

#### type

<pre><b>type</b>: str [read-only]</pre>

Its unit type id, such as `crab_unit_id`.

<a id="unit-owner"></a>

#### owner

<pre><b>owner</b>: int [read-only]</pre>

Its owner's slot.

<a id="unit-lane"></a>

#### lane

<pre><b>lane</b>: int [read-only]</pre>

The slot of the lane it is in; 0 for none.

<a id="unit-x"></a>

#### x

<pre><b>x</b>: float [read-only]</pre>

Map x position.

<a id="unit-z"></a>

#### z

<pre><b>z</b>: float [read-only]</pre>

Map z position.

<a id="unit-alive"></a>

#### alive

<pre><b>alive</b>: bool [read-only]</pre>

True while it is alive.

<a id="unit-life"></a>

#### life

<pre><b>life</b>: float [read-only]</pre>

Its life now; setting it shows the change at once.

<a id="unit-controlled"></a>

#### controlled

<pre><b>controlled</b>: bool [read-only]</pre>

True: the mode drives it, it follows only the mode's orders.

### Method documentation

<a id="unit-order_move"></a>

#### order_move

<pre><b>order_move</b>(x: float, z: float) -&gt; None</pre>

Walk to map point <code>(x,&nbsp;z)</code>.

<a id="unit-order_attack"></a>

#### order_attack

<pre><b>order_attack</b>(target: <a href="#unit-class">Unit</a>) -&gt; None</pre>

Attack `target`, even one this unit ignores (the order lifts the ignore).

<a id="unit-ignore"></a>

#### ignore

<pre><b>ignore</b>(target: <a href="#unit-class">Unit</a>) -&gt; None</pre>

Never take `target` as a target, and drop it at once if attacking it.

The unit picks another target or walks on. A later unit given `target`'s id is not
ignored.

<a id="unit-unignore"></a>

#### unignore

<pre><b>unignore</b>(target: <a href="#unit-class">Unit</a>) -&gt; None</pre>

Let the unit take `target` as a target again.

<a id="unit-kill"></a>

#### kill

<pre><b>kill</b>() -&gt; None</pre>

It dies at once; nobody earns its bounty.

<a id="system-class"></a>

## System class

One system of the server, such as `game.economy`.

| Type | Property | |
|---|---|---|
| <code>bool</code> | <code><a href="#system-enabled"><b>enabled</b></a></code> <sub>read-only</sub> | Whether the system runs; assign False to switch it off. |

### Detailed description

`enabled` switches the whole system on or off. Each policy the system has is an attribute:
assign a function to replace the game's rule, or None to bring it back. The [Game](API-Game-modes#game-class)
properties list each system's policies, and the [Policies](Game-modes#policies) section of the
Game modes guide gives each policy's arguments and answer.

### Property documentation

<a id="system-enabled"></a>

#### enabled

<pre><b>enabled</b>: bool [read-only]</pre>

Whether the system runs; assign False to switch it off.

<a id="commands-class"></a>

## Commands class

The chat commands of the mode's server (`game.commands`): the game's `-` commands.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#commands-cheats"><b>cheats</b></a></code> <sub>read-only</sub> | `"off"` (the default): never. |
| <code>list[str]</code> | <code><a href="#commands-names"><b>names</b></a></code> <sub>read-only</sub> | Every command the server answers, without its `-`. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#commands-allow"><b>allow</b></a>(fn: Callable[[<a href="#player-class">Player</a>], bool &#124; None] &#124; None)</code> | Decides who may cheat and type `-debug`: `fn` is given each [Player](API-Game-modes#player-class) and returns True or False (None: allowed). |
| <code>bool</code> | <code><a href="#commands-enabled"><b>enabled</b></a>(name: str)</code> | Whether the command `name` (without its `-`) answers. |
| <code>None</code> | <code><a href="#commands-enable"><b>enable</b></a>(name: str)</code> | Switches the command `name` back on. |
| <code>None</code> | <code><a href="#commands-disable"><b>disable</b></a>(name: str)</code> | Switches the command `name` off: typed, it does nothing, as an unknown command. |

### Detailed description

The cheats (`-gold`, `-wave`, `-maphack`, ...) work only while the game's debug mode is on, and
[cheats](API-Game-modes#commands-cheats) decides when that is. The [Chat commands](Game-modes#chat-commands)
section of the Game modes guide lists every command.

### Property documentation

<a id="commands-cheats"></a>

#### cheats

<pre><b>cheats</b>: str [read-only]</pre>

`"off"` (the default): never. `"debug"`: once a player types `-debug`, as in an official
custom game. `"on"`: from the start.

<a id="commands-names"></a>

#### names

<pre><b>names</b>: list[str] [read-only]</pre>

Every command the server answers, without its `-`.

### Method documentation

<a id="commands-allow"></a>

#### allow

<pre><b>allow</b>(fn: Callable[[<a href="#player-class">Player</a>], bool | None] | None) -&gt; None</pre>

Decides who may cheat and type `-debug`: `fn` is given each [Player](API-Game-modes#player-class)
and returns True or False (None: allowed). Without it (or after `allow(None)`), every player may.

<a id="commands-enabled"></a>

#### enabled

<pre><b>enabled</b>(name: str) -&gt; bool</pre>

Whether the command `name` (without its `-`) answers.

<a id="commands-enable"></a>

#### enable

<pre><b>enable</b>(name: str) -&gt; None</pre>

Switches the command `name` back on.

<a id="commands-disable"></a>

#### disable

<pre><b>disable</b>(name: str) -&gt; None</pre>

Switches the command `name` off: typed, it does nothing, as an unknown command.

<a id="gate-class"></a>

## Gate class

A side's corridor gate (the 2v2 map has one each side).

| Type | Property | |
|---|---|---|
| <code>bool</code> | <code><a href="#gate-is_open"><b>is_open</b></a></code> <sub>read-only</sub> | True while units walk through it. |
| <code>float &#124; None</code> | <code><a href="#gate-life"><b>life</b></a></code> <sub>read-only</sub> | None, or the life of a closed gate the waiting wave must break: it opens when the life is gone. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#gate-open"><b>open</b></a>()</code> | Opens it now: the units it held go on. |
| <code>None</code> | <code><a href="#gate-close"><b>close</b></a>()</code> | Closes it: the next units to reach it wait. |

### Property documentation

<a id="gate-is_open"></a>

#### is_open

<pre><b>is_open</b>: bool [read-only]</pre>

True while units walk through it.

<a id="gate-life"></a>

#### life

<pre><b>life</b>: float | None [read-only]</pre>

None, or the life of a closed gate the waiting wave must break: it opens when the life is gone.

### Method documentation

<a id="gate-open"></a>

#### open

<pre><b>open</b>() -&gt; None</pre>

Opens it now: the units it held go on.

<a id="gate-close"></a>

#### close

<pre><b>close</b>() -&gt; None</pre>

Closes it: the next units to reach it wait.

<a id="game-class"></a>

## Game class

The server-side game of the running mode.

| Type | Property | |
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

| Returns | Method | |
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

#### economy

<pre><b>economy</b>: <a href="#system-class">System</a> [read-only]</pre>

Income, kill bounty and mythium. Policies: `income`, `bounty`, `mythium_rate`.

<a id="game-building"></a>

#### building

<pre><b>building</b>: <a href="#system-class">System</a> [read-only]</pre>

Building fighters. Policies: `can_build`, `cost`.

<a id="game-waves"></a>

#### waves

<pre><b>waves</b>: <a href="#system-class">System</a> [read-only]</pre>

The waves: what comes, and the build time before it. Policies: `units`, `build_seconds`, `next_wave`.

<a id="game-movement"></a>

#### movement

<pre><b>movement</b>: <a href="#system-class">System</a> [read-only]</pre>

How units walk their lane. Policies: `route`.

<a id="game-combat"></a>

#### combat

<pre><b>combat</b>: <a href="#system-class">System</a> [read-only]</pre>

Damage and target choice. Policies: `damage`, `target`.

<a id="game-mercenaries"></a>

#### mercenaries

<pre><b>mercenaries</b>: <a href="#system-class">System</a> [read-only]</pre>

Hiring and sending mercenaries. Policies: `stock`, `delivery`.

<a id="game-spells"></a>

#### spells

<pre><b>spells</b>: <a href="#system-class">System</a> [read-only]</pre>

The legion spells offered at wave 11. Policies: `offer`.

<a id="game-notices"></a>

#### notices

<pre><b>notices</b>: <a href="#system-class">System</a> [read-only]</pre>

The messages and sounds that tell players what happens. It has no policies.

<a id="game-bots"></a>

#### bots

<pre><b>bots</b>: <a href="#system-class">System</a> [read-only]</pre>

The bots on the lanes. It has no policies.

<a id="game-gates"></a>

#### gates

<pre><b>gates</b>: <a href="#system-class">System</a> [read-only]</pre>

The corridor gates of the 2v2 map. Policies: `holds`, `opens`.

<a id="game-commands"></a>

#### commands

<pre><b>commands</b>: <a href="#commands-class">Commands</a> [read-only]</pre>

The chat commands: when the cheats work, who may use them, which commands answer.

<a id="game-lanes"></a>

#### lanes

<pre><b>lanes</b>: <a href="#lanes-class">Lanes</a> [read-only]</pre>

The lanes by slot, 1 to 8: `game.lanes[1]`. Set who holds each one in `setup`.

<a id="game-players"></a>

#### players

<pre><b>players</b>: list[<a href="#player-class">Player</a>] [read-only]</pre>

The players in the game.

<a id="game-wave"></a>

#### wave

<pre><b>wave</b>: int [read-only]</pre>

The wave being played or built for.

<a id="game-tick"></a>

#### tick

<pre><b>tick</b>: int [read-only]</pre>

The server clock, in milliseconds.

### Method documentation

<a id="game-units"></a>

#### units

<pre><b>units</b>(owner: int | None = None, lane: int | None = None, type: str | None = None) -&gt; list[<a href="#unit-class">Unit</a>]</pre>

The units alive; given `owner` (a slot), `lane` (a slot) or `type`, only those that match.

<a id="game-gate"></a>

#### gate

<pre><b>gate</b>(side: str) -&gt; <a href="#gate-class">Gate</a></pre>

The `"west"` or `"east"` corridor gate.

<a id="game-unit"></a>

#### unit

<pre><b>unit</b>(id: int) -&gt; <a href="#unit-class">Unit</a></pre>

The unit with this id.

<a id="game-random"></a>

#### random

<pre><b>random</b>(n: int) -&gt; int</pre>

A number from 0 to n - 1 from the game's own seeded stream.

<a id="game-random_float"></a>

#### random_float

<pre><b>random_float</b>() -&gt; float</pre>

A number from 0 up to 1 from the game's own seeded stream.

<a id="game-after"></a>

#### after

<pre><b>after</b>(ms: int, fn: Callable[[], None]) -&gt; int</pre>

Runs fn() once, ms from now on the server clock; returns the timer.

<a id="game-every"></a>

#### every

<pre><b>every</b>(ms: int, fn: Callable[[], None]) -&gt; int</pre>

Runs fn() every ms until cancelled or the game ends; returns the timer.

<a id="game-cancel"></a>

#### cancel

<pre><b>cancel</b>(timer: int) -&gt; None</pre>

Stops a timer from `after` or `every`.

<a id="game-spawn"></a>

#### spawn

<pre><b>spawn</b>(type: str, owner: int, x: float, z: float) -&gt; <a href="#unit-class">Unit</a></pre>

A new unit of `type` for the `owner` slot at (x, z); it stands until ordered.

<a id="serverevent-class"></a>

## ServerEvent class

A server event: its units are server units, its players `Player`, and `ev.game` the game.

Inherits <code><a href="API#event-class">Event</a></code>.

| Type | Property | |
|---|---|---|
| <code><a href="#game-class">Game</a></code> | <code><a href="#serverevent-game"><b>game</b></a></code> <sub>read-only</sub> | The game of the running mode. |

### Property documentation

<a id="serverevent-game"></a>

#### game

<pre><b>game</b>: <a href="#game-class">Game</a> [read-only]</pre>

The game of the running mode.

---

[Previous: Game data](API-Game-data) | [Next: Game state](API-Game-state)
