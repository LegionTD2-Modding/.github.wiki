# Game assets

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;assets</code> |

The game's assets as this player hears and sees them: sounds, music, models, the map, effects and lighting.

## Classes

| Class | |
|---|---|
| <code><a href="#sound-class"><b>Sound</b></a></code> | A sound file of the plugin, from [load_sound](API-Game-assets#load_sound). |
| <code><a href="#bundle-class"><b>Bundle</b></a></code> | A Unity asset bundle of the plugin, from [load_bundle](API-Game-assets#load_bundle). |
| <code><a href="#effect-class"><b>Effect</b></a></code> | An effect playing, from [play_effect](API-Game-assets#play_effect). |
| <code><a href="#doodad-class"><b>Doodad</b></a></code> | One decoration of the map (a tree, a rock, a building, a light), or a model a plugin placed. |

## Functions

| Returns | Function | |
|---|---|---|
| <code>None</code> | <code><a href="#register"><b>register</b></a>(*paths: str)</code> | Registers the game's sounds, models and effects this plugin uses, such as `"Sounds/Effects/GoldCoins"`, `"Models/Characters/Mech/Zeus"` and `"Particles/VFX/Environment/FallingSnow.pkfx"`. |
| <code><a href="#sound-class">Sound</a></code> | <code><a href="#load_sound"><b>load_sound</b></a>(file: str)</code> | Loads a WAV or OGG file of the plugin's folder (at most 32 MB), such as `"music/theme.ogg"`, while the plugin loads (in its module or `on_load`). |
| <code><a href="#bundle-class">Bundle</a></code> | <code><a href="#load_bundle"><b>load_bundle</b></a>(file: str)</code> | Loads a Unity asset bundle of the plugin's folder (at most 256 MB), built for the game's Unity version (2022.3.76f1), while the plugin loads (in its module or `on_load`). |
| <code>None</code> | <code><a href="#play_sound"><b>play_sound</b></a>(sound: <a href="#sound-class">Sound</a> &#124; str, *, at: tuple[float, float] &#124; None = None, unit: <a href="API-World#unit-class">Unit</a> &#124; int &#124; None = None)</code> | Plays a sound everywhere, at map point `at` (<code>(x,&nbsp;z)</code>), or from `unit`. |
| <code><a href="#effect-class">Effect</a></code> | <code><a href="#play_effect"><b>play_effect</b></a>(path: str, x: float &#124; None = None, z: float &#124; None = None, *, unit: <a href="API-World#unit-class">Unit</a> &#124; int &#124; None = None, y: float &#124; None = None, seconds: float = 0.0, scale: float = 1.0)</code> | Plays the game's effect at `path` (such as `"Particles/VFX/Environment/FallingSnow.pkfx"`) for `seconds` (0: until stopped). |
| <code>None</code> | <code><a href="#replace"><b>replace</b></a>(path: str, source: <a href="#sound-class">Sound</a> &#124; str)</code> | Puts `source` in place of the game's sound or model at `path`, from the next time the game loads it. |
| <code>None</code> | <code><a href="#replace_ui_sound"><b>replace_ui_sound</b></a>(name: str, sound: <a href="#sound-class">Sound</a> &#124; str)</code> | Plays `sound` in place of a UI sound, by its name in [sfx.names](API-Sounds#names). |
| <code>None</code> | <code><a href="#restore"><b>restore</b></a>(path: str)</code> | Gives the game its own asset at `path` back; a path the plugin did not replace is ignored. |
| <code>None</code> | <code><a href="#restore_ui_sound"><b>restore_ui_sound</b></a>(name: str)</code> | Gives the game its own UI sound `name` back. |
| <code>list[str]</code> | <code><a href="#changed"><b>changed</b></a>()</code> | What this plugin changed: replaced paths, doodads, effects, the map and the lighting. |
| <code>list[str]</code> | <code><a href="#loaded"><b>loaded</b></a>()</code> | The paths of the sounds and models the game has loaded since it started, sorted: the paths to replace. |
| <code>None</code> | <code><a href="#add_music"><b>add_music</b></a>(sound: <a href="#sound-class">Sound</a>)</code> | Adds `sound` to the music of each game, after the game's own tracks. |
| <code>None</code> | <code><a href="#remove_music"><b>remove_music</b></a>(sound: <a href="#sound-class">Sound</a>)</code> | Takes `sound` out of the music of the games to come. |
| <code>None</code> | <code><a href="#play_music"><b>play_music</b></a>(sound: <a href="#sound-class">Sound</a>)</code> | Plays `sound` as the music now, until the game changes its music; it must be ready. |
| <code>None</code> | <code><a href="#stop_music"><b>stop_music</b></a>()</code> | Stops the music playing. |
| <code>list[<a href="#doodad-class">Doodad</a>]</code> | <code><a href="#doodads"><b>doodads</b></a>(*, near: tuple[float, float] &#124; None = None, radius: float &#124; None = None)</code> | The map's decorations now, the placed models among them; empty while no map is loaded. |
| <code><a href="#doodad-class">Doodad</a></code> | <code><a href="#doodad"><b>doodad</b></a>(path: str)</code> | The map's doodad at `path`; `KeyError` when the map has none there. |
| <code><a href="#doodad-class">Doodad</a></code> | <code><a href="#place"><b>place</b></a>(model: str, x: float, z: float, *, y: float &#124; None = None, turn: float = 0.0, scale: float = 1.0)</code> | Places a model at map point <code>(x,&nbsp;z)</code>, and returns it. |
| <code>None</code> | <code><a href="#swap_effect"><b>swap_effect</b></a>(path: str, to: str)</code> | Shows the game's effect `to` wherever the game starts the effect `path`, from then on. |
| <code>None</code> | <code><a href="#restore_effect"><b>restore_effect</b></a>(path: str)</code> | The game shows its own effect at `path` again. |
| <code>None</code> | <code><a href="#replace_map"><b>replace_map</b></a>(model: str)</code> | Shows `model` in place of the map's ground and decorations, on every map load: a model of the game, or a model or scene (a name ending `.unity`) of a [Bundle](API-Game-assets#bundle-class). |
| <code>None</code> | <code><a href="#restore_map"><b>restore_map</b></a>()</code> | The game's own map again. |
| <code>None</code> | <code><a href="#set_lighting"><b>set_lighting</b></a>(theme: str &#124; None = None, *, lock: bool = False, color: tuple[float, float, float] &#124; None = None, intensity: float &#124; None = None, ambient: tuple[float, float, float] &#124; None = None)</code> | Sets the map's lighting. |
| <code>None</code> | <code><a href="#reset_lighting"><b>reset_lighting</b></a>()</code> | The game's own lighting again. |

## Detailed description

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

## Function documentation

<a id="register"></a>

### register

<pre><b>register</b>(*paths: str) -&gt; None</pre>

Registers the game's sounds, models and effects this plugin uses, such as
`"Sounds/Effects/GoldCoins"`, `"Models/Characters/Mech/Zeus"` and
`"Particles/VFX/Environment/FallingSnow.pkfx"`.

It works while the plugin loads (in its module or `on_load`). The game loads every registered
asset ahead, in the background, once it has started, so its first use costs nothing. A call
naming a game path the plugin did not register raises `ValueError`; the map's doodads, the
plugin's own sounds and bundle models need no registering. A mode registers the assets only it
uses with [modes.mode](API-Game-modes#mode)'s `assets`.

<a id="load_sound"></a>

### load_sound

<pre><b>load_sound</b>(file: str) -&gt; <a href="#sound-class">Sound</a></pre>

Loads a WAV or OGG file of the plugin's folder (at most 32 MB), such as `"music/theme.ogg"`,
while the plugin loads (in its module or `on_load`).

The sound loads in the background; whatever it is given to do waits for it.

<a id="load_bundle"></a>

### load_bundle

<pre><b>load_bundle</b>(file: str) -&gt; <a href="#bundle-class">Bundle</a></pre>

Loads a Unity asset bundle of the plugin's folder (at most 256 MB), built for the game's Unity
version (2022.3.76f1), while the plugin loads (in its module or `on_load`). It loads in the
background.

<a id="play_sound"></a>

### play_sound

<pre><b>play_sound</b>(sound: <a href="#sound-class">Sound</a> | str, *, at: tuple[float, float] | None = None, unit: <a href="API-World#unit-class">Unit</a> | int | None = None) -&gt; None</pre>

Plays a sound everywhere, at map point `at` (<code>(x,&nbsp;z)</code>), or from `unit`.

`sound` is a [Sound](API-Game-assets#sound-class) or a path of the game's sounds, such as
`"Sounds/Effects/GoldCoins"`.

<a id="play_effect"></a>

### play_effect

<pre><b>play_effect</b>(path: str, x: float | None = None, z: float | None = None, *, unit: <a href="API-World#unit-class">Unit</a> | int | None = None, y: float | None = None, seconds: float = 0.0, scale: float = 1.0) -&gt; <a href="#effect-class">Effect</a></pre>

Plays the game's effect at `path` (such as `"Particles/VFX/Environment/FallingSnow.pkfx"`)
for `seconds` (0: until stopped).

It plays at map point <code>(x,&nbsp;z)</code>, on the ground or at height `y`; or on `unit`, following it (at
height `y` above its feet) and ending with it.

<a id="replace"></a>

### replace

<pre><b>replace</b>(path: str, source: <a href="#sound-class">Sound</a> | str) -&gt; None</pre>

Puts `source` in place of the game's sound or model at `path`, from the next time the game loads it.

`path` is a path of the game's assets, such as `"Sounds/Music/Menu"` or
`"Models/Characters/Mech/APS"`. `source` is a [Sound](API-Game-assets#sound-class), a model of a
[Bundle](API-Game-assets#bundle-class), or another path of the game's. A path another plugin
changed raises `ValueError` with its name.

<a id="replace_ui_sound"></a>

### replace_ui_sound

<pre><b>replace_ui_sound</b>(name: str, sound: <a href="#sound-class">Sound</a> | str) -&gt; None</pre>

Plays `sound` in place of a UI sound, by its name in [sfx.names](API-Sounds#names).

<a id="restore"></a>

### restore

<pre><b>restore</b>(path: str) -&gt; None</pre>

Gives the game its own asset at `path` back; a path the plugin did not replace is ignored.

<a id="restore_ui_sound"></a>

### restore_ui_sound

<pre><b>restore_ui_sound</b>(name: str) -&gt; None</pre>

Gives the game its own UI sound `name` back.

<a id="changed"></a>

### changed

<pre><b>changed</b>() -&gt; list[str]</pre>

What this plugin changed: replaced paths, doodads, effects, the map and the lighting.

<a id="loaded"></a>

### loaded

<pre><b>loaded</b>() -&gt; list[str]</pre>

The paths of the sounds and models the game has loaded since it started, sorted: the paths to replace.

<a id="add_music"></a>

### add_music

<pre><b>add_music</b>(sound: <a href="#sound-class">Sound</a>) -&gt; None</pre>

Adds `sound` to the music of each game, after the game's own tracks.

<a id="remove_music"></a>

### remove_music

<pre><b>remove_music</b>(sound: <a href="#sound-class">Sound</a>) -&gt; None</pre>

Takes `sound` out of the music of the games to come.

<a id="play_music"></a>

### play_music

<pre><b>play_music</b>(sound: <a href="#sound-class">Sound</a>) -&gt; None</pre>

Plays `sound` as the music now, until the game changes its music; it must be ready.

<a id="stop_music"></a>

### stop_music

<pre><b>stop_music</b>() -&gt; None</pre>

Stops the music playing.

<a id="doodads"></a>

### doodads

<pre><b>doodads</b>(*, near: tuple[float, float] | None = None, radius: float | None = None) -&gt; list[<a href="#doodad-class">Doodad</a>]</pre>

The map's decorations now, the placed models among them; empty while no map is loaded.

With <code>near=(x,&nbsp;z)</code> and `radius`, only those standing within `radius` of that map point (on
the ground plane) are listed. Without them, every group and model under the map's doodads is
listed (some 2500 on the Legion TD 2 map), which costs a good part of a handler's time budget:
ask for the area needed, keep a full list rather than asking again, and use
[doodad](API-Game-assets#doodad) for one whose path is known.

<a id="doodad"></a>

### doodad

<pre><b>doodad</b>(path: str) -&gt; <a href="#doodad-class">Doodad</a></pre>

The map's doodad at `path`; `KeyError` when the map has none there.

<a id="place"></a>

### place

<pre><b>place</b>(model: str, x: float, z: float, *, y: float | None = None, turn: float = 0.0, scale: float = 1.0) -&gt; <a href="#doodad-class">Doodad</a></pre>

Places a model at map point <code>(x,&nbsp;z)</code>, and returns it.

`model` is a doodad of the map (its path), a model of the game (such as
`"Models/Doodads/CrystalCoast/Lightshafts_Day"` or `"Models/Characters/Mech/APS"`), or a model
of a [Bundle](API-Game-assets#bundle-class).

<a id="swap_effect"></a>

### swap_effect

<pre><b>swap_effect</b>(path: str, to: str) -&gt; None</pre>

Shows the game's effect `to` wherever the game starts the effect `path`, from then on.

<a id="restore_effect"></a>

### restore_effect

<pre><b>restore_effect</b>(path: str) -&gt; None</pre>

The game shows its own effect at `path` again.

<a id="replace_map"></a>

### replace_map

<pre><b>replace_map</b>(model: str) -&gt; None</pre>

Shows `model` in place of the map's ground and decorations, on every map load: a model of
the game, or a model or scene (a name ending `.unity`) of a [Bundle](API-Game-assets#bundle-class).
Lanes, units and placing stay the game's.

<a id="restore_map"></a>

### restore_map

<pre><b>restore_map</b>() -&gt; None</pre>

The game's own map again.

<a id="set_lighting"></a>

### set_lighting

<pre><b>set_lighting</b>(theme: str | None = None, *, lock: bool = False, color: tuple[float, float, float] | None = None, intensity: float | None = None, ambient: tuple[float, float, float] | None = None) -&gt; None</pre>

Sets the map's lighting.

`theme` is the game's `"day"`, `"night"` or `"fade"`; with `lock=True` it stays whatever theme
the game asks for (the game turns day and night with its phases). `color` and `ambient` are
<code>(red,&nbsp;green,&nbsp;blue)</code> from 0 to 1 for the main light and the ambient light, and `intensity`
the main light's, 0 to 10. What is left out stays the game's.

<a id="reset_lighting"></a>

### reset_lighting

<pre><b>reset_lighting</b>() -&gt; None</pre>

The game's own lighting again.

<a id="sound-class"></a>

## Sound class

A sound file of the plugin, from [load_sound](API-Game-assets#load_sound).

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#sound-file"><b>file</b></a></code> | The file's path in the plugin folder. |
| <code>str</code> | <code><a href="#sound-path"><b>path</b></a></code> <sub>read-only</sub> | Where the game finds the sound once ready: any call that takes a sound path takes it. |
| <code>str</code> | <code><a href="#sound-state"><b>state</b></a></code> <sub>read-only</sub> | `"loading"`, `"ready"`, or <code>"failed:&nbsp;"</code> and the reason. |

### Property documentation

<a id="sound-file"></a>

#### file

<pre><b>file</b>: str</pre>

The file's path in the plugin folder.

<a id="sound-path"></a>

#### path

<pre><b>path</b>: str [read-only]</pre>

Where the game finds the sound once ready: any call that takes a sound path takes it.

<a id="sound-state"></a>

#### state

<pre><b>state</b>: str [read-only]</pre>

`"loading"`, `"ready"`, or <code>"failed:&nbsp;"</code> and the reason. A sound loads in the background.

<a id="bundle-class"></a>

## Bundle class

A Unity asset bundle of the plugin, from [load_bundle](API-Game-assets#load_bundle).

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#bundle-file"><b>file</b></a></code> | The file's path in the plugin folder. |
| <code>str</code> | <code><a href="#bundle-state"><b>state</b></a></code> <sub>read-only</sub> | `"loading"`, `"ready"`, or <code>"failed:&nbsp;"</code> and the reason. |

| Returns | Method | |
|---|---|---|
| <code>list[str]</code> | <code><a href="#bundle-names"><b>names</b></a>()</code> | The assets and scenes the bundle holds, such as `"assets/models/tower.prefab"` and `"assets/scenes/arena.unity"`; empty while it loads. |
| <code>str</code> | <code><a href="#bundle-model"><b>model</b></a>(name: str)</code> | The path of the bundle's model `name` (one of [names](API-Game-assets#bundle-names)), for [place](API-Game-assets#place), [replace](API-Game-assets#replace) and [replace_map](API-Game-assets#replace_map). |

### Property documentation

<a id="bundle-file"></a>

#### file

<pre><b>file</b>: str</pre>

The file's path in the plugin folder.

<a id="bundle-state"></a>

#### state

<pre><b>state</b>: str [read-only]</pre>

`"loading"`, `"ready"`, or <code>"failed:&nbsp;"</code> and the reason.

### Method documentation

<a id="bundle-names"></a>

#### names

<pre><b>names</b>() -&gt; list[str]</pre>

The assets and scenes the bundle holds, such as `"assets/models/tower.prefab"` and
`"assets/scenes/arena.unity"`; empty while it loads.

<a id="bundle-model"></a>

#### model

<pre><b>model</b>(name: str) -&gt; str</pre>

The path of the bundle's model `name` (one of [names](API-Game-assets#bundle-names)), for
[place](API-Game-assets#place), [replace](API-Game-assets#replace) and [replace_map](API-Game-assets#replace_map).

<a id="effect-class"></a>

## Effect class

An effect playing, from [play_effect](API-Game-assets#play_effect).

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#effect-path"><b>path</b></a></code> | The effect's path. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#effect-stop"><b>stop</b></a>()</code> | Ends the effect. |

### Property documentation

<a id="effect-path"></a>

#### path

<pre><b>path</b>: str</pre>

The effect's path.

### Method documentation

<a id="effect-stop"></a>

#### stop

<pre><b>stop</b>() -&gt; None</pre>

Ends the effect.

<a id="doodad-class"></a>

## Doodad class

One decoration of the map (a tree, a rock, a building, a light), or a model a plugin placed.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#doodad-path"><b>path</b></a></code> | Where it sits under the map's doodads, such as `"Trees/Pine_03"`; a placed model's id. |
| <code>float</code> | <code><a href="#doodad-x"><b>x</b></a></code> | Map x. |
| <code>float</code> | <code><a href="#doodad-y"><b>y</b></a></code> | Height. |
| <code>float</code> | <code><a href="#doodad-z"><b>z</b></a></code> | Map z. |
| <code>float</code> | <code><a href="#doodad-turn"><b>turn</b></a></code> | Its turn in degrees. |
| <code>float</code> | <code><a href="#doodad-scale"><b>scale</b></a></code> | Its size against its own. |
| <code>bool</code> | <code><a href="#doodad-visible"><b>visible</b></a></code> | Whether it shows. |
| <code>str</code> | <code><a href="#doodad-effect"><b>effect</b></a></code> | The effect it shows; empty for none. |
| <code>int</code> | <code><a href="#doodad-children"><b>children</b></a></code> | How many doodads sit directly under it: a group such as `"DoodadsV1/_ROCKS"` holds others (hiding it hides them all); 0 for a single model. |
| <code>str &#124; None</code> | <code><a href="#doodad-like"><b>like</b></a></code> | For a placed model: the model it shows. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#doodad-hide"><b>hide</b></a>()</code> | It no longer shows. |
| <code>None</code> | <code><a href="#doodad-show"><b>show</b></a>()</code> | It shows again. |
| <code>None</code> | <code><a href="#doodad-move"><b>move</b></a>(x: float, z: float, y: float &#124; None = None)</code> | It stands at map point <code>(x,&nbsp;z)</code>, on the ground or at height `y`. |
| <code>None</code> | <code><a href="#doodad-turn_to"><b>turn_to</b></a>(degrees: float)</code> | It faces `degrees` round the vertical axis. |
| <code>None</code> | <code><a href="#doodad-resize"><b>resize</b></a>(scale: float)</code> | Its size against its own, above 0 and at most 10. |
| <code>None</code> | <code><a href="#doodad-show_effect"><b>show_effect</b></a>(path: str)</code> | Its effects show the game's effect at `path` (an empty path shows none). |
| <code>None</code> | <code><a href="#doodad-reset"><b>reset</b></a>()</code> | It looks as the game made it again; a placed model goes. |

### Detailed description

From [doodads](API-Game-assets#doodads) and [place](API-Game-assets#place). Changing a doodad
holds it for this plugin until [reset](API-Game-assets#doodad-reset), or until the player
leaves the game the change was made in.

### Property documentation

<a id="doodad-path"></a>

#### path

<pre><b>path</b>: str</pre>

Where it sits under the map's doodads, such as `"Trees/Pine_03"`; a placed model's id.

<a id="doodad-x"></a>

#### x

<pre><b>x</b>: float</pre>

Map x.

<a id="doodad-y"></a>

#### y

<pre><b>y</b>: float</pre>

Height.

<a id="doodad-z"></a>

#### z

<pre><b>z</b>: float</pre>

Map z.

<a id="doodad-turn"></a>

#### turn

<pre><b>turn</b>: float</pre>

Its turn in degrees.

<a id="doodad-scale"></a>

#### scale

<pre><b>scale</b>: float</pre>

Its size against its own.

<a id="doodad-visible"></a>

#### visible

<pre><b>visible</b>: bool</pre>

Whether it shows.

<a id="doodad-effect"></a>

#### effect

<pre><b>effect</b>: str</pre>

The effect it shows; empty for none.

<a id="doodad-children"></a>

#### children

<pre><b>children</b>: int</pre>

How many doodads sit directly under it: a group such as `"DoodadsV1/_ROCKS"` holds
others (hiding it hides them all); 0 for a single model.

<a id="doodad-like"></a>

#### like

<pre><b>like</b>: str | None</pre>

For a placed model: the model it shows.

### Method documentation

<a id="doodad-hide"></a>

#### hide

<pre><b>hide</b>() -&gt; None</pre>

It no longer shows.

<a id="doodad-show"></a>

#### show

<pre><b>show</b>() -&gt; None</pre>

It shows again.

<a id="doodad-move"></a>

#### move

<pre><b>move</b>(x: float, z: float, y: float | None = None) -&gt; None</pre>

It stands at map point <code>(x,&nbsp;z)</code>, on the ground or at height `y`.

<a id="doodad-turn_to"></a>

#### turn_to

<pre><b>turn_to</b>(degrees: float) -&gt; None</pre>

It faces `degrees` round the vertical axis.

<a id="doodad-resize"></a>

#### resize

<pre><b>resize</b>(scale: float) -&gt; None</pre>

Its size against its own, above 0 and at most 10.

<a id="doodad-show_effect"></a>

#### show_effect

<pre><b>show_effect</b>(path: str) -&gt; None</pre>

Its effects show the game's effect at `path` (an empty path shows none).

<a id="doodad-reset"></a>

#### reset

<pre><b>reset</b>() -&gt; None</pre>

It looks as the game made it again; a placed model goes.

---

[Previous: Errors](API-Errors) | [Next: Game data](API-Game-data)
