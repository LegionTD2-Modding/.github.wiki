# World

```python
from proleak import world
```

The game world as live objects: players, teams, units and areas. Read-only. Main thread only.

Values are read once per frame and cached (and read again when a unit appears or dies within the
frame), so loops over many units cost one read. A
[Unit](API-World#unit-class) handle follows one unit: once that unit dies or a new unit takes its id, reading it
raises [UnitGone](API-Errors#unitgone-class).

[Classes](#classes) | [Functions](#functions) | [Values](#values)

## Classes

| Class | Description |
|---|---|
| <code><a href="#area-class"><b>Area</b></a></code> | A rectangle of the map, such as a player's lane. |
| <code><a href="#unit-class"><b>Unit</b></a></code> | One unit on the map. |
| <code><a href="#player-class"><b>Player</b></a></code> | A player in the game. |
| <code><a href="#team-class"><b>Team</b></a></code> | A team: its players and its king. |

<a id="area-class"></a>

<div class="api-signature" markdown="1">

```python
# A rectangle of the map, such as a player's lane.
class Area
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import chat, world

@chat.command("left")
def left(cmd):
    you = world.player()
    if you is not None:
        cmd.reply(f"{len(you.lane.units(kind='wave'))} wave units on your lane")
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="area-name"></a><code><b>name</b></code> | <code>str</code> | Its name, such as <code>lane&nbsp;1</code>. |
| <a id="area-owner"></a><code><b>owner</b></code> | <code><a href="#player-class">Player</a> &#124; None</code> | The player it belongs to, or None. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#area-contains"><b>contains</b></a>(x: float, z: float)</code> | <code>bool</code> | True when map point <code>(x,&nbsp;z)</code> is inside. |
| <code><a href="#area-units"><b>units</b></a>(**filters)</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | The units standing in this area. |

<a id="area-contains"></a>

<div class="api-signature" markdown="1">

```python
# True when map point (x, z) is inside.
def contains(x: float, z: float) -> bool
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |

```python
from proleak import on, ui, world

@on("ping.received")
def pinged(ev):
    you = world.player()
    if you is not None and you.lane.contains(ev.x, ev.z):
        ui.toast(f"{ev.player.name} pinged your lane")
```

</details>

---

<a id="area-units"></a>

<div class="api-signature" markdown="1">

```python
# The units standing in this area.
def units(**filters) -> list[Unit]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>**filters</code> |  | any keywords | Any filters of [units](API-World#units), as keywords. |

</details>

<a id="unit-class"></a>

<div class="api-signature" markdown="1">

```python
# One unit on the map. Members read this frame's values.
class Unit
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import log, on

@on("unit.built")
def built(ev):
    u = ev.unit
    log.info(f"{u.name} ({u.legion}, tier {u.tier}): {u.hp:.0f}/{u.max_hp:.0f} at {u.x:.0f}, {u.z:.0f}")
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="unit-id"></a><code><b>id</b></code> | <code>int</code> | Its id; a new unit may take it once this one is gone. |
| <a id="unit-valid"></a><code><b>valid</b></code> <sub>read-only</sub> | <code>bool</code> | False once the unit died or a new unit took its id. |
| <a id="unit-type"></a><code><b>type</b></code> <sub>read-only</sub> | <code>str</code> | The unit type id, for example `peewee_unit_id`. |
| <a id="unit-kind"></a><code><b>kind</b></code> <sub>read-only</sub> | <code>str</code> | `fighter`, `wave_fighter`, `worker`, `king`, `mercenary`, `wave` or `other`. |
| <a id="unit-info"></a><code><b>info</b></code> <sub>read-only</sub> | <code><a href="API-Game-data#unitinfo-class">UnitInfo</a> &#124; None</code> | The [UnitInfo](API-Game-data#unitinfo-class) of the unit's type. |
| <a id="unit-name"></a><code><b>name</b></code> <sub>read-only</sub> | <code>str</code> | Display name, for example `Peewee`. |
| <a id="unit-legion"></a><code><b>legion</b></code> <sub>read-only</sub> | <code>str</code> | Legion name, for example `Element` (empty for units without one). |
| <a id="unit-tier"></a><code><b>tier</b></code> <sub>read-only</sub> | <code>int</code> | Fighter tier, 1 to 6; 0 for a unit with none. |
| <a id="unit-role"></a><code><b>role</b></code> <sub>read-only</sub> | <code>str</code> | The game's `inforole` field of its type; empty when the game sets none. |
| <a id="unit-attack_type"></a><code><b>attack_type</b></code> <sub>read-only</sub> | <code>str</code> | Attack type, such as `atk_magic`. |
| <a id="unit-armor_type"></a><code><b>armor_type</b></code> <sub>read-only</sub> | <code>str</code> | Armor type, such as `arm_heavy`. |
| <a id="unit-evolves_to"></a><code><b>evolves_to</b></code> <sub>read-only</sub> | <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | The unit types this unit can upgrade into. |
| <a id="unit-owner"></a><code><b>owner</b></code> <sub>read-only</sub> | <code><a href="#player-class">Player</a> &#124; None</code> | The owning [Player](API-World#player-class), or None for units no player owns (wave units, kings). |
| <a id="unit-hp"></a><code><b>hp</b></code> <sub>read-only</sub> | <code>float</code> | Health now. |
| <a id="unit-max_hp"></a><code><b>max_hp</b></code> <sub>read-only</sub> | <code>float</code> | Maximum health. |
| <a id="unit-mana"></a><code><b>mana</b></code> <sub>read-only</sub> | <code>float</code> | Mana now. |
| <a id="unit-max_mana"></a><code><b>max_mana</b></code> <sub>read-only</sub> | <code>float</code> | Maximum mana. |
| <a id="unit-x"></a><code><b>x</b></code> <sub>read-only</sub> | <code>float</code> | Map x position. |
| <a id="unit-z"></a><code><b>z</b></code> <sub>read-only</sub> | <code>float</code> | Map z position. |
| <a id="unit-alive"></a><code><b>alive</b></code> <sub>read-only</sub> | <code>bool</code> | True while the unit is alive. |
| <a id="unit-hidden"></a><code><b>hidden</b></code> <sub>read-only</sub> | <code>bool</code> | True for a placed fighter the game hides while its wave fighter fights. |
| <a id="unit-upgrades"></a><code><b>upgrades</b></code> <sub>read-only</sub> | <code>list[str]</code> | Upgrade ids bought for this unit. |
| <a id="unit-researches"></a><code><b>researches</b></code> <sub>read-only</sub> | <code>list[str]</code> | Research ids that apply to this unit. |
| <a id="unit-abilities"></a><code><b>abilities</b></code> <sub>read-only</sub> | <code>list[str]</code> | Extra abilities on the unit, such as the one a legion spell grants. |
| <a id="unit-buffs"></a><code><b>buffs</b></code> <sub>read-only</sub> | <code>dict[str, int]</code> | <code>{buff&#95;type:&nbsp;stacks}</code> on the unit now. |
| <a id="unit-spell"></a><code><b>spell</b></code> <sub>read-only</sub> | <code><a href="API-Game-data#spellinfo-class">SpellInfo</a> &#124; None</code> | The [SpellInfo](API-Game-data#spellinfo-class) of the legion spell placed on this fighter, or None. |
| <a id="unit-target"></a><code><b>target</b></code> <sub>read-only</sub> | <code><a href="#unit-class">Unit</a> &#124; None</code> | The unit this one attacks, or None. |
| <a id="unit-targeted_by"></a><code><b>targeted_by</b></code> <sub>read-only</sub> | <code>list[<a href="#unit-class">Unit</a>]</code> | The units attacking this one. |
| <a id="unit-placed"></a><code><b>placed</b></code> <sub>read-only</sub> | <code><a href="#unit-class">Unit</a> &#124; None</code> | For a wave fighter, the placed fighter it fights for; else None. |
| <a id="unit-wave_fighter"></a><code><b>wave_fighter</b></code> <sub>read-only</sub> | <code><a href="#unit-class">Unit</a> &#124; None</code> | For a placed fighter, the unit that fights for it during a wave; else None. |
| <a id="unit-area"></a><code><b>area</b></code> <sub>read-only</sub> | <code><a href="#area-class">Area</a> &#124; None</code> | The lane the unit stands in, or None. |

<a id="player-class"></a>

<div class="api-signature" markdown="1">

```python
# A player in the game. Members read this frame's values.
class Player
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="player-slot"></a><code><b>slot</b></code> | <code>int</code> | Its slot, 1 to 8. |
| <a id="player-name"></a><code><b>name</b></code> <sub>read-only</sub> | <code>str</code> | Display name. |
| <a id="player-is_local"></a><code><b>is_local</b></code> <sub>read-only</sub> | <code>bool</code> | True for the player this client controls. |
| <a id="player-team"></a><code><b>team</b></code> <sub>read-only</sub> | <code><a href="#team-class">Team</a> &#124; None</code> | The player's [Team](API-World#team-class). |
| <a id="player-teammates"></a><code><b>teammates</b></code> <sub>read-only</sub> | <code>list[<a href="#player-class">Player</a>]</code> | The other players of the team. |
| <a id="player-attacking"></a><code><b>attacking</b></code> <sub>read-only</sub> | <code><a href="#player-class">Player</a> &#124; None</code> | The player this one sends to. |
| <a id="player-defending"></a><code><b>defending</b></code> <sub>read-only</sub> | <code><a href="#player-class">Player</a> &#124; None</code> | The player sending to this one. |
| <a id="player-gold"></a><code><b>gold</b></code> <sub>read-only</sub> | <code>int</code> | Gold now. |
| <a id="player-mythium"></a><code><b>mythium</b></code> <sub>read-only</sub> | <code>int</code> | Mythium now. |
| <a id="player-income"></a><code><b>income</b></code> <sub>read-only</sub> | <code>int</code> | Income. |
| <a id="player-workers"></a><code><b>workers</b></code> <sub>read-only</sub> | <code>float</code> | Worker count (fractional while one trains). |
| <a id="player-food"></a><code><b>food</b></code> <sub>read-only</sub> | <code>int</code> | Food used. |
| <a id="player-food_cap"></a><code><b>food_cap</b></code> <sub>read-only</sub> | <code>int</code> | Food available. |
| <a id="player-value"></a><code><b>value</b></code> <sub>read-only</sub> | <code>int</code> | Fighter value. |
| <a id="player-connected"></a><code><b>connected</b></code> <sub>read-only</sub> | <code>bool</code> | True while connected. |
| <a id="player-afk"></a><code><b>afk</b></code> <sub>read-only</sub> | <code>bool</code> | True when marked away from keyboard. |
| <a id="player-legion"></a><code><b>legion</b></code> <sub>read-only</sub> | <code><a href="API-Game-data#legioninfo-class">LegionInfo</a> &#124; None</code> | The [LegionInfo](API-Game-data#legioninfo-class) of the chosen legion, or None. |
| <a id="player-mastermind"></a><code><b>mastermind</b></code> <sub>read-only</sub> | <code><a href="API-Game-data#mastermindinfo-class">MastermindInfo</a> &#124; None</code> | The [MastermindInfo](API-Game-data#mastermindinfo-class) of the playstyle, or None. |
| <a id="player-spell"></a><code><b>spell</b></code> <sub>read-only</sub> | <code><a href="API-Game-data#spellinfo-class">SpellInfo</a> &#124; None</code> | The [SpellInfo](API-Game-data#spellinfo-class) of the chosen legion spell, or None. |
| <a id="player-rolls"></a><code><b>rolls</b></code> <sub>read-only</sub> | <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | The fighters this player can build (a Mastermind roll). |
| <a id="player-king_upgrades"></a><code><b>king_upgrades</b></code> <sub>read-only</sub> | <code>dict[str, int]</code> | <code>{"attack":&nbsp;n,&nbsp;"regen":&nbsp;n,&nbsp;"spell":&nbsp;n}</code> levels bought. |
| <a id="player-lane"></a><code><b>lane</b></code> <sub>read-only</sub> | <code><a href="#area-class">Area</a></code> | The player's lane as an [Area](API-World#area-class). |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#player-units"><b>units</b></a>(**filters)</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | The player's units. |
| <code><a href="#player-fighters"><b>fighters</b></a>(**filters)</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | The player's placed fighters. |
| <code><a href="#player-workers_units"><b>workers_units</b></a>()</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | The player's worker units. |
| <code><a href="#player-mercenaries_sent"><b>mercenaries_sent</b></a>(wave: int &#124; None = None)</code> | <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | The types of the mercenaries this player sent, in one wave or in every wave. |
| <code><a href="#player-mercenaries_received"><b>mercenaries_received</b></a>(wave: int &#124; None = None)</code> | <code>list[<a href="API-Game-data#unitinfo-class">UnitInfo</a>]</code> | The types of the mercenaries sent at this player, in one wave or in every wave. |
| <code><a href="#player-leaked"><b>leaked</b></a>(wave: int &#124; None = None)</code> | <code>float</code> | Leaked percent for a wave. |
| <code><a href="#player-selected"><b>selected</b></a>()</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | The units this player has selected; empty for other players (the game keeps only yours). |

<a id="player-units"></a>

<div class="api-signature" markdown="1">

```python
# The player's units.
def units(**filters) -> list[Unit]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>**filters</code> |  | any keywords | Any filters of [units](API-World#units), as keywords. |

</details>

---

<a id="player-fighters"></a>

<div class="api-signature" markdown="1">

```python
# The player's placed fighters.
def fighters(**filters) -> list[Unit]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>**filters</code> |  | any keywords | Any filters of [units](API-World#units), as keywords. |

```python
from proleak import chat, world

@chat.command("peewees")
def peewees(cmd):
    you = world.player()
    if you is not None:
        cmd.reply(f"{len(you.fighters(name='Peewee'))} Peewees, {len(you.fighters(tier=6))} tier 6")
```

</details>

---

<a id="player-workers_units"></a>

<div class="api-signature" markdown="1">

```python
# The player's worker units.
def workers_units() -> list[Unit]
```

</div>

---

<a id="player-mercenaries_sent"></a>

<div class="api-signature" markdown="1">

```python
# The types of the mercenaries this player sent, in one wave or in every
# wave.
def mercenaries_sent(wave: int | None = None) -> list[UnitInfo]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: every wave, in order. |

```python
from proleak import log, on, world

@on("wave.ended")
def sent(ev):
    you = world.player()
    if you is not None:
        log.info(", ".join(m.name for m in you.mercenaries_sent(ev.wave)))
```

</details>

---

<a id="player-mercenaries_received"></a>

<div class="api-signature" markdown="1">

```python
# The types of the mercenaries sent at this player, in one wave or in every
# wave.
def mercenaries_received(wave: int | None = None) -> list[UnitInfo]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: every wave, in order. |

```python
from proleak import on, ui, world

@on("wave.started")
def incoming(ev):
    you = world.player()
    mercs = you.mercenaries_received(ev.wave) if you else []
    if mercs:
        ui.toast(", ".join(m.name for m in mercs), header="Incoming")
```

</details>

---

<a id="player-leaked"></a>

<div class="api-signature" markdown="1">

```python
# Leaked percent for a wave.
def leaked(wave: int | None = None) -> float
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: the current wave. |

```python
from proleak import chat, on, world

@on("wave.ended")
def leak(ev):
    you = world.player()
    if you is not None and you.leaked(ev.wave) > 0:
        chat.say(f"leaked {you.leaked(ev.wave):.0f}% of wave {ev.wave}")
```

</details>

---

<a id="player-selected"></a>

<div class="api-signature" markdown="1">

```python
# The units this player has selected; empty for other players (the game
# keeps only yours).
def selected() -> list[Unit]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import input, log, world

@input.key("I", ctrl=True)
def inspect(ev):
    you = world.player()
    for u in you.selected() if you else []:
        log.info(f"{u.name}: {u.hp:.0f} hp, buffs {u.buffs}")
```

</details>

<a id="team-class"></a>

<div class="api-signature" markdown="1">

```python
# A team: its players and its king.
class Team
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="team-id"></a><code><b>id</b></code> | <code>int</code> | Its id. |
| <a id="team-players"></a><code><b>players</b></code> <sub>read-only</sub> | <code>list[<a href="#player-class">Player</a>]</code> | The team's players. |
| <a id="team-king"></a><code><b>king</b></code> <sub>read-only</sub> | <code><a href="#unit-class">Unit</a> &#124; None</code> | The team's king as a [Unit](API-World#unit-class), or None. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#team-leaked"><b>leaked</b></a>(wave: int &#124; None = None)</code> | <code>float</code> | Sum of the players' leaked percent for a wave. |

<a id="team-leaked"></a>

<div class="api-signature" markdown="1">

```python
# Sum of the players' leaked percent for a wave.
def leaked(wave: int | None = None) -> float
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>wave</code> | <code>int &#124; None</code> | <code>None</code> | The wave's number. None: the current wave. |

```python
from proleak import log, on, world

@on("wave.ended")
def team_leak(ev):
    you = world.player()
    if you is not None and you.team is not None:
        log.info(f"your team leaked {you.team.leaked(ev.wave):.0f}%")
```

</details>

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#players"><b>players</b></a>()</code> | <code>list[<a href="#player-class">Player</a>]</code> | Every playing player. |
| <code><a href="#player"><b>player</b></a>(slot: int &#124; None = ...)</code> | <code><a href="#player-class">Player</a> &#124; None</code> | The [Player](API-World#player-class) in `slot`, or None. |
| <code><a href="#teams"><b>teams</b></a>()</code> | <code>list[<a href="#team-class">Team</a>]</code> | Every team. |
| <code><a href="#unit"><b>unit</b></a>(unit_id: int)</code> | <code><a href="#unit-class">Unit</a> &#124; None</code> | The [Unit](API-World#unit-class) with this id now, or None. |
| <code><a href="#units"><b>units</b></a>(kind: str &#124; None = None, type: str &#124; None = None, name: str &#124; None = None, legion: str &#124; None = None, tier: int &#124; None = None, role: str &#124; None = None, spell: str &#124; None = None, buff: str &#124; None = None, attack_type: str &#124; None = None, armor_type: str &#124; None = None, owner: <a href="#player-class">Player</a> &#124; int &#124; None = None, wave: bool &#124; None = None, near: tuple[float, float, float] &#124; None = None, where: Callable[[<a href="#unit-class">Unit</a>], bool] &#124; None = None)</code> | <code>list[<a href="#unit-class">Unit</a>]</code> | Every unit matching each filter given; a filter left None matches every unit. |

<a id="players"></a>

<div class="api-signature" markdown="1">

```python
# Every playing player.
def players() -> list[Player]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import chat, world

@chat.command("eco")
def eco(cmd):
    for p in world.players():
        cmd.reply(f"{p.name}: {p.gold} gold, {p.income} income, {p.workers:.1f} workers")
```

</details>

---

<a id="player"></a>

<div class="api-signature" markdown="1">

```python
# The Player in slot, or None.
def player(slot: int | None = ...) -> Player | None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

Without a slot, the player this client controls (None outside a game).

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>slot</code> | <code>int &#124; None</code> | <code>...</code> | The player's slot, 1 to 8. Left out: the player this client controls. |

```python
from proleak import log, on, world

@on("wave.ended")
def report(ev):
    you = world.player()                # the player this client controls
    if you is not None:
        log.info(f"wave {ev.wave}: {len(you.fighters())} fighters, king at {you.team.king.hp:.0f}")
    second = world.player(2)            # None while nobody plays slot 2
    if second is not None:
        log.info(f"{second.name}: value {second.value}")
```

</details>

---

<a id="teams"></a>

<div class="api-signature" markdown="1">

```python
# Every team.
def teams() -> list[Team]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import chat, world

@chat.command("kings")
def kings(cmd):
    for team in world.teams():
        if team.king is not None:
            cmd.reply(f"team {team.id}: king at {team.king.hp:.0f}")
```

</details>

---

<a id="unit"></a>

<div class="api-signature" markdown="1">

```python
# The Unit with this id now, or None.
def unit(unit_id: int) -> Unit | None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_id</code> | <code>int</code> | required | The unit's id. |

```python
from proleak import chat, world

@chat.command("unit")                   # !unit 41
def show(cmd):
    u = world.unit(int(cmd.args[0]))
    cmd.reply(f"{u.name}: {u.hp:.0f} hp" if u else "no such unit")
```

</details>

---

<a id="units"></a>

<div class="api-signature" markdown="1">

```python
# Every unit matching each filter given; a filter left None matches every
# unit.
def units(
    kind: str | None = None,
    type: str | None = None,
    name: str | None = None,
    legion: str | None = None,
    tier: int | None = None,
    role: str | None = None,
    spell: str | None = None,
    buff: str | None = None,
    attack_type: str | None = None,
    armor_type: str | None = None,
    owner: Player | int | None = None,
    wave: bool | None = None,
    near: tuple[float, float, float] | None = None,
    where: Callable[[Unit], bool] | None = None,
) -> list[Unit]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>kind</code> | <code>str &#124; None</code> | <code>None</code> | The unit's [kind](API-World#unit-kind): `fighter`, `wave_fighter`, `worker`, `king`, `mercenary`, `wave` or `other`. |
| <code>type</code> | <code>str &#124; None</code> | <code>None</code> | The unit type id, such as `peewee_unit_id`, ignoring case. |
| <code>name</code> | <code>str &#124; None</code> | <code>None</code> | The unit's display name or its type id, ignoring case. |
| <code>legion</code> | <code>str &#124; None</code> | <code>None</code> | Its legion's id or name, ignoring case. |
| <code>tier</code> | <code>int &#124; None</code> | <code>None</code> | Its tier, 1 to 6. |
| <code>role</code> | <code>str &#124; None</code> | <code>None</code> | The game's `inforole`, ignoring case. |
| <code>spell</code> | <code>str &#124; None</code> | <code>None</code> | The legion spell on it, by id or name. |
| <code>buff</code> | <code>str &#124; None</code> | <code>None</code> | A buff id it carries now. |
| <code>attack_type</code> | <code>str &#124; None</code> | <code>None</code> | Its attack type, such as `atk_pierce`, ignoring case. |
| <code>armor_type</code> | <code>str &#124; None</code> | <code>None</code> | Its armor type, such as `arm_fortified`, ignoring case. |
| <code>owner</code> | <code><a href="#player-class">Player</a> &#124; int &#124; None</code> | <code>None</code> | The owner, as a [Player](API-World#player-class) or a slot. |
| <code>wave</code> | <code>bool &#124; None</code> | <code>None</code> | True keeps the wave's creatures only, as `kind="wave"` does. |
| <code>near</code> | <code>tuple[float, float, float] &#124; None</code> | <code>None</code> | <code>(x,&nbsp;z,&nbsp;radius)</code>: keeps the units within `radius` of map point <code>(x,&nbsp;z)</code>. |
| <code>where</code> | <code>Callable[[<a href="#unit-class">Unit</a>], bool] &#124; None</code> | <code>None</code> | Called with each unit the other filters kept; keeps those it returns True for. |

```python
from proleak import chat, world

@chat.command("hurt")
def hurt(cmd):
    weak = world.units(kind="wave_fighter", owner=world.player(), where=lambda u: u.hp < u.max_hp / 2)
    cmd.reply(", ".join(u.name for u in weak) or "nobody below half")
```

</details>

## Values

| Value | Type | Description |
|---|---|---|
| <a id="wave"></a><code><b>wave</b></code> <sub>read-only</sub> | <code>int</code> | The wave being played or built for; 0 outside a game. |
| <a id="phase"></a><code><b>phase</b></code> <sub>read-only</sub> | <code>str</code> | `"build"` or `"fight"`; `"none"` outside a game. |
| <a id="wave_info"></a><code><b>wave_info</b></code> <sub>read-only</sub> | <code><a href="API-Game-data#waveinfo-class">WaveInfo</a> &#124; None</code> | The [WaveInfo](API-Game-data#waveinfo-class) of `wave`, or None. |

---

[Previous: User interface](API-User-interface) | [Next: Events](Events)
