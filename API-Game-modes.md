# Game modes

```python
from proleak import modes
```

Game modes: your own rules on ProLeak's local server.

A mode runs in two places. Its client-scope code is the rest of your plugin (`proleak.on`,
`ui`, ...). Its server scope is the code this module calls: the `setup` given to `mode`, the
handlers given to `on`, and the policies and timers they set. Only server-scope code of the mode
the server runs reaches the server; anything else raises `NotAllowedHere`.

Server scope must be deterministic: use `game.random` and the server clock (`game.tick`,
`game.after`, `game.every`), never `random` or `time`, so a game replays the same.

[Classes](#classes) | [Functions](#functions) | [Values](#values)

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
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>king_heal</code> | <code>float</code> | <code>0.0</code> | The share of its king's life, 0 to 1, a wave may take before the bot buys King Regen; 0 heals after any loss. |

```python
from proleak import modes

@modes.mode("versus", title="Versus", subtitle="Two bots that heal late.")
def setup(game):
    game.lanes[1].human()
    for slot in (5, 6):
        game.lanes[slot].bot(modes.bots.basic(king_heal=0.2))
```

</details>

<a id="lane-class"></a>

<div class="api-signature" markdown="1">

```python
# One lane, set during setup: who holds it.
class Lane
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import modes

@modes.mode("solo", title="Solo", subtitle="One lane against one bot.")
def setup(game):
    game.lanes[1].human()
    game.lanes[5].bot(modes.bots.basic())
    game.lanes[6].idle()
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="lane-kind"></a><code><b>kind</b></code> <sub>read-only</sub> | <code>str</code> | Who holds it: `"human"`, `"bot"`, `"idle"` or `"closed"`. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#lane-human"><b>human</b></a>()</code> | <code>None</code> | The player takes it. |
| <code><a href="#lane-bot"><b>bot</b></a>(ai: <a href="#bot-class">Bot</a>)</code> | <code>None</code> | A bot takes it, such as `bots.basic()`. |
| <code><a href="#lane-idle"><b>idle</b></a>()</code> | <code>None</code> | The lane plays: its waves come, nobody builds. |
| <code><a href="#lane-closed"><b>closed</b></a>()</code> | <code>None</code> | The lane is shut: its waves never come. |

<a id="lane-human"></a>

<div class="api-signature" markdown="1">

```python
# The player takes it.
def human() -> None
```

</div>

---

<a id="lane-bot"></a>

<div class="api-signature" markdown="1">

```python
# A bot takes it, such as bots.basic().
def bot(ai: Bot) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>ai</code> | <code><a href="#bot-class">Bot</a></code> | required | The bot, such as `bots.basic()`. |

</details>

---

<a id="lane-idle"></a>

<div class="api-signature" markdown="1">

```python
# The lane plays: its waves come, nobody builds. Its player never readies,
# so wave 1 waits for its timer.
def idle() -> None
```

</div>

---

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

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import modes

@modes.on("wave.ended")
def bonus(ev):
    for player in ev.game.players:
        player.gold += 10
        player.mythium += 5
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="player-slot"></a><code><b>slot</b></code> <sub>read-only</sub> | <code>int</code> | Its slot, 1 to 8. |
| <a id="player-gold"></a><code><b>gold</b></code> | <code>int</code> | Gold in hand. |
| <a id="player-mythium"></a><code><b>mythium</b></code> | <code>int</code> | Mythium in hand. |
| <a id="player-income"></a><code><b>income</b></code> | <code>int</code> | Gold it earns each wave. |
| <a id="player-workers"></a><code><b>workers</b></code> | <code>int</code> | Workers it has. |
| <a id="player-value"></a><code><b>value</b></code> <sub>read-only</sub> | <code>int</code> | The value of its fighters. |

<a id="unit-class"></a>

<div class="api-signature" markdown="1">

```python
# A server unit by id.
class Unit
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import modes

@modes.on("unit.spawned")
def weaker(ev):
    if ev.type == "crab_unit_id":
        ev.unit.life = ev.unit.life / 2
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="unit-id"></a><code><b>id</b></code> <sub>read-only</sub> | <code>int</code> | Its id. |
| <a id="unit-type"></a><code><b>type</b></code> <sub>read-only</sub> | <code>str</code> | Its unit type id, such as `crab_unit_id`. |
| <a id="unit-owner"></a><code><b>owner</b></code> <sub>read-only</sub> | <code>int</code> | Its owner's slot. |
| <a id="unit-lane"></a><code><b>lane</b></code> <sub>read-only</sub> | <code>int</code> | The slot of the lane it is in; 0 for none. |
| <a id="unit-x"></a><code><b>x</b></code> <sub>read-only</sub> | <code>float</code> | Map x position. |
| <a id="unit-z"></a><code><b>z</b></code> <sub>read-only</sub> | <code>float</code> | Map z position. |
| <a id="unit-alive"></a><code><b>alive</b></code> <sub>read-only</sub> | <code>bool</code> | True while it is alive. |
| <a id="unit-life"></a><code><b>life</b></code> <sub>read-only</sub> | <code>float</code> | Its life now; setting it shows the change at once. |
| <a id="unit-controlled"></a><code><b>controlled</b></code> <sub>read-only</sub> | <code>bool</code> | True: the mode drives it, it follows only the mode's orders. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#unit-order_move"><b>order_move</b></a>(x: float, z: float)</code> | <code>None</code> | Walk to map point <code>(x,&nbsp;z)</code>. |
| <code><a href="#unit-order_attack"><b>order_attack</b></a>(target: <a href="#unit-class">Unit</a>)</code> | <code>None</code> | Attack `target`, even one this unit ignores (the order lifts the ignore). |
| <code><a href="#unit-ignore"><b>ignore</b></a>(target: <a href="#unit-class">Unit</a>)</code> | <code>None</code> | Never take `target` as a target, and drop it at once if attacking it. |
| <code><a href="#unit-unignore"><b>unignore</b></a>(target: <a href="#unit-class">Unit</a>)</code> | <code>None</code> | Let the unit take `target` as a target again. |
| <code><a href="#unit-kill"><b>kill</b></a>()</code> | <code>None</code> | It dies at once; nobody earns its bounty. |

<a id="unit-order_move"></a>

<div class="api-signature" markdown="1">

```python
# Walk to map point (x, z).
def order_move(x: float, z: float) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |

```python
from proleak import modes

@modes.on("unit.spawned")
def march(ev):
    if ev.type == "crab_unit_id":
        ev.unit.controlled = True       # follows the mode's orders only
        ev.unit.order_move(40, 20)
```

</details>

---

<a id="unit-order_attack"></a>

<div class="api-signature" markdown="1">

```python
# Attack target, even one this unit ignores (the order lifts the ignore).
def order_attack(target: Unit) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>target</code> | <code><a href="#unit-class">Unit</a></code> | required | A server [Unit](API-Game-modes#unit-class) of the game. |

```python
from proleak import modes

@modes.on("unit.spawned")
def focus(ev):
    targets = ev.game.units(type="peewee_unit_id")
    if targets:
        ev.unit.order_attack(targets[0])
```

</details>

---

<a id="unit-ignore"></a>

<div class="api-signature" markdown="1">

```python
# Never take target as a target, and drop it at once if attacking it.
def ignore(target: Unit) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

The unit picks another target or walks on. A later unit given `target`'s id is not
ignored.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>target</code> | <code><a href="#unit-class">Unit</a></code> | required | A server [Unit](API-Game-modes#unit-class) of the game. |

```python
from proleak import modes

@modes.on("unit.attacking", pre=True)
def spare_workers(ev):
    if ev.target.type == "worker_unit_id":
        ev.unit.ignore(ev.target)
```

</details>

---

<a id="unit-unignore"></a>

<div class="api-signature" markdown="1">

```python
# Let the unit take target as a target again.
def unignore(target: Unit) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>target</code> | <code><a href="#unit-class">Unit</a></code> | required | A server [Unit](API-Game-modes#unit-class) of the game. |

</details>

---

<a id="unit-kill"></a>

<div class="api-signature" markdown="1">

```python
# It dies at once; nobody earns its bounty.
def kill() -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import modes

@modes.on("unit.spawned")
def no_snails(ev):
    if ev.type == "snail_unit_id":
        ev.unit.kill()
```

</details>

<a id="system-class"></a>

<div class="api-signature" markdown="1">

```python
# One system of the server, such as game.economy.
class System
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

`enabled` switches the whole system on or off. Each policy the system has is an attribute:
assign a function to replace the game's rule, or None to bring it back. The [Game](API-Game-modes#game-class)
properties list each system's policies, and the [Policies](Game-modes#policies) section of the
Game modes guide gives each policy's arguments and answer.

```python
from proleak import modes

@modes.mode("rich", title="Rich", subtitle="Double income, no banners.")
def setup(game):
    game.lanes[1].human()
    game.economy.income = lambda player, income: income * 2
    game.notices.enabled = False
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="system-enabled"></a><code><b>enabled</b></code> <sub>read-only</sub> | <code>bool</code> | Whether the system runs; assign False to switch it off. |

<a id="commands-class"></a>

<div class="api-signature" markdown="1">

```python
# The chat commands of the mode's server (game.commands): the game's -
# commands.
class Commands
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

The cheats (`-gold`, `-wave`, `-maphack`, ...) work only while the game's debug mode is on, and
[cheats](API-Game-modes#commands-cheats) decides when that is. The [Chat commands](Game-modes#chat-commands)
section of the Game modes guide lists every command.

```python
from proleak import modes

@modes.mode("practice", title="Practice", subtitle="Cheats on, -wave off.")
def setup(game):
    game.lanes[1].human()
    game.commands.cheats = "on"
    game.commands.disable("wave")
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="commands-cheats"></a><code><b>cheats</b></code> <sub>read-only</sub> | <code>str</code> | `"off"` (the default): never. `"debug"`: once a player types `-debug`, as in an official custom game. `"on"`: from the start. |
| <a id="commands-names"></a><code><b>names</b></code> <sub>read-only</sub> | <code>list[str]</code> | Every command the server answers, without its `-`. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#commands-allow"><b>allow</b></a>(fn: Callable[[<a href="#player-class">Player</a>], bool &#124; None] &#124; None)</code> | <code>None</code> | Decides who may cheat and type `-debug`. |
| <code><a href="#commands-enabled"><b>enabled</b></a>(name: str)</code> | <code>bool</code> | Whether the command `name` (without its `-`) answers. |
| <code><a href="#commands-enable"><b>enable</b></a>(name: str)</code> | <code>None</code> | Switches the command `name` back on. |
| <code><a href="#commands-disable"><b>disable</b></a>(name: str)</code> | <code>None</code> | Switches the command `name` off: typed, it does nothing, as an unknown command. |

<a id="commands-allow"></a>

<div class="api-signature" markdown="1">

```python
# Decides who may cheat and type -debug.
def allow(fn: Callable[[Player], bool | None] | None) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable[[<a href="#player-class">Player</a>], bool &#124; None] &#124; None</code> | required | Called with each [Player](API-Game-modes#player-class); True or None allows the player, False refuses. None: every player may. |

```python
from proleak import modes

@modes.mode("host", title="Host cheats", subtitle="Only slot 1 may cheat.")
def setup(game):
    game.lanes[1].human()
    game.commands.cheats = "debug"
    game.commands.allow(lambda player: player.slot == 1)
```

</details>

---

<a id="commands-enabled"></a>

<div class="api-signature" markdown="1">

```python
# Whether the command name (without its -) answers.
def enabled(name: str) -> bool
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The command's name without its `-`, such as `"gold"`. |

</details>

---

<a id="commands-enable"></a>

<div class="api-signature" markdown="1">

```python
# Switches the command name back on.
def enable(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The command's name without its `-`, such as `"gold"`. |

</details>

---

<a id="commands-disable"></a>

<div class="api-signature" markdown="1">

```python
# Switches the command name off: typed, it does nothing, as an unknown
# command.
def disable(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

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

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import modes

@modes.on("wave.started")
def sturdy_gates(ev):
    for side in ("west", "east"):
        ev.game.gate(side).life = 400
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="gate-is_open"></a><code><b>is_open</b></code> <sub>read-only</sub> | <code>bool</code> | True while units walk through it. |
| <a id="gate-life"></a><code><b>life</b></code> <sub>read-only</sub> | <code>float &#124; None</code> | None, or the life of a closed gate the waiting wave must break: it opens when the life is gone. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#gate-open"><b>open</b></a>()</code> | <code>None</code> | Opens it now: the units it held go on. |
| <code><a href="#gate-close"><b>close</b></a>()</code> | <code>None</code> | Closes it: the next units to reach it wait. |

<a id="gate-open"></a>

<div class="api-signature" markdown="1">

```python
# Opens it now: the units it held go on.
def open() -> None
```

</div>

---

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
| <a id="game-economy"></a><code><b>economy</b></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | Income, kill bounty and mythium. Policies: `income`, `bounty`, `mythium_rate`. |
| <a id="game-building"></a><code><b>building</b></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | Building fighters. Policies: `can_build`, `cost`. |
| <a id="game-waves"></a><code><b>waves</b></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | The waves: what comes, and the build time before it. Policies: `units`, `build_seconds`, `next_wave`. |
| <a id="game-movement"></a><code><b>movement</b></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | How units walk their lane. Policies: `route`. |
| <a id="game-combat"></a><code><b>combat</b></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | Damage and target choice. Policies: `damage`, `target`. |
| <a id="game-mercenaries"></a><code><b>mercenaries</b></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | Hiring and sending mercenaries. Policies: `stock`, `delivery`. |
| <a id="game-spells"></a><code><b>spells</b></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | The legion spells offered at wave 11. Policies: `offer`. |
| <a id="game-notices"></a><code><b>notices</b></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | The messages and sounds that tell players what happens. It has no policies. |
| <a id="game-bots"></a><code><b>bots</b></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | The bots on the lanes. It has no policies. |
| <a id="game-gates"></a><code><b>gates</b></code> <sub>read-only</sub> | <code><a href="#system-class">System</a></code> | The corridor gates of the 2v2 map. Policies: `holds`, `opens`. |
| <a id="game-commands"></a><code><b>commands</b></code> <sub>read-only</sub> | <code><a href="#commands-class">Commands</a></code> | The chat commands: when the cheats work, who may use them, which commands answer. |
| <a id="game-lanes"></a><code><b>lanes</b></code> <sub>read-only</sub> | <code><a href="#lanes-class">Lanes</a></code> | The lanes by slot, 1 to 8: `game.lanes[1]`. Set who holds each one in `setup`. |
| <a id="game-players"></a><code><b>players</b></code> <sub>read-only</sub> | <code>list[<a href="#player-class">Player</a>]</code> | The players in the game. |
| <a id="game-wave"></a><code><b>wave</b></code> <sub>read-only</sub> | <code>int</code> | The wave being played or built for. |
| <a id="game-tick"></a><code><b>tick</b></code> <sub>read-only</sub> | <code>int</code> | The server clock, in milliseconds. |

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
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>owner</code> | <code>int &#124; None</code> | <code>None</code> | Keeps the units this slot owns. None: any owner. |
| <code>lane</code> | <code>int &#124; None</code> | <code>None</code> | Keeps the units on this slot's lane. None: any lane. |
| <code>type</code> | <code>str &#124; None</code> | <code>None</code> | Keeps the units of this unit type id, such as `peewee_unit_id`. None: any type. |

```python
from proleak import modes

@modes.on("lane.leaked")
def clear_lane(ev):
    for unit in ev.game.units(lane=ev.lane):
        unit.kill()
```

</details>

---

<a id="game-gate"></a>

<div class="api-signature" markdown="1">

```python
# The "west" or "east" corridor gate.
def gate(side: str) -> Gate
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>side</code> | <code>str</code> | required | `"west"` or `"east"`. |

</details>

---

<a id="game-unit"></a>

<div class="api-signature" markdown="1">

```python
# The unit with this id.
def unit(id: int) -> Unit
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>id</code> | <code>int</code> | required | The unit's id. |

</details>

---

<a id="game-random"></a>

<div class="api-signature" markdown="1">

```python
# A number from 0 to n - 1 from the game's own seeded stream.
def random(n: int) -> int
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>n</code> | <code>int</code> | required | How many numbers to draw from; above 0. |

```python
from proleak import modes

@modes.on("unit.spawned")
def lucky(ev):
    if ev.game.random(10) == 0:
        ev.unit.life *= 2
```

</details>

---

<a id="game-random_float"></a>

<div class="api-signature" markdown="1">

```python
# A number from 0 up to 1 from the game's own seeded stream.
def random_float() -> float
```

</div>

---

<a id="game-after"></a>

<div class="api-signature" markdown="1">

```python
# Runs fn() once, ms from now on the server clock; returns the timer.
def after(ms: int, fn: Callable[[], None]) -> int
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>ms</code> | <code>int</code> | required | How long from now, in milliseconds of the server clock. |
| <code>fn</code> | <code>Callable[[], None]</code> | required | The function to call, without arguments. |

```python
from proleak import modes

@modes.on("wave.started")
def reinforcements(ev):
    game = ev.game
    game.after(5000, lambda: game.spawn("peewee_unit_id", 1, 40, 60))
```

</details>

---

<a id="game-every"></a>

<div class="api-signature" markdown="1">

```python
# Runs fn() every ms until cancelled or the game ends; returns the timer.
def every(ms: int, fn: Callable[[], None]) -> int
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>ms</code> | <code>int</code> | required | The time between two calls, in milliseconds of the server clock. |
| <code>fn</code> | <code>Callable[[], None]</code> | required | The function to call, without arguments. |

```python
from proleak import modes

def pay(game):
    for player in game.players:
        player.gold += 1

@modes.on("game.started")
def start(ev):
    game = ev.game
    game.every(1000, lambda: pay(game))
```

</details>

---

<a id="game-cancel"></a>

<div class="api-signature" markdown="1">

```python
# Stops a timer from after or every.
def cancel(timer: int) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>timer</code> | <code>int</code> | required | The timer [after](API-Game-modes#game-after) or [every](API-Game-modes#game-every) returned. |

```python
from proleak import modes

def pay(game):
    for player in game.players:
        player.gold += 1

timer = None

@modes.on("wave.started")
def start(ev):
    global timer
    game = ev.game
    timer = game.every(1000, lambda: pay(game))

@modes.on("wave.ended")
def stop(ev):
    ev.game.cancel(timer)
```

</details>

---

<a id="game-spawn"></a>

<div class="api-signature" markdown="1">

```python
# A new unit of type for the owner slot at (x, z); it stands until ordered.
def spawn(type: str, owner: int, x: float, z: float) -> Unit
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>type</code> | <code>str</code> | required | The unit type id, such as `peewee_unit_id`. |
| <code>owner</code> | <code>int</code> | required | The slot that owns the unit. |
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |

```python
from proleak import modes

@modes.on("game.started")
def guard(ev):
    guard = ev.game.spawn("peewee_unit_id", 1, 40, 60)
    guard.controlled = True
```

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
| <a id="serverevent-game"></a><code><b>game</b></code> <sub>read-only</sub> | <code><a href="#game-class">Game</a></code> | The game of the running mode. |

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#mode"><b>mode</b></a>(name: str, *, title: str, subtitle: str, image: str &#124; None = None, tooltip: str &#124; None = None, hue: float &#124; None = None, info: str &#124; None = None, info_popup: str &#124; None = None, map: str &#124; None = None, players: int &#124; None = None, assets: list[str] &#124; None = None)</code> | <code>Callable[[<a href="#setup">Setup</a>], <a href="#setup">Setup</a>]</code> | Registers a game mode of this plugin; decorates its `setup(game)`. |
| <code><a href="#on"><b>on</b></a>(event: str, pre: bool = False, priority: int = 0)</code> | <code>Callable[[<a href="#serverhandler">ServerHandler</a>], <a href="#serverhandler">ServerHandler</a>]</code> | Subscribes a server-scope handler, called while this plugin's mode runs. |
| <code><a href="#play"><b>play</b></a>(name: str)</code> | <code>None</code> | Starts a local game with this plugin's mode `name`; raises `ModeError` with the reason. |
| <code><a href="#list_modes"><b>list_modes</b></a>()</code> | <code>list[dict]</code> | Every mode: the default game first, then each plugin's, as dicts (id, owner, name, title, map, players). |
| <code><a href="#game"><b>game</b></a>()</code> | <code><a href="#game-class">Game</a></code> | The running mode's game (server scope only). |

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
<summary><em>Details</em></summary>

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

```python
from proleak import modes

@modes.mode("half", title="Half damage", subtitle="Every hit does half its damage.")
def setup(game):
    game.lanes[1].human()
    game.lanes[2].bot(modes.bots.basic())
    game.lanes[5].idle()
    game.lanes[6].idle()
    game.mercenaries.enabled = False
```

</details>

---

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
<summary><em>Details</em></summary>

`ev` is a server event: its units are server units (`Unit`), its players `Player`, and
`ev.game` is the game.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>event</code> | <code>str</code> | required | A server event's name, such as `"wave.started"`. |
| <code>pre</code> | <code>bool</code> | <code>False</code> | True runs the handler before the server acts, where it may change editable fields or cancel. |
| <code>priority</code> | <code>int</code> | <code>0</code> | Higher runs first; ties go by plugin load order. |

```python
from proleak import modes

@modes.on("unit.damaged", pre=True)
def halve(ev):
    ev.damage *= 0.5

@modes.on("wave.ended")
def bonus(ev):
    for player in ev.game.players:
        player.gold += 10
```

</details>

---

<a id="play"></a>

<div class="api-signature" markdown="1">

```python
# Starts a local game with this plugin's mode name; raises ModeError with
# the reason.
def play(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The mode's name, as [mode](API-Game-modes#mode) registered it. |

```python
from proleak import errors, modes, ui

def start():
    try:
        modes.play("half")
    except errors.ModeError as e:
        ui.toast(str(e), header="Cannot start")

ui.main_menu.add("Half damage", on_click=start)
```

</details>

---

<a id="list_modes"></a>

<div class="api-signature" markdown="1">

```python
# Every mode: the default game first, then each plugin's, as dicts (id,
# owner, name, title, map, players).
def list_modes() -> list[dict]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import chat, modes

@chat.command("modes")
def show(cmd):
    cmd.reply(", ".join(m["title"] for m in modes.list_modes()))
```

</details>

---

<a id="game"></a>

<div class="api-signature" markdown="1">

```python
# The running mode's game (server scope only).
def game() -> Game
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import modes

def pay():
    for player in modes.game().players:
        player.gold += 1

@modes.on("game.started")
def start(ev):
    ev.game.every(1000, pay)
```

</details>

## Values

| Value | Type | Description |
|---|---|---|
| <a id="setup"></a><code><b>Setup</b></code> | <code>type</code> | A mode's `setup(game)`, run once on the server before the first client connects. |
| <a id="serverhandler"></a><code><b>ServerHandler</b></code> | <code>type</code> | A server-scope handler: it gets one [ServerEvent](API-Game-modes#serverevent-class). |

---

[Previous: Game data](API-Game-data) | [Next: Game state](API-Game-state)
