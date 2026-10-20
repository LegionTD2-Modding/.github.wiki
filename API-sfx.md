# proleak.sfx

Play sounds on this client only.

UI sounds have names (see [names](API-sfx#names)): `"goodjob"`, `"round-start"`,
`"reached-king"`, `"click"`. Other game sounds are paths in the game's sound bank, such as
`"Sounds/Music/Menu"`.

## names

```python
names()
```

The UI sound names of the player's sound set, sorted; empty until the game has loaded them.

## play_ui

```python
play_ui(name)
```

A UI sound by its name.

## announce

```python
announce(name)
```

A UI sound by its name, on the announcer's channel.

## play_global

```python
play_global(path)
```

A sound file path from the game's sound bank, heard everywhere.

## play_at

```python
play_at(path, x, z)
```

A sound at map point `(x, z)`.

## play_from

```python
play_from(path, unit)
```

A sound coming from `unit` (an id or a [Unit](API-world#unit)), following it.

## what

```python
what(unit)
```

The line `unit` (an id or a [Unit](API-world#unit)) says when the player selects it.
