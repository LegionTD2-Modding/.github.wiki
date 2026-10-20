# Player actions

Module `proleak.actions`.

Act as the player. Needs the `actions` capability (local servers).

**Functions**

- [build](#build)
- [train](#train)
- [hire](#hire)
- [upgrade](#upgrade)

## build

```python
build(builder_unit, unit_type, x, z)
```

Place `unit_type` at map point `(x, z)` with your builder unit.

## train

```python
train(unit, unit_type)
```

Upgrade or train `unit` into `unit_type`.

## hire

```python
hire(unit, unit_type)
```

Hire mercenary `unit_type` from `unit` (your king or barracks).

## upgrade

```python
upgrade(upgrade_id, level)
```

Buy a king upgrade or Upgrade Supply, to `level` (the game's data calls these researches).

---

[Previous: Mouse and keyboard](API-Mouse-and-keyboard) | [Next: Plugin lifecycle](API-Plugin-lifecycle)
