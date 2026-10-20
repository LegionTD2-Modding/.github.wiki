# Plugin settings

Module `proleak.settings`.

Plugin settings: declared with [add](API-Plugin-settings#add) (or in plugin.yml), saved between
sessions and editable from the plugin's Settings form in the Mods menu.

`settings.refresh_seconds` reads the calling plugin's value; `settings.set(key, value)`
validates and saves it.

**Contents**

- [Settings](#settings)
- [Setting](#setting)
- [add](#add)
- [get](#get-1)
- [set](#set-1)
- [as_dict](#as_dict-1)
- [on_change](#on_change-1)

## Settings

```python
Settings(owner)
```

Settings of one plugin (`ctx.settings` in `on_load`).

### get

```python
get(key, default=None)
```

Value of `key`, or `default` when there is no such setting.

### set

```python
set(key, value)
```

Validate against plugin.yml and save. Raises `ValueError` when out of range.

### as_dict

```python
as_dict()
```

All settings as a dict.

## Setting

```python
Setting(owner, key)
```

One setting the plugin declared with [add](API-Plugin-settings#add).

`value` reads the saved value and, when assigned, validates and saves a new one. Pass the
setting itself where the UI takes a value (`ui.nameplate(unit, name, color=tag_color)`, a
widget's `bind=`) and it follows every change.

### on_change

```python
on_change(fn)
```

Decorator: call `fn(value)` after this setting changes, from code or the Mods menu.

## add

```python
add(key, default, *, type=None, label=None, subtitle=None, help=None, min=None, max=None, choices=None)
```

Declare a setting of the calling plugin and return it as a [Setting](API-Plugin-settings#setting).

The type follows `default` (`bool`, `int`, `float` or text) unless `type` says one of:

- `"color"`: a color as `"#rrggbb"`.
- `"choice"`: one of `choices`.
- `"multi"`: a list of any of `choices` (a list default with `choices` implies it). The value
  lists the chosen items in the order of `choices`; a choice cannot contain a comma.
- `"key"`: a key name as Unity spells it (`"V"`, `"F12"`, `"PageUp"`), set in the form by
  pressing the key.

`min` and `max` bound a number. `subtitle` is a short line the settings form shows under the
label; `help` is longer text shown in a "?" box beside it. The value saved in an earlier
session is kept when it is still valid. Declaring a setting gives the plugin a Settings form
in the Mods menu. Declare settings when the plugin loads (module body or `on_load`).

## get

```python
get(key, default=None)
```

Value of `key` for the calling plugin.

## set

```python
set(key, value)
```

Set `key` for the calling plugin.

## as_dict

```python
as_dict()
```

All settings of the calling plugin.

## on_change

```python
on_change(fn)
```

Decorator: call `fn(key, value)` after one of the calling plugin's settings changes, from
code or from the Mods menu.

---

[Previous: Server kinds](API-Server-kinds) | [Next: Sounds](API-Sounds)
