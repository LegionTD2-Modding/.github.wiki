# Local games

ProLeak comes with its own game server, which runs inside the game on your computer. A local
game plays the official rules against bots, alone or in teams, with the sandbox, the special
modes and the [game modes](Game-modes) plugins add. The official servers never learn of a local
game.

> [!NOTE]
> **Developer mode**
>
> Local games are part of developer mode for now: set <code>dev:&nbsp;true</code> in
> `ProLeak/config/proleak.yml` (see [Settings](Settings#developer-mode)).

**Contents**

- [Starting a game](#starting-a-game)
- [Teams and bots](#teams-and-bots)
- [Picking legions](#picking-legions)
- [Map and Elo](#map-and-elo)
- [Sandbox](#sandbox)
- [Shared middle lanes](#shared-middle-lanes)
- [Special modes](#special-modes)
- [Beyond the game's rules](#beyond-the-games-rules)
- [Ending a game](#ending-a-game)

## Starting a game

1. In the main menu, open **Solo & Co-op**.
2. Pick a card after the game's own: **Legion TD 2** plays the game as the official server does;
   each other card is a [game mode](Game-modes) from a plugin.
3. The game is prepared, and the loading screen opens with ProLeak's logo.

The `local_*` keys of `ProLeak/config/proleak.yml` set up local games. ProLeak reads the file as
the game starts, so a change applies after a restart.

## Teams and bots

```yaml
local_teams: 2v2
```

`local_teams:` seats players on both sides: `2v2` puts you in slot 1 and bots named ProLeak BOT
in slots 2, 5 and 6. Unset, you play alone. The lanes pick the map (see [Map and
Elo](#map-and-elo)).

Each bot builds toward the wave's recommended value, buys workers, sends mercenaries and heals
its king (see [Game modes](Game-modes#lanes)). Waves, leaks, mercenaries and leak gold work as
they do online.

## Picking legions

A local game waits for you to pick a legion, like an online one. `local_autopick:` picks for a
player who has not chosen once `local_autopick_seconds:` (20 by default) remain of wave 1's
build phase:

| Value | Picks |
|---|---|
| `random` | any legion but the Mastermind |
| `forsaken` | that legion, by its builder's name |
| `mastermind`, `mastermind:random` | the Mastermind, with a random playstyle |
| `mastermind:greed` | the Mastermind, with that playstyle |
| `random:random` | any legion, the Mastermind included, with a random playstyle |
| `random:chaos` | any legion, with Chaos if the Mastermind comes up |

A playstyle window left open is finished the same way. A value naming no legion or playstyle
keeps the game from starting, with the reason.

`local_bot_autopick:` takes the same values for every bot, as the game is set up. Unset, each
bot is the Mastermind with one of a bot's fourteen playstyles at random.

## Map and Elo

| Key | Meaning |
|---|---|
| `local_map` | The map, as its zip in the game's `Maps` folder is named (`legiontd2` or `legiontd2_2v2`). Unset, the 2v2 map for two lanes a side or fewer and the classic map for three or four. The 2v2 map seats two a side. |
| `local_seasonal` | `true` shows the classic map's seasonal decorations (lights, snowmen, candy canes) as the game does: in a game build that switches them on for the season, with the video option for seasonal decorations on. Unset, local games hide them. |
| `local_game_elo` | The game Elo, 0 to 10000, for the few rules that depend on it (such as the Mastermind draw). Unset, those rules use their default. |

## Sandbox

<code>local&#95;sandbox:&nbsp;true</code> plays the game as the official sandbox: 10000 gold and mythium, a supply
cap of 100, an hour to build before the first wave, sales at full value and the debug bar. Its
chat commands work as they do there:

| Command | Does |
|---|---|
| `greedisgood` | +10000 gold and mythium, supply cap 100 |
| <code>-gold&nbsp;N</code>, <code>-mythium&nbsp;N</code>, <code>-workers&nbsp;N</code>, <code>-income&nbsp;N</code> | sets that value |
| <code>-supply&nbsp;N</code> | sets the supply cap, up to 100 |
| <code>-builder&nbsp;N</code> | picks the legion of index N, again at any time |
| <code>-wave&nbsp;N</code> | sets the wave to N at any time, with an hour on the timer |
| <code>-mana&nbsp;N</code> | sets the selected unit's mana to N percent of its most |
| `-nodouble` | turns double workers (from wave 15) on or off |
| `-start` | starts the wave in a second |
| `-clear` | removes the wave's units once all have spawned |
| `-lockwave` | repeats the current wave until used again, with the same gold, mythium and mercenaries each time |

## Shared middle lanes

On the classic map each pair of neighbouring lanes shares a middle below their ends, and a local
game lets every player build there from the start.

- A fighter in the middle closes both partners' lanes, and a fighter in a lane closes the
  middle.
- When a pair builds in the middle, both waves walk down to it, and the pair leaks and clears
  as one.

## Special modes

| Key | Mode |
|---|---|
| <code>local&#95;special&#95;mode:&nbsp;giga&#95;mercs</code> | Giga Mercs |
| <code>local&#95;gold&#95;rush:&nbsp;true</code> | Gold Rush (any map but the 2v2 one) |
| <code>local&#95;income&#95;and&#95;chill:&nbsp;true</code> | Income and Chill |

The mode and any special mode are announced a few seconds after the legion is picked.

<details>
<summary>Giga Mercs</summary>

Each mercenary a player hires merges into the first one of its type still waiting, which
grows a stack. Each stack counts for the bounty and the send, and makes some mercenaries'
abilities stronger (the Brute's slow, the Kraken's stun and a few others).

</details>

<details>
<summary>Gold Rush</summary>

Mythium gathers at 0.94, each cleared wave pays every player its number squared in gold
before the income, a king upgrade adds 5 income, and a mercenary adds a quarter of its
mythium cost (a fifth for the stronger ones, such as the Kraken). The client shows these
incomes in its tooltips for the length of the game.

</details>

<details>
<summary>Income and Chill</summary>

Each wave's spawn sets the send choice back to Auto Income, and the bots send for income all
game (with Auto Power from wave 21). In a Gold Rush, a player who keeps 20 mythium or more
with the auto send off at a wave's rewards misses that wave's gold.

</details>

## Beyond the game's rules

Two keys change what the game itself does. Both are off unless set.

| Key | Does |
|---|---|
| <code>local&#95;maphack&#95;shows&#95;king:&nbsp;true</code> | After `-maphack`, the enemy king stays in view through the build phases. The game hides it during every build phase, maphack or not. |
| <code>local&#95;show&#95;all&#95;ready:&nbsp;true</code> | When the last player is ready, the count shows everyone ready before the wave starts. The game leaves the count one player short. |

## Ending a game

- The surrender button (or `-ff` in chat) surrenders once: the team's king falls (before wave 1
  too), the camera turns to it and the game ends lost.
- `-abandon` ends it lost at once.

Either way the end screen follows. When the client leaves a local game it forgets the game's id,
so nothing about the game reaches the official servers; the Last Game line of your profile still
opens its end screen.

Local games can be recorded and watched again like any other: see [Replay your
games](Replay-your-games).

---

[Previous: Stream events](Stream-events) | [Next: Your first plugin](Your-first-plugin)
