# Camera

Module `proleak.camera`.

Read the game camera; moving it, and riding a unit in first person, needs the `actions`
capability (local games only).

**Classes**

- [Pov](#pov-1)

**Functions**

- [get](#get)
- [set](#set)
- [focus_unit](#focus_unit)
- [reset](#reset)
- [pov](#pov)
- [third_person](#third_person)

## get

```python
get()
```

`{x, y, z, yaw, pitch, fov}` of the game camera.

## set

```python
set(x=None, y=None, z=None, yaw=None, pitch=None, fov=None)
```

Move or turn the camera; omitted values stay as they are.

## focus_unit

```python
focus_unit(unit_id)
```

Center the camera on a unit.

## reset

```python
reset()
```

Return the camera to the game's default.

## pov

```python
pov(unit, offset=(0.0, 0.0, 0.0), pitch=0.0, show_unit=False, look=None)
```

Ride `unit` (an id or a [Unit](API-World#unit)) in first person; returns a
[Pov](API-Camera#pov).

The camera sits at the unit's head (or the top of its model when it has no head point),
moved by `offset`, three numbers `(right, up, forward)` in the unit's own frame and in
world units, and looks where the unit faces, `pitch` degrees down. With `show_unit=False`
the unit's model is hidden while the view lasts; its health bar is hidden in any case, and
ground rings lie flat. A placed fighter hidden during a wave is followed through the unit
that fights for it. `look=(horizontal, vertical)` lets the player look around by dragging
with the middle mouse button, inside those angles in degrees (90 is 45 each way, 0 turns an
axis off, at most 180).

One plugin holds the view at a time: calling again (or calling
[third_person](API-Camera#third_person)) from the same plugin moves the view to the new
unit, from another plugin raises ValueError. The view ends with
[end](API-Camera#end), when its unit leaves the game, or when the plugin unloads,
and the camera goes back to where it was.

## third_person

```python
third_person(unit, distance=6.0, yaw=None, pitch=25.0, show_unit=True, orbit=True)
```

Follow `unit` from behind and above; returns a [Pov](API-Camera#pov).

The camera looks at the unit's head (or the top of its model) from `distance` world units
away, facing `yaw` degrees (Unity's convention: 0 looks along +z; `None` starts behind the
unit) and looking `pitch` degrees down. With `orbit=True` the player turns the camera around
the unit by dragging with the middle mouse button and moves it closer or further with the
wheel; read `yaw`, `pitch` and `distance` to keep where they left it. The view is held and
ends as [pov](API-Camera#pov) describes.

## Pov

```python
Pov(token, view)
```

A unit view from [pov](API-Camera#pov) or [third_person](API-Camera#third_person).
Setting a property takes effect at the next frame.

### mode

`"first"` or `"third"`.

### offset

First person: `(right, up, forward)` from the anchor, in the unit's frame.

### look

First person: `(horizontal, vertical)` look ranges in degrees, or None when off.

### pitch

Degrees the camera looks down (negative: up).

### distance

Third person: how far the camera is from the unit.

### yaw

Third person: the direction the camera faces, or `None` until it is first placed.

### show_unit

Whether the unit's model stays visible.

### alive

False once the view has ended.

### unit

The id of the unit the camera rides now (the wave fighter, during a wave).

### type

The unit type of the unit the view was started on.

### anchor

`"head"` or `"top"`: where the view is measured from.

### end

```python
end()
```

End the view and put the camera back; does nothing once it has ended.

---

[Previous: Background tasks](API-Background-tasks) | [Next: Chat](API-Chat)
