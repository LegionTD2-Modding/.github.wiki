# Cosmetics

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;cosmetics</code> |

What this player hears and sees of the game: music, sounds, the map's decorations and effects.

## Classes

| Class | |
|---|---|
| <code><a href="#sound-class"><b>Sound</b></a></code> | A sound file of the plugin, from [load_sound](API-Cosmetics#load_sound). |
| <code><a href="#doodad-class"><b>Doodad</b></a></code> | One decoration of the map (a tree, a rock, a building, a light), from [doodads](API-Cosmetics#doodads). |

## Functions

| Returns | Function | |
|---|---|---|
| <code><a href="#sound-class">Sound</a></code> | <code><a href="#load_sound"><b>load_sound</b></a>(file: str)</code> | Loads a WAV or OGG file of the plugin's folder (at most 32 MB), such as `"music/theme.ogg"`. |
| <code>None</code> | <code><a href="#replace_sound"><b>replace_sound</b></a>(path: str, sound: <a href="#sound-class">Sound</a>)</code> | Plays `sound` in place of the game's sound at `path`, from the next time the game plays it. |
| <code>None</code> | <code><a href="#replace_ui_sound"><b>replace_ui_sound</b></a>(name: str, sound: <a href="#sound-class">Sound</a>)</code> | Plays `sound` in place of a UI sound, by its name in [sfx.names](API-Sounds#names). |
| <code>None</code> | <code><a href="#restore_sound"><b>restore_sound</b></a>(path: str)</code> | Gives the game its own sound at `path` back; a path the plugin did not replace is ignored. |
| <code>None</code> | <code><a href="#restore_ui_sound"><b>restore_ui_sound</b></a>(name: str)</code> | Gives the game its own UI sound `name` back. |
| <code>list[str]</code> | <code><a href="#replaced"><b>replaced</b></a>()</code> | The sounds this plugin replaced: sound bank paths, and `ui:` with a UI sound's name. |
| <code>list[str]</code> | <code><a href="#heard"><b>heard</b></a>()</code> | The sound bank paths the game has played since it started, sorted: the names to replace. |
| <code>None</code> | <code><a href="#add_music"><b>add_music</b></a>(sound: <a href="#sound-class">Sound</a>)</code> | Adds `sound` to the music of each game, after the game's own tracks. |
| <code>None</code> | <code><a href="#remove_music"><b>remove_music</b></a>(sound: <a href="#sound-class">Sound</a>)</code> | Takes `sound` out of the music of the games to come. |
| <code>None</code> | <code><a href="#play_music"><b>play_music</b></a>(sound: <a href="#sound-class">Sound</a>)</code> | Plays `sound` as the music now, until the game changes its music; it must be ready. |
| <code>None</code> | <code><a href="#stop_music"><b>stop_music</b></a>()</code> | Stops the music playing. |
| <code>list[<a href="#doodad-class">Doodad</a>]</code> | <code><a href="#doodads"><b>doodads</b></a>()</code> | The map's decorations now, the ones plugins added among them; empty while no map is loaded. |
| <code><a href="#doodad-class">Doodad</a></code> | <code><a href="#doodad"><b>doodad</b></a>(path: str)</code> | The map's doodad at `path`; `KeyError` when the map has none there. |
| <code><a href="#doodad-class">Doodad</a></code> | <code><a href="#add_doodad"><b>add_doodad</b></a>(like: str, x: float, z: float, *, y: float &#124; None = None, turn: float = 0.0, scale: float = 1.0)</code> | Adds a copy of a doodad of the map (its path) or of a doodad model of the game (a path in `Models/Doodads/`) at map point <code>(x,&nbsp;z)</code>, and returns it. |
| <code>None</code> | <code><a href="#swap_effect"><b>swap_effect</b></a>(path: str, to: str)</code> | Shows the game's effect `to` wherever the game starts the effect `path`, from then on. |
| <code>None</code> | <code><a href="#restore_effect"><b>restore_effect</b></a>(path: str)</code> | The game shows its own effect at `path` again. |

## Detailed description

A plugin loads WAV or OGG files from its folder and puts them in place of the game's music and
sounds, or adds them to the music of a game. It moves, hides, resizes and adds the map's
decorations (doodads), and swaps the game's effects. The changes reach this player only, so they
work in every game. Units keep their own sounds and effects: they come with the units and skins
the game sells. Everything a plugin changes goes back to the game's own when the plugin unloads.

## Function documentation

<a id="load_sound"></a>

### load_sound

<pre><b>load_sound</b>(file: str) -&gt; <a href="#sound-class">Sound</a></pre>

Loads a WAV or OGG file of the plugin's folder (at most 32 MB), such as `"music/theme.ogg"`.

The sound loads in the background; whatever it is given to do waits for it.

<a id="replace_sound"></a>

### replace_sound

<pre><b>replace_sound</b>(path: str, sound: <a href="#sound-class">Sound</a>) -&gt; None</pre>

Plays `sound` in place of the game's sound at `path`, from the next time the game plays it.

`path` is a path of the game's sound bank, such as `"Sounds/Music/Menu"`, in one of the
folders listed in the [cosmetics guide](Cosmetics#sounds). A path another plugin
replaced, or a unit's sound, raises `ValueError` with the reason.

<a id="replace_ui_sound"></a>

### replace_ui_sound

<pre><b>replace_ui_sound</b>(name: str, sound: <a href="#sound-class">Sound</a>) -&gt; None</pre>

Plays `sound` in place of a UI sound, by its name in [sfx.names](API-Sounds#names).

<a id="restore_sound"></a>

### restore_sound

<pre><b>restore_sound</b>(path: str) -&gt; None</pre>

Gives the game its own sound at `path` back; a path the plugin did not replace is ignored.

<a id="restore_ui_sound"></a>

### restore_ui_sound

<pre><b>restore_ui_sound</b>(name: str) -&gt; None</pre>

Gives the game its own UI sound `name` back.

<a id="replaced"></a>

### replaced

<pre><b>replaced</b>() -&gt; list[str]</pre>

The sounds this plugin replaced: sound bank paths, and `ui:` with a UI sound's name.

<a id="heard"></a>

### heard

<pre><b>heard</b>() -&gt; list[str]</pre>

The sound bank paths the game has played since it started, sorted: the names to replace.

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

<pre><b>doodads</b>() -&gt; list[<a href="#doodad-class">Doodad</a>]</pre>

The map's decorations now, the ones plugins added among them; empty while no map is loaded.

<a id="doodad"></a>

### doodad

<pre><b>doodad</b>(path: str) -&gt; <a href="#doodad-class">Doodad</a></pre>

The map's doodad at `path`; `KeyError` when the map has none there.

<a id="add_doodad"></a>

### add_doodad

<pre><b>add_doodad</b>(like: str, x: float, z: float, *, y: float | None = None, turn: float = 0.0, scale: float = 1.0) -&gt; <a href="#doodad-class">Doodad</a></pre>

Adds a copy of a doodad of the map (its path) or of a doodad model of the game (a path in
`Models/Doodads/`) at map point <code>(x,&nbsp;z)</code>, and returns it.

<a id="swap_effect"></a>

### swap_effect

<pre><b>swap_effect</b>(path: str, to: str) -&gt; None</pre>

Shows the game's effect `to` wherever the game starts the effect `path`, from then on.

Both are effect paths such as `"Particles/VFX/Effects/GoldCoins.pkfx"`, in the folders the
[cosmetics guide](Cosmetics#effects) lists.

<a id="restore_effect"></a>

### restore_effect

<pre><b>restore_effect</b>(path: str) -&gt; None</pre>

The game shows its own effect at `path` again.

<a id="sound-class"></a>

## Sound class

A sound file of the plugin, from [load_sound](API-Cosmetics#load_sound).

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#sound-file"><b>file</b></a></code> | The file's path in the plugin folder. |
| <code>str</code> | <code><a href="#sound-state"><b>state</b></a></code> <sub>read-only</sub> | `"loading"`, `"ready"`, or <code>"failed:&nbsp;"</code> and the reason. |

### Property documentation

<a id="sound-file"></a>

#### file

<pre><b>file</b>: str</pre>

The file's path in the plugin folder.

<a id="sound-state"></a>

#### state

<pre><b>state</b>: str [read-only]</pre>

`"loading"`, `"ready"`, or <code>"failed:&nbsp;"</code> and the reason. A sound loads in the background.

<a id="doodad-class"></a>

## Doodad class

One decoration of the map (a tree, a rock, a building, a light), from [doodads](API-Cosmetics#doodads).

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#doodad-path"><b>path</b></a></code> | Where it sits under the map's doodads, such as `"Trees/Pine_03"`; an added one's id. |
| <code>float</code> | <code><a href="#doodad-x"><b>x</b></a></code> | Map x. |
| <code>float</code> | <code><a href="#doodad-y"><b>y</b></a></code> | Height. |
| <code>float</code> | <code><a href="#doodad-z"><b>z</b></a></code> | Map z. |
| <code>float</code> | <code><a href="#doodad-turn"><b>turn</b></a></code> | Its turn in degrees. |
| <code>float</code> | <code><a href="#doodad-scale"><b>scale</b></a></code> | Its size against its own. |
| <code>bool</code> | <code><a href="#doodad-visible"><b>visible</b></a></code> | Whether it shows. |
| <code>str</code> | <code><a href="#doodad-effect"><b>effect</b></a></code> | The effect it shows, such as `"Particles/VFX/Environment/FallingSnow.pkfx"`; empty for none. |
| <code>str &#124; None</code> | <code><a href="#doodad-like"><b>like</b></a></code> | For a doodad a plugin added: the doodad or model it copies. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#doodad-hide"><b>hide</b></a>()</code> | It no longer shows. |
| <code>None</code> | <code><a href="#doodad-show"><b>show</b></a>()</code> | It shows again. |
| <code>None</code> | <code><a href="#doodad-move"><b>move</b></a>(x: float, z: float, y: float &#124; None = None)</code> | It stands at map point <code>(x,&nbsp;z)</code>, on the ground or at height `y`. |
| <code>None</code> | <code><a href="#doodad-turn_to"><b>turn_to</b></a>(degrees: float)</code> | It faces `degrees` round the vertical axis. |
| <code>None</code> | <code><a href="#doodad-resize"><b>resize</b></a>(scale: float)</code> | Its size against its own, above 0 and at most 10. |
| <code>None</code> | <code><a href="#doodad-show_effect"><b>show_effect</b></a>(path: str)</code> | Its effects show the game's effect at `path` (an empty path shows none). |
| <code>None</code> | <code><a href="#doodad-reset"><b>reset</b></a>()</code> | It looks as the game made it again; a doodad the plugin added goes. |

### Detailed description

Changing it holds it for this plugin until [reset](API-Cosmetics#doodad-reset); the change
stays for every map that has the doodad, each time the map loads.

### Property documentation

<a id="doodad-path"></a>

#### path

<pre><b>path</b>: str</pre>

Where it sits under the map's doodads, such as `"Trees/Pine_03"`; an added one's id.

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

The effect it shows, such as `"Particles/VFX/Environment/FallingSnow.pkfx"`; empty for none.

<a id="doodad-like"></a>

#### like

<pre><b>like</b>: str | None</pre>

For a doodad a plugin added: the doodad or model it copies.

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

It looks as the game made it again; a doodad the plugin added goes.

---

[Previous: Chat](API-Chat) | [Next: Errors](API-Errors)
