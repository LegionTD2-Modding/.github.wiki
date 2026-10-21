# Sounds

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;sfx</code> |

Play sounds on this client only.

## Functions

| Returns | Function | |
|---|---|---|
| <code>list[str]</code> | <code><a href="#names"><b>names</b></a>()</code> | The UI sound names of the player's sound set, sorted; empty until the game has loaded them. |
| <code>None</code> | <code><a href="#play_ui"><b>play_ui</b></a>(name: str)</code> | A UI sound by its name. |
| <code>None</code> | <code><a href="#announce"><b>announce</b></a>(name: str)</code> | A UI sound by its name, on the announcer's channel. |
| <code>None</code> | <code><a href="#play_global"><b>play_global</b></a>(path: str)</code> | A sound file path from the game's sound bank, heard everywhere. |
| <code>None</code> | <code><a href="#play_at"><b>play_at</b></a>(path: str, x: float, z: float)</code> | A sound at map point <code>(x,&nbsp;z)</code>. |
| <code>None</code> | <code><a href="#play_from"><b>play_from</b></a>(path: str, unit: <a href="API-World#unit-class">Unit</a> &#124; int)</code> | A sound coming from `unit` (an id or a [Unit](API-World#unit-class)), following it. |
| <code>None</code> | <code><a href="#what"><b>what</b></a>(unit: <a href="API-World#unit-class">Unit</a> &#124; int)</code> | The line `unit` (an id or a [Unit](API-World#unit-class)) says when the player selects it. |

## Detailed description

UI sounds have names (see [names](API-Sounds#names)): `"goodjob"`, `"round-start"`,
`"reached-king"`, `"click"`. Other game sounds are paths in the game's sound bank, such as
`"Sounds/Music/Menu"`.

## Function documentation

<a id="names"></a>

### names

<pre><b>names</b>() -&gt; list[str]</pre>

The UI sound names of the player's sound set, sorted; empty until the game has loaded them.

<a id="play_ui"></a>

### play_ui

<pre><b>play_ui</b>(name: str) -&gt; None</pre>

A UI sound by its name.

<a id="announce"></a>

### announce

<pre><b>announce</b>(name: str) -&gt; None</pre>

A UI sound by its name, on the announcer's channel.

<a id="play_global"></a>

### play_global

<pre><b>play_global</b>(path: str) -&gt; None</pre>

A sound file path from the game's sound bank, heard everywhere.

<a id="play_at"></a>

### play_at

<pre><b>play_at</b>(path: str, x: float, z: float) -&gt; None</pre>

A sound at map point <code>(x,&nbsp;z)</code>.

<a id="play_from"></a>

### play_from

<pre><b>play_from</b>(path: str, unit: <a href="API-World#unit-class">Unit</a> | int) -&gt; None</pre>

A sound coming from `unit` (an id or a [Unit](API-World#unit-class)), following it.

<a id="what"></a>

### what

<pre><b>what</b>(unit: <a href="API-World#unit-class">Unit</a> | int) -&gt; None</pre>

The line `unit` (an id or a [Unit](API-World#unit-class)) says when the player selects it.

---

[Previous: Server kinds](API-Server-kinds) | [Next: Timers](API-Timers)
