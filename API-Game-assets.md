# Game assets

```python
from proleak import assets
```

The game's assets as this player hears and sees them: sounds, music, models, the map, effects and lighting.

A plugin plays the game's sounds and effects wherever it likes, places the game's models or its
own (from a Unity asset bundle in its folder), puts its own sounds and models in place of the
game's, moves, hides and resizes the map's decorations, shows a model in place of the whole map,
and sets the lighting. The changes reach this player only.

What players buy (skins, monuments, and the models, effects and sounds that come with them) is a
cosmetic: a call that names one works on a local ProLeak server only, raises `NotAllowedHere`
elsewhere, and what it changed goes back to the game's own as the player leaves the local game.
What a plugin changes during a game goes back to the game's own as the player leaves that game,
and everything it changed goes back when the plugin unloads. A plugin registers the game's
assets it uses while it loads ([register](API-Game-assets#register)).

[Classes](#classes) | [Functions](#functions)

## Classes

| Class | Description |
|---|---|
| <code><a href="#sound-class"><b>Sound</b></a></code> | A sound file of the plugin, from [load_sound](API-Game-assets#load_sound). |
| <code><a href="#bundle-class"><b>Bundle</b></a></code> | A Unity asset bundle of the plugin, from [load_bundle](API-Game-assets#load_bundle). |
| <code><a href="#effect-class"><b>Effect</b></a></code> | An effect playing, from [play_effect](API-Game-assets#play_effect). |
| <code><a href="#doodad-class"><b>Doodad</b></a></code> | One decoration of the map (a tree, a rock, a building, a light), or a model a plugin placed. |

<a id="sound-class"></a>

<div class="api-signature" markdown="1">

```python
# A sound file of the plugin, from load_sound.
class Sound
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import assets, on, sfx

ding = assets.load_sound("sounds/ding.wav")

@on("wave.ended")
def ended(ev):
    if ding.state == "ready":
        sfx.play_global(ding.path)
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="sound-file"></a><code><b>file</b></code> | <code>str</code> | The file's path in the plugin folder. |
| <a id="sound-path"></a><code><b>path</b></code> <sub>read-only</sub> | <code>str</code> | Where the game finds the sound once ready: any call that takes a sound path takes it. |
| <a id="sound-state"></a><code><b>state</b></code> <sub>read-only</sub> | <code>str</code> | `"loading"`, `"ready"`, or <code>"failed:&nbsp;"</code> and the reason. A sound loads in the background. |

<a id="bundle-class"></a>

<div class="api-signature" markdown="1">

```python
# A Unity asset bundle of the plugin, from load_bundle.
class Bundle
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import assets, log, on

statues = assets.load_bundle("art/statues.bundle")

@on("game.started")
def place(ev):
    if statues.state == "ready":
        log.info(statues.names())
        assets.place(statues.model("assets/statue.prefab"), 70, 50, scale=2)
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="bundle-file"></a><code><b>file</b></code> | <code>str</code> | The file's path in the plugin folder. |
| <a id="bundle-state"></a><code><b>state</b></code> <sub>read-only</sub> | <code>str</code> | `"loading"`, `"ready"`, or <code>"failed:&nbsp;"</code> and the reason. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#bundle-names"><b>names</b></a>()</code> | <code>list[str]</code> | The assets and scenes the bundle holds, such as `"assets/models/tower.prefab"` and `"assets/scenes/arena.unity"`; empty while it loads. |
| <code><a href="#bundle-model"><b>model</b></a>(name: str)</code> | <code>str</code> | The path of the bundle's model `name` (one of [names](API-Game-assets#bundle-names)), for [place](API-Game-assets#place), [replace](API-Game-assets#replace) and [replace_map](API-Game-assets#replace_map). |

<a id="bundle-names"></a>

<div class="api-signature" markdown="1">

```python
# The assets and scenes the bundle holds, such as
# "assets/models/tower.prefab" and "assets/scenes/arena.unity"; empty while
# it loads.
def names() -> list[str]
```

</div>

---

<a id="bundle-model"></a>

<div class="api-signature" markdown="1">

```python
# The path of the bundle's model name (one of names), for place, replace and
# replace_map.
def model(name: str) -> str
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | One of [names](API-Game-assets#bundle-names), such as `"assets/statue.prefab"`. |

</details>

<a id="effect-class"></a>

<div class="api-signature" markdown="1">

```python
# An effect playing, from play_effect.
class Effect
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import assets, on

assets.register("Particles/VFX/Environment/FallingSnow.pkfx")
snow = None

@on("phase.changed")
def weather(ev):
    global snow
    if ev.phase == "fight":
        snow = assets.play_effect("Particles/VFX/Environment/FallingSnow.pkfx", 40, 60)
    elif snow is not None:
        snow.stop()
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="effect-path"></a><code><b>path</b></code> | <code>str</code> | The effect's path. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#effect-stop"><b>stop</b></a>()</code> | <code>None</code> | Ends the effect. |

<a id="effect-stop"></a>

<div class="api-signature" markdown="1">

```python
# Ends the effect.
def stop() -> None
```

</div>

<a id="doodad-class"></a>

<div class="api-signature" markdown="1">

```python
# One decoration of the map (a tree, a rock, a building, a light), or a
# model a plugin placed.
class Doodad
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

From [doodads](API-Game-assets#doodads) and [place](API-Game-assets#place). Changing a doodad
holds it for this plugin until [reset](API-Game-assets#doodad-reset), or until the player
leaves the game the change was made in.

```python
from proleak import assets, on

snow = "Particles/VFX/Environment/FallingSnow.pkfx"
assets.register(snow)

@on("game.started")
def garden(ev):
    pine = assets.doodad("Trees/Pine_03")
    pine.move(42, 61)                   # on the ground; move(42, 61, y=3) at a height
    pine.turn_to(90)
    pine.resize(1.5)
    pine.show_effect(snow)
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="doodad-path"></a><code><b>path</b></code> | <code>str</code> | Where it sits under the map's doodads, such as `"Trees/Pine_03"`; a placed model's id. |
| <a id="doodad-x"></a><code><b>x</b></code> | <code>float</code> | Map x. |
| <a id="doodad-y"></a><code><b>y</b></code> | <code>float</code> | Height. |
| <a id="doodad-z"></a><code><b>z</b></code> | <code>float</code> | Map z. |
| <a id="doodad-turn"></a><code><b>turn</b></code> | <code>float</code> | Its turn in degrees. |
| <a id="doodad-scale"></a><code><b>scale</b></code> | <code>float</code> | Its size against its own. |
| <a id="doodad-visible"></a><code><b>visible</b></code> | <code>bool</code> | Whether it shows. |
| <a id="doodad-effect"></a><code><b>effect</b></code> | <code>str</code> | The effect it shows; empty for none. |
| <a id="doodad-children"></a><code><b>children</b></code> | <code>int</code> | How many doodads sit directly under it: a group such as `"DoodadsV1/_ROCKS"` holds others (hiding it hides them all); 0 for a single model. |
| <a id="doodad-like"></a><code><b>like</b></code> | <code>str &#124; None</code> | For a placed model: the model it shows. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#doodad-hide"><b>hide</b></a>()</code> | <code>None</code> | It no longer shows. |
| <code><a href="#doodad-show"><b>show</b></a>()</code> | <code>None</code> | It shows again. |
| <code><a href="#doodad-move"><b>move</b></a>(x: float, z: float, y: float &#124; None = None)</code> | <code>None</code> | It stands at map point <code>(x,&nbsp;z)</code>, on the ground or at height `y`. |
| <code><a href="#doodad-turn_to"><b>turn_to</b></a>(degrees: float)</code> | <code>None</code> | It faces `degrees` round the vertical axis. |
| <code><a href="#doodad-resize"><b>resize</b></a>(scale: float)</code> | <code>None</code> | Its size against its own, above 0 and at most 10. |
| <code><a href="#doodad-show_effect"><b>show_effect</b></a>(path: str)</code> | <code>None</code> | Its effects show the game's effect at `path` (an empty path shows none). |
| <code><a href="#doodad-reset"><b>reset</b></a>()</code> | <code>None</code> | It looks as the game made it again; a placed model goes. |

<a id="doodad-hide"></a>

<div class="api-signature" markdown="1">

```python
# It no longer shows.
def hide() -> None
```

</div>

---

<a id="doodad-show"></a>

<div class="api-signature" markdown="1">

```python
# It shows again.
def show() -> None
```

</div>

---

<a id="doodad-move"></a>

<div class="api-signature" markdown="1">

```python
# It stands at map point (x, z), on the ground or at height y.
def move(x: float, z: float, y: float | None = None) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |
| <code>y</code> | <code>float &#124; None</code> | <code>None</code> | The height. None: on the ground. |

</details>

---

<a id="doodad-turn_to"></a>

<div class="api-signature" markdown="1">

```python
# It faces degrees round the vertical axis.
def turn_to(degrees: float) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>degrees</code> | <code>float</code> | required | The direction it faces, in degrees round the vertical axis. |

</details>

---

<a id="doodad-resize"></a>

<div class="api-signature" markdown="1">

```python
# Its size against its own, above 0 and at most 10.
def resize(scale: float) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>scale</code> | <code>float</code> | required | Its size against its own, above 0 and at most 10. |

</details>

---

<a id="doodad-show_effect"></a>

<div class="api-signature" markdown="1">

```python
# Its effects show the game's effect at path (an empty path shows none).
def show_effect(path: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | A path of the game's effects, such as `"Particles/VFX/Environment/FallingSnow.pkfx"`. An empty path shows none. |

</details>

---

<a id="doodad-reset"></a>

<div class="api-signature" markdown="1">

```python
# It looks as the game made it again; a placed model goes.
def reset() -> None
```

</div>

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#register"><b>register</b></a>(*paths: str)</code> | <code>None</code> | Registers the game's sounds, models and effects this plugin uses, such as `"Sounds/Effects/GoldCoins"`, `"Models/Characters/Mech/Zeus"` and `"Particles/VFX/Environment/FallingSnow.pkfx"`. |
| <code><a href="#load_sound"><b>load_sound</b></a>(file: str)</code> | <code><a href="#sound-class">Sound</a></code> | Loads a WAV or OGG file of the plugin's folder (at most 32 MB), such as `"music/theme.ogg"`, while the plugin loads (in its module or `on_load`). |
| <code><a href="#load_bundle"><b>load_bundle</b></a>(file: str)</code> | <code><a href="#bundle-class">Bundle</a></code> | Loads a Unity asset bundle of the plugin's folder (at most 256 MB), built for the game's Unity version (2022.3.76f1), while the plugin loads (in its module or `on_load`). |
| <code><a href="#play_sound"><b>play_sound</b></a>(sound: <a href="#sound-class">Sound</a> &#124; str, *, at: tuple[float, float] &#124; None = None, unit: <a href="API-World#unit-class">Unit</a> &#124; int &#124; None = None)</code> | <code>None</code> | Plays a sound everywhere, at a map point, or from a unit. |
| <code><a href="#play_effect"><b>play_effect</b></a>(path: str, x: float &#124; None = None, z: float &#124; None = None, *, unit: <a href="API-World#unit-class">Unit</a> &#124; int &#124; None = None, y: float &#124; None = None, seconds: float = 0.0, scale: float = 1.0)</code> | <code><a href="#effect-class">Effect</a></code> | Plays one of the game's effects at a map point, or on a unit, following it and ending with it. |
| <code><a href="#replace"><b>replace</b></a>(path: str, source: <a href="#sound-class">Sound</a> &#124; str)</code> | <code>None</code> | Puts `source` in place of the game's sound or model at `path`, from the next time the game loads it. |
| <code><a href="#replace_ui_sound"><b>replace_ui_sound</b></a>(name: str, sound: <a href="#sound-class">Sound</a> &#124; str)</code> | <code>None</code> | Plays `sound` in place of a UI sound, by its name in [sfx.names](API-Sounds#names). |
| <code><a href="#restore"><b>restore</b></a>(path: str)</code> | <code>None</code> | Gives the game its own asset at `path` back; a path the plugin did not replace is ignored. |
| <code><a href="#restore_ui_sound"><b>restore_ui_sound</b></a>(name: str)</code> | <code>None</code> | Gives the game its own UI sound `name` back. |
| <code><a href="#changed"><b>changed</b></a>()</code> | <code>list[str]</code> | What this plugin changed: replaced paths, doodads, effects, the map and the lighting. |
| <code><a href="#loaded"><b>loaded</b></a>()</code> | <code>list[str]</code> | The paths of the sounds and models the game has loaded since it started, sorted: the paths to replace. |
| <code><a href="#add_music"><b>add_music</b></a>(sound: <a href="#sound-class">Sound</a>)</code> | <code>None</code> | Adds `sound` to the music of each game, after the game's own tracks. |
| <code><a href="#remove_music"><b>remove_music</b></a>(sound: <a href="#sound-class">Sound</a>)</code> | <code>None</code> | Takes `sound` out of the music of the games to come. |
| <code><a href="#play_music"><b>play_music</b></a>(sound: <a href="#sound-class">Sound</a>)</code> | <code>None</code> | Plays `sound` as the music now, until the game changes its music; it must be ready. |
| <code><a href="#stop_music"><b>stop_music</b></a>()</code> | <code>None</code> | Stops the music playing. |
| <code><a href="#doodads"><b>doodads</b></a>(*, near: tuple[float, float] &#124; None = None, radius: float &#124; None = None)</code> | <code>list[<a href="#doodad-class">Doodad</a>]</code> | The map's decorations now, the placed models among them; empty while no map is loaded. |
| <code><a href="#doodad"><b>doodad</b></a>(path: str)</code> | <code><a href="#doodad-class">Doodad</a></code> | The map's doodad at `path`; `KeyError` when the map has none there. |
| <code><a href="#place"><b>place</b></a>(model: str, x: float, z: float, *, y: float &#124; None = None, turn: float = 0.0, scale: float = 1.0)</code> | <code><a href="#doodad-class">Doodad</a></code> | Places a model at map point <code>(x,&nbsp;z)</code>, and returns it. |
| <code><a href="#swap_effect"><b>swap_effect</b></a>(path: str, to: str)</code> | <code>None</code> | Shows the game's effect `to` wherever the game starts the effect `path`, from then on. |
| <code><a href="#restore_effect"><b>restore_effect</b></a>(path: str)</code> | <code>None</code> | The game shows its own effect at `path` again. |
| <code><a href="#replace_map"><b>replace_map</b></a>(model: str)</code> | <code>None</code> | Shows `model` in place of the map's ground and decorations, on every map load: a model of the game, or a model or scene (a name ending `.unity`) of a [Bundle](API-Game-assets#bundle-class). |
| <code><a href="#restore_map"><b>restore_map</b></a>()</code> | <code>None</code> | The game's own map again. |
| <code><a href="#set_lighting"><b>set_lighting</b></a>(theme: str &#124; None = None, *, lock: bool = False, color: tuple[float, float, float] &#124; None = None, intensity: float &#124; None = None, ambient: tuple[float, float, float] &#124; None = None)</code> | <code>None</code> | Sets the map's lighting. |
| <code><a href="#reset_lighting"><b>reset_lighting</b></a>()</code> | <code>None</code> | The game's own lighting again. |

<a id="register"></a>

<div class="api-signature" markdown="1">

```python
# Registers the game's sounds, models and effects this plugin uses, such as
# "Sounds/Effects/GoldCoins", "Models/Characters/Mech/Zeus" and
# "Particles/VFX/Environment/FallingSnow.pkfx".
def register(*paths: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

It works while the plugin loads (in its module or `on_load`). The game loads every registered
asset ahead under a popup that reads "Loading ProLeak": at the game's start before its login,
and when the plugin is turned on or reloaded from the Mods page. A game's
loading screen also waits until they have all loaded, so their first use costs nothing. A call
naming a game path the plugin did not register raises `ValueError`; the map's doodads, the
plugin's own sounds and bundle models need no registering. A mode registers the assets only it
uses with [modes.mode](API-Game-modes#mode)'s `assets`.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>*paths</code> | <code>str</code> | any number | The game paths: sounds, models and effects, such as `"Sounds/Effects/GoldCoins"`. |

```python
from proleak import assets

assets.register("Sounds/Effects/GoldCoins", "Particles/VFX/Environment/FallingSnow.pkfx",
                "Models/Characters/Mech/APS")
```

</details>

---

<a id="load_sound"></a>

<div class="api-signature" markdown="1">

```python
# Loads a WAV or OGG file of the plugin's folder (at most 32 MB), such as
# "music/theme.ogg", while the plugin loads (in its module or on_load).
def load_sound(file: str) -> Sound
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

The sound loads in the background; whatever it is given to do waits for it.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>file</code> | <code>str</code> | required | The file's path in the plugin's folder, such as `"music/theme.ogg"`. |

```python
from proleak import assets

assets.register("Sounds/Music/Menu")
theme = assets.load_sound("music/theme.ogg")
assets.replace("Sounds/Music/Menu", theme)          # the main menu's music
```

</details>

---

<a id="load_bundle"></a>

<div class="api-signature" markdown="1">

```python
# Loads a Unity asset bundle of the plugin's folder (at most 256 MB), built
# for the game's Unity version (2022.3.76f1), while the plugin loads (in its
# module or on_load). It loads in the background.
def load_bundle(file: str) -> Bundle
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>file</code> | <code>str</code> | required | The file's path in the plugin's folder, such as `"art/statues.bundle"`. |

```python
from proleak import assets

robots = assets.load_bundle("art/robots.bundle")
assets.register("Models/Characters/Mech/APS")
assets.replace("Models/Characters/Mech/APS", robots.model("assets/robot.prefab"))
```

</details>

---

<a id="play_sound"></a>

<div class="api-signature" markdown="1">

```python
# Plays a sound everywhere, at a map point, or from a unit.
def play_sound(
    sound: Sound | str,
    *,
    at: tuple[float, float] | None = None,
    unit: Unit | int | None = None,
) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>sound</code> | <code><a href="#sound-class">Sound</a> &#124; str</code> | required | A [Sound](API-Game-assets#sound-class), or a path of the game's sounds such as `"Sounds/Effects/GoldCoins"`. |
| <code>at</code> | <code>tuple[float, float] &#124; None</code> | <code>None</code> | A map point <code>(x,&nbsp;z)</code> to play it at. None: everywhere. |
| <code>unit</code> | <code><a href="API-World#unit-class">Unit</a> &#124; int &#124; None</code> | <code>None</code> | A unit to play it from, as a [Unit](API-World#unit-class) or its id. |

```python
from proleak import assets, on

assets.register("Sounds/Effects/GoldCoins")

@on("unit.died")
def coins(ev):
    if ev.bounty_receiver is not None and ev.bounty_receiver.is_local:
        assets.play_sound("Sounds/Effects/GoldCoins", unit=ev.killer)
```

</details>

---

<a id="play_effect"></a>

<div class="api-signature" markdown="1">

```python
# Plays one of the game's effects at a map point, or on a unit, following it
# and ending with it.
def play_effect(
    path: str,
    x: float | None = None,
    z: float | None = None,
    *,
    unit: Unit | int | None = None,
    y: float | None = None,
    seconds: float = 0.0,
    scale: float = 1.0,
) -> Effect
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | A path of the game's effects, such as `"Particles/VFX/Environment/FallingSnow.pkfx"`. |
| <code>x</code> | <code>float &#124; None</code> | <code>None</code> | The map point's x; give `x` and `z`, or `unit`. |
| <code>z</code> | <code>float &#124; None</code> | <code>None</code> | The map point's z. |
| <code>unit</code> | <code><a href="API-World#unit-class">Unit</a> &#124; int &#124; None</code> | <code>None</code> | A unit to play it on, as a [Unit](API-World#unit-class) or its id. |
| <code>y</code> | <code>float &#124; None</code> | <code>None</code> | The height: above the ground at a map point, above the unit's feet on a unit. None: on the ground. |
| <code>seconds</code> | <code>float</code> | <code>0.0</code> | How long it plays; 0 plays it until [Effect.stop](API-Game-assets#effect-stop) or the end of the game. |
| <code>scale</code> | <code>float</code> | <code>1.0</code> | Its size against its own, above 0 and at most 10. |

```python
from proleak import assets, on

assets.register("Particles/VFX/Environment/FallingSnow.pkfx")

@on("unit.built")
def sparkle(ev):
    if ev.player.is_local:
        assets.play_effect("Particles/VFX/Environment/FallingSnow.pkfx", unit=ev.unit, seconds=3)
```

</details>

---

<a id="replace"></a>

<div class="api-signature" markdown="1">

```python
# Puts source in place of the game's sound or model at path, from the next
# time the game loads it.
def replace(path: str, source: Sound | str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

A path another plugin changed raises `ValueError` with its name.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | The game's sound or model, such as `"Sounds/Music/Menu"` or `"Models/Characters/Mech/APS"`. |
| <code>source</code> | <code><a href="#sound-class">Sound</a> &#124; str</code> | required | A [Sound](API-Game-assets#sound-class), a model of a [Bundle](API-Game-assets#bundle-class), or another path of the game's. |

```python
from proleak import assets

assets.register("Sounds/Units/APS_Attack")
assets.replace("Sounds/Units/APS_Attack", assets.load_sound("pew.wav"))
```

</details>

---

<a id="replace_ui_sound"></a>

<div class="api-signature" markdown="1">

```python
# Plays sound in place of a UI sound, by its name in sfx.names.
def replace_ui_sound(name: str, sound: Sound | str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The UI sound's name, one of [sfx.names](API-Sounds#names), such as `"click"`. |
| <code>sound</code> | <code><a href="#sound-class">Sound</a> &#124; str</code> | required | A [Sound](API-Game-assets#sound-class), or a path of the game's sounds. |

```python
from proleak import assets

assets.replace_ui_sound("click", assets.load_sound("click.wav"))
```

</details>

---

<a id="restore"></a>

<div class="api-signature" markdown="1">

```python
# Gives the game its own asset at path back; a path the plugin did not
# replace is ignored.
def restore(path: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | The path given to [replace](API-Game-assets#replace). |

```python
from proleak import assets, chat

@chat.command("stock-music")
def stock(cmd):
    assets.restore("Sounds/Music/Menu")
```

</details>

---

<a id="restore_ui_sound"></a>

<div class="api-signature" markdown="1">

```python
# Gives the game its own UI sound name back.
def restore_ui_sound(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The UI sound's name, one of [sfx.names](API-Sounds#names), such as `"click"`. |

</details>

---

<a id="changed"></a>

<div class="api-signature" markdown="1">

```python
# What this plugin changed: replaced paths, doodads, effects, the map and
# the lighting.
def changed() -> list[str]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import assets, chat

@chat.command("changes")
def changes(cmd):
    cmd.reply(", ".join(assets.changed()) or "nothing changed")
```

</details>

---

<a id="loaded"></a>

<div class="api-signature" markdown="1">

```python
# The paths of the sounds and models the game has loaded since it started,
# sorted: the paths to replace.
def loaded() -> list[str]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import assets, chat

@chat.command("paths")                  # !paths music
def paths(cmd):
    wanted = cmd.raw.lower()
    for path in assets.loaded():
        if wanted in path.lower():
            cmd.reply(path)
```

</details>

---

<a id="add_music"></a>

<div class="api-signature" markdown="1">

```python
# Adds sound to the music of each game, after the game's own tracks.
def add_music(sound: Sound) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>sound</code> | <code><a href="#sound-class">Sound</a></code> | required | A [Sound](API-Game-assets#sound-class) from [load_sound](API-Game-assets#load_sound). |

```python
from proleak import assets

assets.add_music(assets.load_sound("music/theme.ogg"))
```

</details>

---

<a id="remove_music"></a>

<div class="api-signature" markdown="1">

```python
# Takes sound out of the music of the games to come.
def remove_music(sound: Sound) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>sound</code> | <code><a href="#sound-class">Sound</a></code> | required | A sound given to [add_music](API-Game-assets#add_music). |

</details>

---

<a id="play_music"></a>

<div class="api-signature" markdown="1">

```python
# Plays sound as the music now, until the game changes its music; it must be
# ready.
def play_music(sound: Sound) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>sound</code> | <code><a href="#sound-class">Sound</a></code> | required | A [Sound](API-Game-assets#sound-class) from [load_sound](API-Game-assets#load_sound). Its `state` must be `ready`. |

```python
from proleak import assets, on

theme = assets.load_sound("music/theme.ogg")

@on("wave.started")
def boss(ev):
    if ev.wave == 21 and theme.state == "ready":
        assets.play_music(theme)
```

</details>

---

<a id="stop_music"></a>

<div class="api-signature" markdown="1">

```python
# Stops the music playing.
def stop_music() -> None
```

</div>

---

<a id="doodads"></a>

<div class="api-signature" markdown="1">

```python
# The map's decorations now, the placed models among them; empty while no
# map is loaded.
def doodads(
    *,
    near: tuple[float, float] | None = None,
    radius: float | None = None,
) -> list[Doodad]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

Without `near`, every group and model under the map's doodads is listed (some 2500 on the
Legion TD 2 map), which costs a good part of a handler's time budget: ask for the area
needed, keep a full list rather than asking again, and use [doodad](API-Game-assets#doodad)
for one whose path is known.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>near</code> | <code>tuple[float, float] &#124; None</code> | <code>None</code> | A map point <code>(x,&nbsp;z)</code>; give it with `radius`. None: the whole map. |
| <code>radius</code> | <code>float &#124; None</code> | <code>None</code> | How far from `near` a doodad may stand, on the ground plane. |

```python
from proleak import assets, on

@on("game.started")
def clear(ev):
    for doodad in assets.doodads(near=(40, 60), radius=8):
        if doodad.children == 0:
            doodad.hide()
```

</details>

---

<a id="doodad"></a>

<div class="api-signature" markdown="1">

```python
# The map's doodad at path; KeyError when the map has none there.
def doodad(path: str) -> Doodad
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | The doodad's path under the map's doodads, such as `"Trees/Pine_03"` (siblings of one name are `#2`, `#3`). |

```python
from proleak import assets, on

@on("game.started")
def bigger(ev):
    try:
        assets.doodad("Trees/Pine_03").resize(1.5)
    except KeyError:
        pass                            # a map without it
```

</details>

---

<a id="place"></a>

<div class="api-signature" markdown="1">

```python
# Places a model at map point (x, z), and returns it.
def place(
    model: str,
    x: float,
    z: float,
    *,
    y: float | None = None,
    turn: float = 0.0,
    scale: float = 1.0,
) -> Doodad
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>model</code> | <code>str</code> | required | A doodad's path (copies it), a model of the game such as `"Models/Characters/Mech/APS"`, or a model of a [Bundle](API-Game-assets#bundle-class). |
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |
| <code>y</code> | <code>float &#124; None</code> | <code>None</code> | The height. None: on the ground. |
| <code>turn</code> | <code>float</code> | <code>0.0</code> | The direction it faces, in degrees round the vertical axis. |
| <code>scale</code> | <code>float</code> | <code>1.0</code> | Its size against its own, above 0 and at most 10. |

```python
from proleak import assets, on

assets.register("Models/Characters/Mech/APS")

@on("game.started")
def decorate(ev):
    assets.place("Models/Characters/Mech/APS", 42, 61, turn=90)
    assets.place("Trees/Pine_03", 40, 60)          # a copy of a doodad
```

</details>

---

<a id="swap_effect"></a>

<div class="api-signature" markdown="1">

```python
# Shows the game's effect to wherever the game starts the effect path, from
# then on.
def swap_effect(path: str, to: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | The game's effect to show something else for, such as `"Particles/VFX/Effects/GoldCoins.pkfx"`. |
| <code>to</code> | <code>str</code> | required | The game's effect to show in its place. |

```python
from proleak import assets

coins = "Particles/VFX/Effects/GoldCoins.pkfx"
snow = "Particles/VFX/Environment/FallingSnow.pkfx"
assets.register(coins, snow)
assets.swap_effect(coins, snow)
```

</details>

---

<a id="restore_effect"></a>

<div class="api-signature" markdown="1">

```python
# The game shows its own effect at path again.
def restore_effect(path: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | The path given to [swap_effect](API-Game-assets#swap_effect). |

</details>

---

<a id="replace_map"></a>

<div class="api-signature" markdown="1">

```python
# Shows model in place of the map's ground and decorations, on every map
# load: a model of the game, or a model or scene (a name ending .unity) of a
# Bundle. Lanes, units and placing stay the game's.
def replace_map(model: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>model</code> | <code>str</code> | required | A model of the game, or a model or scene (a name ending `.unity`) of a [Bundle](API-Game-assets#bundle-class). |

```python
from proleak import assets

arena = assets.load_bundle("art/arena.bundle")
assets.replace_map(arena.model("assets/scenes/arena.unity"))
```

</details>

---

<a id="restore_map"></a>

<div class="api-signature" markdown="1">

```python
# The game's own map again.
def restore_map() -> None
```

</div>

---

<a id="set_lighting"></a>

<div class="api-signature" markdown="1">

```python
# Sets the map's lighting. What is left out stays the game's.
def set_lighting(
    theme: str | None = None,
    *,
    lock: bool = False,
    color: tuple[float, float, float] | None = None,
    intensity: float | None = None,
    ambient: tuple[float, float, float] | None = None,
) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>theme</code> | <code>str &#124; None</code> | <code>None</code> | The game's `"day"`, `"night"` or `"fade"`. None: the game's theme. |
| <code>lock</code> | <code>bool</code> | <code>False</code> | True keeps `theme` whatever theme the game asks for (the game turns day and night with its phases). |
| <code>color</code> | <code>tuple[float, float, float] &#124; None</code> | <code>None</code> | The main light's colour, <code>(red,&nbsp;green,&nbsp;blue)</code> from 0 to 1. |
| <code>intensity</code> | <code>float &#124; None</code> | <code>None</code> | The main light's intensity, 0 to 10. |
| <code>ambient</code> | <code>tuple[float, float, float] &#124; None</code> | <code>None</code> | The ambient light's colour, <code>(red,&nbsp;green,&nbsp;blue)</code> from 0 to 1. |

```python
from proleak import assets, on

@on("phase.changed")
def mood(ev):
    if ev.phase == "fight":
        assets.set_lighting("night", lock=True, color=(1.0, 0.6, 0.4), intensity=1.5)
    else:
        assets.reset_lighting()
```

</details>

---

<a id="reset_lighting"></a>

<div class="api-signature" markdown="1">

```python
# The game's own lighting again.
def reset_lighting() -> None
```

</div>

---

[Previous: Errors](API-Errors) | [Next: Game data](API-Game-data)
