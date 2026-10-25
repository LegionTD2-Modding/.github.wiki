# Camera

```python
from proleak import camera
```

Read the game camera; moving it, and riding a unit in first person, needs the `actions` capability (local games only).

[Classes](#classes) | [Functions](#functions)

## Classes

| Class | Description |
|---|---|
| <code><a href="#cameradict-class"><b>CameraDict</b></a></code> | The game camera as [get](API-Camera#get) gives it. |
| <code><a href="#pov-class"><b>Pov</b></a></code> | A unit view from [pov](API-Camera#pov) or [third_person](API-Camera#third_person). |

<a id="cameradict-class"></a>

<div class="api-signature" markdown="1">

```python
# The game camera as get gives it.
class CameraDict(TypedDict)
```

</div>

A plain `dict` with these keys.

| Key | Type | Description |
|---|---|---|
| <a id="cameradict-x"></a><code><b>x</b></code> | <code>float</code> | Map x position. |
| <a id="cameradict-y"></a><code><b>y</b></code> | <code>float</code> | Height. |
| <a id="cameradict-z"></a><code><b>z</b></code> | <code>float</code> | Map z position. |
| <a id="cameradict-yaw"></a><code><b>yaw</b></code> | <code>float</code> | The direction it faces, in degrees (Unity's convention: 0 looks along +z). |
| <a id="cameradict-pitch"></a><code><b>pitch</b></code> | <code>float</code> | Degrees it looks down. |
| <a id="cameradict-fov"></a><code><b>fov</b></code> | <code>float</code> | Its vertical field of view, in degrees. |

<a id="pov-class"></a>

<div class="api-signature" markdown="1">

```python
# A unit view from pov or third_person. Setting a property takes effect at
# the next frame.
class Pov
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import camera, ui

def from_afar(unit):
    view = camera.third_person(unit)
    view.distance = 12                  # from the next frame
    view.show_unit = False

ui.unit_menu.add("Follow from afar", from_afar)
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="pov-mode"></a><code><b>mode</b></code> <sub>read-only</sub> | <code>str</code> | `"first"` or `"third"`. |
| <a id="pov-offset"></a><code><b>offset</b></code> <sub>read-only</sub> | <code>tuple[float, float, float]</code> | First person: <code>(right,&nbsp;up,&nbsp;forward)</code> from the anchor, in the unit's frame. |
| <a id="pov-look"></a><code><b>look</b></code> <sub>read-only</sub> | <code>tuple[float, float] &#124; None</code> | First person: <code>(horizontal,&nbsp;vertical)</code> look ranges in degrees, or None when off. |
| <a id="pov-pitch"></a><code><b>pitch</b></code> <sub>read-only</sub> | <code>float</code> | Degrees the camera looks down (negative: up). |
| <a id="pov-distance"></a><code><b>distance</b></code> <sub>read-only</sub> | <code>float</code> | Third person: how far the camera is from the unit. |
| <a id="pov-yaw"></a><code><b>yaw</b></code> <sub>read-only</sub> | <code>float &#124; None</code> | Third person: the direction the camera faces, or `None` until it is first placed. |
| <a id="pov-show_unit"></a><code><b>show_unit</b></code> <sub>read-only</sub> | <code>bool</code> | Whether the unit's model stays visible. |
| <a id="pov-alive"></a><code><b>alive</b></code> <sub>read-only</sub> | <code>bool</code> | False once the view has ended. |
| <a id="pov-unit"></a><code><b>unit</b></code> <sub>read-only</sub> | <code>int</code> | The id of the unit the camera rides now (the wave fighter, during a wave). |
| <a id="pov-type"></a><code><b>type</b></code> <sub>read-only</sub> | <code>str</code> | The unit type of the unit the view was started on. |
| <a id="pov-anchor"></a><code><b>anchor</b></code> <sub>read-only</sub> | <code>str</code> | `"head"` or `"top"`: where the view is measured from. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#pov-end"><b>end</b></a>()</code> | <code>None</code> | End the view and put the camera back; does nothing once it has ended. |

<a id="pov-end"></a>

<div class="api-signature" markdown="1">

```python
# End the view and put the camera back; does nothing once it has ended.
def end() -> None
```

</div>

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#get"><b>get</b></a>()</code> | <code><a href="#cameradict-class">CameraDict</a></code> | Where the game camera is and where it looks. |
| <code><a href="#set"><b>set</b></a>(x: float &#124; None = None, y: float &#124; None = None, z: float &#124; None = None, yaw: float &#124; None = None, pitch: float &#124; None = None, fov: float &#124; None = None)</code> | <code>None</code> | Move or turn the camera; omitted values stay as they are. |
| <code><a href="#focus_unit"><b>focus_unit</b></a>(unit_id: int)</code> | <code>None</code> | Center the camera on a unit. |
| <code><a href="#reset"><b>reset</b></a>()</code> | <code>None</code> | Return the camera to the game's default. |
| <code><a href="#pov"><b>pov</b></a>(unit: <a href="API-World#unit-class">Unit</a> &#124; int, offset: tuple[float, float, float] = (0.0, 0.0, 0.0), pitch: float = 0.0, show_unit: bool = False, look: tuple[float, float] &#124; None = None)</code> | <code><a href="#pov-class">Pov</a></code> | Ride `unit` in first person; returns a [Pov](API-Camera#pov-class). |
| <code><a href="#third_person"><b>third_person</b></a>(unit: <a href="API-World#unit-class">Unit</a> &#124; int, distance: float = 6.0, yaw: float &#124; None = None, pitch: float = 25.0, show_unit: bool = True, orbit: bool = True)</code> | <code><a href="#pov-class">Pov</a></code> | Follow `unit` from behind and above; returns a [Pov](API-Camera#pov-class). |

<a id="get"></a>

<div class="api-signature" markdown="1">

```python
# Where the game camera is and where it looks.
def get() -> CameraDict
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import camera, chat

@chat.command("where")
def where(cmd):
    view = camera.get()
    cmd.reply(f"x {view['x']:.0f}, z {view['z']:.0f}, height {view['y']:.0f}")
```

</details>

---

<a id="set"></a>

<div class="api-signature" markdown="1">

```python
# Move or turn the camera; omitted values stay as they are.
def set(
    x: float | None = None,
    y: float | None = None,
    z: float | None = None,
    yaw: float | None = None,
    pitch: float | None = None,
    fov: float | None = None,
) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>x</code> | <code>float &#124; None</code> | <code>None</code> | The map x to move to. |
| <code>y</code> | <code>float &#124; None</code> | <code>None</code> | The height to move to. |
| <code>z</code> | <code>float &#124; None</code> | <code>None</code> | The map z to move to. |
| <code>yaw</code> | <code>float &#124; None</code> | <code>None</code> | The direction to face, in degrees (Unity's convention: 0 looks along +z). |
| <code>pitch</code> | <code>float &#124; None</code> | <code>None</code> | How far to look down, in degrees. |
| <code>fov</code> | <code>float &#124; None</code> | <code>None</code> | The vertical field of view, in degrees. |

```python
from proleak import camera, input

@input.key("F7")
def top_down(ev):
    camera.set(pitch=90, fov=40)
```

</details>

---

<a id="focus_unit"></a>

<div class="api-signature" markdown="1">

```python
# Center the camera on a unit.
def focus_unit(unit_id: int) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_id</code> | <code>int</code> | required | The unit's id. |

```python
from proleak import camera, on

@on("king.died")
def look(ev):
    camera.focus_unit(ev.king)
```

</details>

---

<a id="reset"></a>

<div class="api-signature" markdown="1">

```python
# Return the camera to the game's default.
def reset() -> None
```

</div>

---

<a id="pov"></a>

<div class="api-signature" markdown="1">

```python
# Ride unit in first person; returns a Pov.
def pov(
    unit: Unit | int,
    offset: tuple[float, float, float] = (0.0, 0.0, 0.0),
    pitch: float = 0.0,
    show_unit: bool = False,
    look: tuple[float, float] | None = None,
) -> Pov
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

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

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code><a href="API-World#unit-class">Unit</a> &#124; int</code> | required | The unit, as a [Unit](API-World#unit-class) or its id. |
| <code>offset</code> | <code>tuple[float, float, float]</code> | <code>(0.0, 0.0, 0.0)</code> | Moves the camera from the unit's head, as <code>(right,&nbsp;up,&nbsp;forward)</code> in the unit's own frame and in world units. |
| <code>pitch</code> | <code>float</code> | <code>0.0</code> | How far the camera looks down from where the unit faces, in degrees. |
| <code>show_unit</code> | <code>bool</code> | <code>False</code> | Whether the unit's model stays visible. |
| <code>look</code> | <code>tuple[float, float] &#124; None</code> | <code>None</code> | Lets the player look around within <code>(horizontal,&nbsp;vertical)</code> degrees, at most 180 each (90 is 45 each way, 0 turns an axis off). None: the view stays fixed. |

```python
from proleak import camera, input, world

view = None

@input.key("F8")
def ride(ev):
    global view
    if view is not None and view.alive:
        view.end()
        return
    you = world.player()
    picked = you.selected() if you else []
    if picked:
        view = camera.pov(picked[0], offset=(0, 0.5, 0), pitch=10, look=(90, 60))
```

</details>

---

<a id="third_person"></a>

<div class="api-signature" markdown="1">

```python
# Follow unit from behind and above; returns a Pov.
def third_person(
    unit: Unit | int,
    distance: float = 6.0,
    yaw: float | None = None,
    pitch: float = 25.0,
    show_unit: bool = True,
    orbit: bool = True,
) -> Pov
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

The camera looks at the unit's head (or the top of its model). With `orbit`, read the view's
`yaw`, `pitch` and `distance` to keep where the player left it. The view is held and ends as
[pov](API-Camera#pov) describes.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code><a href="API-World#unit-class">Unit</a> &#124; int</code> | required | The unit, as a [Unit](API-World#unit-class) or its id. |
| <code>distance</code> | <code>float</code> | <code>6.0</code> | How far the camera is from the unit's head, in world units. |
| <code>yaw</code> | <code>float &#124; None</code> | <code>None</code> | The direction the camera faces, in degrees (Unity's convention: 0 looks along +z). None: behind the unit. |
| <code>pitch</code> | <code>float</code> | <code>25.0</code> | How far the camera looks down, in degrees. |
| <code>show_unit</code> | <code>bool</code> | <code>True</code> | Whether the unit's model stays visible. |
| <code>orbit</code> | <code>bool</code> | <code>True</code> | Whether the player can turn the camera around the unit (middle mouse button) and move it closer or further (wheel). |

```python
from proleak import camera, ui

ui.unit_menu.add("Follow", lambda unit: camera.third_person(unit, distance=8, pitch=30))
```

</details>

---

[Previous: Background tasks](API-Background-tasks) | [Next: Chat](API-Chat)
