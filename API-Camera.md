# Camera

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;camera</code> |

Read the game camera; moving it, and riding a unit in first person, needs the `actions` capability (local games only).

## Classes

| Class | |
|---|---|
| <code><a href="#cameradict-class"><b>CameraDict</b></a></code> | The game camera as [get](API-Camera#get) gives it. |
| <code><a href="#pov-class"><b>Pov</b></a></code> | A unit view from [pov](API-Camera#pov) or [third_person](API-Camera#third_person). |

## Functions

| Returns | Function | |
|---|---|---|
| <code><a href="#cameradict-class">CameraDict</a></code> | <code><a href="#get"><b>get</b></a>()</code> | Where the game camera is and where it looks. |
| <code>None</code> | <code><a href="#set"><b>set</b></a>(x: float &#124; None = None, y: float &#124; None = None, z: float &#124; None = None, yaw: float &#124; None = None, pitch: float &#124; None = None, fov: float &#124; None = None)</code> | Move or turn the camera; omitted values stay as they are. |
| <code>None</code> | <code><a href="#focus_unit"><b>focus_unit</b></a>(unit_id: int)</code> | Center the camera on a unit. |
| <code>None</code> | <code><a href="#reset"><b>reset</b></a>()</code> | Return the camera to the game's default. |
| <code><a href="#pov-class">Pov</a></code> | <code><a href="#pov"><b>pov</b></a>(unit: <a href="API-World#unit-class">Unit</a> &#124; int, offset: tuple[float, float, float] = (0.0, 0.0, 0.0), pitch: float = 0.0, show_unit: bool = False, look: tuple[float, float] &#124; None = None)</code> | Ride `unit` (an id or a [Unit](API-World#unit-class)) in first person; returns a [Pov](API-Camera#pov-class). |
| <code><a href="#pov-class">Pov</a></code> | <code><a href="#third_person"><b>third_person</b></a>(unit: <a href="API-World#unit-class">Unit</a> &#124; int, distance: float = 6.0, yaw: float &#124; None = None, pitch: float = 25.0, show_unit: bool = True, orbit: bool = True)</code> | Follow `unit` from behind and above; returns a [Pov](API-Camera#pov-class). |

## Function documentation

<a id="get"></a>

### get

<pre><b>get</b>() -&gt; <a href="#cameradict-class">CameraDict</a></pre>

Where the game camera is and where it looks.

<a id="set"></a>

### set

<pre><b>set</b>(x: float | None = None, y: float | None = None, z: float | None = None, yaw: float | None = None, pitch: float | None = None, fov: float | None = None) -&gt; None</pre>

Move or turn the camera; omitted values stay as they are.

<a id="focus_unit"></a>

### focus_unit

<pre><b>focus_unit</b>(unit_id: int) -&gt; None</pre>

Center the camera on a unit.

<a id="reset"></a>

### reset

<pre><b>reset</b>() -&gt; None</pre>

Return the camera to the game's default.

<a id="pov"></a>

### pov

<pre><b>pov</b>(unit: <a href="API-World#unit-class">Unit</a> | int, offset: tuple[float, float, float] = (0.0, 0.0, 0.0), pitch: float = 0.0, show_unit: bool = False, look: tuple[float, float] | None = None) -&gt; <a href="#pov-class">Pov</a></pre>

Ride `unit` (an id or a [Unit](API-World#unit-class)) in first person; returns a
[Pov](API-Camera#pov-class).

The camera sits at the unit's head (or the top of its model when it has no head point),
moved by `offset`, three numbers <code>(right,&nbsp;up,&nbsp;forward)</code> in the unit's own frame and in
world units, and looks where the unit faces, `pitch` degrees down. With `show_unit=False`
the unit's model is hidden while the view lasts; its health bar is hidden in any case, and
ground rings lie flat. A placed fighter hidden during a wave is followed through the unit
that fights for it. <code>look=(horizontal,&nbsp;vertical)</code> lets the player look around by dragging
with the middle mouse button, inside those angles in degrees (90 is 45 each way, 0 turns an
axis off, at most 180).

One plugin holds the view at a time: calling again (or calling
[third_person](API-Camera#third_person)) from the same plugin moves the view to the new
unit, from another plugin raises ValueError. The view ends with
[end](API-Camera#pov-end), when its unit leaves the game, or when the plugin unloads,
and the camera goes back to where it was.

<a id="third_person"></a>

### third_person

<pre><b>third_person</b>(unit: <a href="API-World#unit-class">Unit</a> | int, distance: float = 6.0, yaw: float | None = None, pitch: float = 25.0, show_unit: bool = True, orbit: bool = True) -&gt; <a href="#pov-class">Pov</a></pre>

Follow `unit` from behind and above; returns a [Pov](API-Camera#pov-class).

The camera looks at the unit's head (or the top of its model) from `distance` world units
away, facing `yaw` degrees (Unity's convention: 0 looks along +z; `None` starts behind the
unit) and looking `pitch` degrees down. With `orbit=True` the player turns the camera around
the unit by dragging with the middle mouse button and moves it closer or further with the
wheel; read `yaw`, `pitch` and `distance` to keep where they left it. The view is held and
ends as [pov](API-Camera#pov) describes.

<a id="cameradict-class"></a>

## CameraDict class

The game camera as [get](API-Camera#get) gives it.

A plain `dict` with these keys.

| Type | Key | |
|---|---|---|
| <code>float</code> | <code><a href="#cameradict-x"><b>x</b></a></code> | Map x position. |
| <code>float</code> | <code><a href="#cameradict-y"><b>y</b></a></code> | Height. |
| <code>float</code> | <code><a href="#cameradict-z"><b>z</b></a></code> | Map z position. |
| <code>float</code> | <code><a href="#cameradict-yaw"><b>yaw</b></a></code> | The direction it faces, in degrees (Unity's convention: 0 looks along +z). |
| <code>float</code> | <code><a href="#cameradict-pitch"><b>pitch</b></a></code> | Degrees it looks down. |
| <code>float</code> | <code><a href="#cameradict-fov"><b>fov</b></a></code> | Its vertical field of view, in degrees. |

### Key documentation

<a id="cameradict-x"></a>

#### x

<pre><b>x</b>: float</pre>

Map x position.

<a id="cameradict-y"></a>

#### y

<pre><b>y</b>: float</pre>

Height.

<a id="cameradict-z"></a>

#### z

<pre><b>z</b>: float</pre>

Map z position.

<a id="cameradict-yaw"></a>

#### yaw

<pre><b>yaw</b>: float</pre>

The direction it faces, in degrees (Unity's convention: 0 looks along +z).

<a id="cameradict-pitch"></a>

#### pitch

<pre><b>pitch</b>: float</pre>

Degrees it looks down.

<a id="cameradict-fov"></a>

#### fov

<pre><b>fov</b>: float</pre>

Its vertical field of view, in degrees.

<a id="pov-class"></a>

## Pov class

A unit view from [pov](API-Camera#pov) or [third_person](API-Camera#third_person). Setting a property takes effect at the next frame.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#pov-mode"><b>mode</b></a></code> <sub>read-only</sub> | `"first"` or `"third"`. |
| <code>tuple[float, float, float]</code> | <code><a href="#pov-offset"><b>offset</b></a></code> <sub>read-only</sub> | First person: <code>(right,&nbsp;up,&nbsp;forward)</code> from the anchor, in the unit's frame. |
| <code>tuple[float, float] &#124; None</code> | <code><a href="#pov-look"><b>look</b></a></code> <sub>read-only</sub> | First person: <code>(horizontal,&nbsp;vertical)</code> look ranges in degrees, or None when off. |
| <code>float</code> | <code><a href="#pov-pitch"><b>pitch</b></a></code> <sub>read-only</sub> | Degrees the camera looks down (negative: up). |
| <code>float</code> | <code><a href="#pov-distance"><b>distance</b></a></code> <sub>read-only</sub> | Third person: how far the camera is from the unit. |
| <code>float &#124; None</code> | <code><a href="#pov-yaw"><b>yaw</b></a></code> <sub>read-only</sub> | Third person: the direction the camera faces, or `None` until it is first placed. |
| <code>bool</code> | <code><a href="#pov-show_unit"><b>show_unit</b></a></code> <sub>read-only</sub> | Whether the unit's model stays visible. |
| <code>bool</code> | <code><a href="#pov-alive"><b>alive</b></a></code> <sub>read-only</sub> | False once the view has ended. |
| <code>int</code> | <code><a href="#pov-unit"><b>unit</b></a></code> <sub>read-only</sub> | The id of the unit the camera rides now (the wave fighter, during a wave). |
| <code>str</code> | <code><a href="#pov-type"><b>type</b></a></code> <sub>read-only</sub> | The unit type of the unit the view was started on. |
| <code>str</code> | <code><a href="#pov-anchor"><b>anchor</b></a></code> <sub>read-only</sub> | `"head"` or `"top"`: where the view is measured from. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#pov-end"><b>end</b></a>()</code> | End the view and put the camera back; does nothing once it has ended. |

### Property documentation

<a id="pov-mode"></a>

#### mode

<pre><b>mode</b>: str [read-only]</pre>

`"first"` or `"third"`.

<a id="pov-offset"></a>

#### offset

<pre><b>offset</b>: tuple[float, float, float] [read-only]</pre>

First person: <code>(right,&nbsp;up,&nbsp;forward)</code> from the anchor, in the unit's frame.

<a id="pov-look"></a>

#### look

<pre><b>look</b>: tuple[float, float] | None [read-only]</pre>

First person: <code>(horizontal,&nbsp;vertical)</code> look ranges in degrees, or None when off.

<a id="pov-pitch"></a>

#### pitch

<pre><b>pitch</b>: float [read-only]</pre>

Degrees the camera looks down (negative: up).

<a id="pov-distance"></a>

#### distance

<pre><b>distance</b>: float [read-only]</pre>

Third person: how far the camera is from the unit.

<a id="pov-yaw"></a>

#### yaw

<pre><b>yaw</b>: float | None [read-only]</pre>

Third person: the direction the camera faces, or `None` until it is first placed.

<a id="pov-show_unit"></a>

#### show_unit

<pre><b>show_unit</b>: bool [read-only]</pre>

Whether the unit's model stays visible.

<a id="pov-alive"></a>

#### alive

<pre><b>alive</b>: bool [read-only]</pre>

False once the view has ended.

<a id="pov-unit"></a>

#### unit

<pre><b>unit</b>: int [read-only]</pre>

The id of the unit the camera rides now (the wave fighter, during a wave).

<a id="pov-type"></a>

#### type

<pre><b>type</b>: str [read-only]</pre>

The unit type of the unit the view was started on.

<a id="pov-anchor"></a>

#### anchor

<pre><b>anchor</b>: str [read-only]</pre>

`"head"` or `"top"`: where the view is measured from.

### Method documentation

<a id="pov-end"></a>

#### end

<pre><b>end</b>() -&gt; None</pre>

End the view and put the camera back; does nothing once it has ended.

---

[Previous: Background tasks](API-Background-tasks) | [Next: Chat](API-Chat)
