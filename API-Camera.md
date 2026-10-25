# Camera

```python
from proleak import camera
```

Read the game camera; moving it, and riding a unit in first person, needs the `actions` capability (local games only).

## Classes

| Class | Description |
|---|---|
| <code><a href="#cameradict-class"><b>CameraDict</b></a></code> | The game camera as [get](API-Camera#get) gives it. |
| <code><a href="#pov-class"><b>Pov</b></a></code> | A unit view from [pov](API-Camera#pov) or [third_person](API-Camera#third_person). |

## Functions

| Returns | Function | Description |
|---|---|---|
| <code><a href="#cameradict-class">CameraDict</a></code> | <code><a href="#get"><b>get</b></a>()</code> | Where the game camera is and where it looks. |
| <code>None</code> | <code><a href="#set"><b>set</b></a>(x: float &#124; None = None, y: float &#124; None = None, z: float &#124; None = None, yaw: float &#124; None = None, pitch: float &#124; None = None, fov: float &#124; None = None)</code> | Move or turn the camera; omitted values stay as they are. |
| <code>None</code> | <code><a href="#focus_unit"><b>focus_unit</b></a>(unit_id: int)</code> | Center the camera on a unit. |
| <code>None</code> | <code><a href="#reset"><b>reset</b></a>()</code> | Return the camera to the game's default. |
| <code><a href="#pov-class">Pov</a></code> | <code><a href="#pov"><b>pov</b></a>(unit: <a href="API-World#unit-class">Unit</a> &#124; int, offset: tuple[float, float, float] = (0.0, 0.0, 0.0), pitch: float = 0.0, show_unit: bool = False, look: tuple[float, float] &#124; None = None)</code> | Ride `unit` in first person; returns a [Pov](API-Camera#pov-class). |
| <code><a href="#pov-class">Pov</a></code> | <code><a href="#third_person"><b>third_person</b></a>(unit: <a href="API-World#unit-class">Unit</a> &#124; int, distance: float = 6.0, yaw: float &#124; None = None, pitch: float = 25.0, show_unit: bool = True, orbit: bool = True)</code> | Follow `unit` from behind and above; returns a [Pov](API-Camera#pov-class). |

## Function documentation

<a id="get"></a>

### `get`

<div class="api-signature" markdown="1">

```python
def get() -> CameraDict
```

</div>

Where the game camera is and where it looks.

<a id="set"></a>

### `set`

<details class="api-signature" markdown="1">
<summary><code><b>set</b>(x, y, z, yaw, pitch, fov) -&gt; None</code></summary>

```python
def set(
    x: float | None = None,
    y: float | None = None,
    z: float | None = None,
    yaw: float | None = None,
    pitch: float | None = None,
    fov: float | None = None,
) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>x</code> | <code>float &#124; None</code> | <code>None</code> | The map x to move to. |
| <code>y</code> | <code>float &#124; None</code> | <code>None</code> | The height to move to. |
| <code>z</code> | <code>float &#124; None</code> | <code>None</code> | The map z to move to. |
| <code>yaw</code> | <code>float &#124; None</code> | <code>None</code> | The direction to face, in degrees (Unity's convention: 0 looks along +z). |
| <code>pitch</code> | <code>float &#124; None</code> | <code>None</code> | How far to look down, in degrees. |
| <code>fov</code> | <code>float &#124; None</code> | <code>None</code> | The vertical field of view, in degrees. |

</details>

Move or turn the camera; omitted values stay as they are.

<a id="focus_unit"></a>

### `focus_unit`

<details class="api-signature" markdown="1">
<summary><code><b>focus_unit</b>(unit_id) -&gt; None</code></summary>

```python
def focus_unit(unit_id: int) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_id</code> | <code>int</code> | required | The unit's id. |

</details>

Center the camera on a unit.

<a id="reset"></a>

### `reset`

<div class="api-signature" markdown="1">

```python
def reset() -> None
```

</div>

Return the camera to the game's default.

<a id="pov"></a>

### `pov`

<details class="api-signature" markdown="1">
<summary><code><b>pov</b>(unit, offset, pitch, show_unit, look) -&gt; Pov</code></summary>

```python
def pov(
    unit: Unit | int,
    offset: tuple[float, float, float] = (0.0, 0.0, 0.0),
    pitch: float = 0.0,
    show_unit: bool = False,
    look: tuple[float, float] | None = None,
) -> Pov
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code><a href="API-World#unit-class">Unit</a> &#124; int</code> | required | The unit, as a [Unit](API-World#unit-class) or its id. |
| <code>offset</code> | <code>tuple[float, float, float]</code> | <code>(0.0, 0.0, 0.0)</code> | Moves the camera from the unit's head, as <code>(right,&nbsp;up,&nbsp;forward)</code> in the unit's own frame and in world units. |
| <code>pitch</code> | <code>float</code> | <code>0.0</code> | How far the camera looks down from where the unit faces, in degrees. |
| <code>show_unit</code> | <code>bool</code> | <code>False</code> | Whether the unit's model stays visible. |
| <code>look</code> | <code>tuple[float, float] &#124; None</code> | <code>None</code> | Lets the player look around within <code>(horizontal,&nbsp;vertical)</code> degrees, at most 180 each (90 is 45 each way, 0 turns an axis off). None: the view stays fixed. |

</details>

Ride `unit` in first person; returns a [Pov](API-Camera#pov-class).

The camera sits at the unit's head (or the top of its model when it has no head point),
moved by `offset`, and looks where the unit faces, `pitch` degrees down. The unit's health
bar is hidden while the view lasts, and ground rings lie flat. A placed fighter hidden during
a wave is followed through the unit that fights for it. With `look`, the player looks around
by dragging with the middle mouse button.

One plugin holds the view at a time: calling again (or calling
[third_person](API-Camera#third_person)) from the same plugin moves the view to the new
unit, from another plugin raises ValueError. The view ends with
[end](API-Camera#pov-end), when its unit leaves the game, or when the plugin unloads,
and the camera goes back to where it was.

<a id="third_person"></a>

### `third_person`

<details class="api-signature" markdown="1">
<summary><code><b>third_person</b>(unit, distance, yaw, pitch, show_unit, orbit) -&gt; Pov</code></summary>

```python
def third_person(
    unit: Unit | int,
    distance: float = 6.0,
    yaw: float | None = None,
    pitch: float = 25.0,
    show_unit: bool = True,
    orbit: bool = True,
) -> Pov
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code><a href="API-World#unit-class">Unit</a> &#124; int</code> | required | The unit, as a [Unit](API-World#unit-class) or its id. |
| <code>distance</code> | <code>float</code> | <code>6.0</code> | How far the camera is from the unit's head, in world units. |
| <code>yaw</code> | <code>float &#124; None</code> | <code>None</code> | The direction the camera faces, in degrees (Unity's convention: 0 looks along +z). None: behind the unit. |
| <code>pitch</code> | <code>float</code> | <code>25.0</code> | How far the camera looks down, in degrees. |
| <code>show_unit</code> | <code>bool</code> | <code>True</code> | Whether the unit's model stays visible. |
| <code>orbit</code> | <code>bool</code> | <code>True</code> | Whether the player can turn the camera around the unit (middle mouse button) and move it closer or further (wheel). |

</details>

Follow `unit` from behind and above; returns a [Pov](API-Camera#pov-class).

The camera looks at the unit's head (or the top of its model). With `orbit`, read the view's
`yaw`, `pitch` and `distance` to keep where the player left it. The view is held and ends as
[pov](API-Camera#pov) describes.

<a id="cameradict-class"></a>

## CameraDict class

The game camera as [get](API-Camera#get) gives it.

A plain `dict` with these keys.

| Type | Key | Description |
|---|---|---|
| <code>float</code> | <code><a href="#cameradict-x"><b>x</b></a></code> | Map x position. |
| <code>float</code> | <code><a href="#cameradict-y"><b>y</b></a></code> | Height. |
| <code>float</code> | <code><a href="#cameradict-z"><b>z</b></a></code> | Map z position. |
| <code>float</code> | <code><a href="#cameradict-yaw"><b>yaw</b></a></code> | The direction it faces, in degrees (Unity's convention: 0 looks along +z). |
| <code>float</code> | <code><a href="#cameradict-pitch"><b>pitch</b></a></code> | Degrees it looks down. |
| <code>float</code> | <code><a href="#cameradict-fov"><b>fov</b></a></code> | Its vertical field of view, in degrees. |

### Key documentation

<a id="cameradict-x"></a>

#### `x`

<div class="api-signature" markdown="1">

```python
x: float
```

</div>

Map x position.

<a id="cameradict-y"></a>

#### `y`

<div class="api-signature" markdown="1">

```python
y: float
```

</div>

Height.

<a id="cameradict-z"></a>

#### `z`

<div class="api-signature" markdown="1">

```python
z: float
```

</div>

Map z position.

<a id="cameradict-yaw"></a>

#### `yaw`

<div class="api-signature" markdown="1">

```python
yaw: float
```

</div>

The direction it faces, in degrees (Unity's convention: 0 looks along +z).

<a id="cameradict-pitch"></a>

#### `pitch`

<div class="api-signature" markdown="1">

```python
pitch: float
```

</div>

Degrees it looks down.

<a id="cameradict-fov"></a>

#### `fov`

<div class="api-signature" markdown="1">

```python
fov: float
```

</div>

Its vertical field of view, in degrees.

<a id="pov-class"></a>

## Pov class

A unit view from [pov](API-Camera#pov) or [third_person](API-Camera#third_person). Setting a property takes effect at the next frame.

| Type | Property | Description |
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

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#pov-end"><b>end</b></a>()</code> | End the view and put the camera back; does nothing once it has ended. |

### Property documentation

<a id="pov-mode"></a>

#### `mode`

<div class="api-signature" markdown="1">

```python
mode: str  # read-only
```

</div>

`"first"` or `"third"`.

<a id="pov-offset"></a>

#### `offset`

<div class="api-signature" markdown="1">

```python
offset: tuple[float, float, float]  # read-only
```

</div>

First person: <code>(right,&nbsp;up,&nbsp;forward)</code> from the anchor, in the unit's frame.

<a id="pov-look"></a>

#### `look`

<div class="api-signature" markdown="1">

```python
look: tuple[float, float] | None  # read-only
```

</div>

First person: <code>(horizontal,&nbsp;vertical)</code> look ranges in degrees, or None when off.

<a id="pov-pitch"></a>

#### `pitch`

<div class="api-signature" markdown="1">

```python
pitch: float  # read-only
```

</div>

Degrees the camera looks down (negative: up).

<a id="pov-distance"></a>

#### `distance`

<div class="api-signature" markdown="1">

```python
distance: float  # read-only
```

</div>

Third person: how far the camera is from the unit.

<a id="pov-yaw"></a>

#### `yaw`

<div class="api-signature" markdown="1">

```python
yaw: float | None  # read-only
```

</div>

Third person: the direction the camera faces, or `None` until it is first placed.

<a id="pov-show_unit"></a>

#### `show_unit`

<div class="api-signature" markdown="1">

```python
show_unit: bool  # read-only
```

</div>

Whether the unit's model stays visible.

<a id="pov-alive"></a>

#### `alive`

<div class="api-signature" markdown="1">

```python
alive: bool  # read-only
```

</div>

False once the view has ended.

<a id="pov-unit"></a>

#### `unit`

<div class="api-signature" markdown="1">

```python
unit: int  # read-only
```

</div>

The id of the unit the camera rides now (the wave fighter, during a wave).

<a id="pov-type"></a>

#### `type`

<div class="api-signature" markdown="1">

```python
type: str  # read-only
```

</div>

The unit type of the unit the view was started on.

<a id="pov-anchor"></a>

#### `anchor`

<div class="api-signature" markdown="1">

```python
anchor: str  # read-only
```

</div>

`"head"` or `"top"`: where the view is measured from.

### Method documentation

<a id="pov-end"></a>

#### `end`

<div class="api-signature" markdown="1">

```python
def end() -> None
```

</div>

End the view and put the camera back; does nothing once it has ended.

---

[Previous: Background tasks](API-Background-tasks) | [Next: Chat](API-Chat)
