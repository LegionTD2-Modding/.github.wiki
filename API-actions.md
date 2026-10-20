# proleak.actions

Act as the player. Needs the `actions` capability (casual and local servers).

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

## research

```python
research(research_type, level)
```

Learn a research (king upgrades are researches).
