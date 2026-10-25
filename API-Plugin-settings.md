# Plugin settings

```python
from proleak import settings
```

Plugin settings: declared with [add](API-Plugin-settings#add) (or in plugin.yml), saved between sessions and editable from the plugin's Settings form in the Mods menu.

## Classes

| Class | Description |
|---|---|
| <code><a href="#settings-class"><b>Settings</b></a></code> | Settings of one plugin (`ctx.settings` in `on_load`). |
| <code><a href="#setting-class"><b>Setting</b></a></code> | One setting the plugin declared with [add](API-Plugin-settings#add). |

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#add"><b>add</b></a>(key: str, default: bool &#124; int &#124; float &#124; str &#124; list[str], *, type: str &#124; None = None, label: str &#124; None = None, subtitle: str &#124; None = None, help: str &#124; None = None, min: float &#124; None = None, max: float &#124; None = None, choices: list[str] &#124; None = None)</code> | <code><a href="#setting-class">Setting</a></code> | Declare a setting of the calling plugin and return it as a [Setting](API-Plugin-settings#setting-class). |
| <code><a href="#get"><b>get</b></a>(key: str, default: object = None)</code> | <code>object</code> | Value of `key` for the calling plugin. |
| <code><a href="#set"><b>set</b></a>(key: str, value: object)</code> | <code>None</code> | Set `key` for the calling plugin. |
| <code><a href="#as_dict"><b>as_dict</b></a>()</code> | <code>dict[str, object]</code> | All settings of the calling plugin. |
| <code><a href="#on_change"><b>on_change</b></a>(fn: Callable[[str, object], None])</code> | <code>Callable[[str, object], None]</code> | Decorator: call <code>fn(key,&nbsp;value)</code> after one of the calling plugin's settings changes, from code or from the Mods menu. |

## Detailed description

`settings.<key>` reads the calling plugin's value; <code>settings.set(key,&nbsp;value)</code>
validates and saves it.

## Function documentation

<a id="add"></a>

<div class="api-signature" markdown="1">

```python
# Declare a setting of the calling plugin and return it as a Setting.
def add(
    key: str,
    default: bool | int | float | str | list[str],
    *,
    type: str | None = None,
    label: str | None = None,
    subtitle: str | None = None,
    help: str | None = None,
    min: float | None = None,
    max: float | None = None,
    choices: list[str] | None = None,
) -> Setting
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

The type follows `default` (`bool`, `int`, `float` or text) unless `type` says one of:

- `"color"`: a color as `"#rrggbb"`.
- `"choice"`: one of `choices`.
- `"multi"`: a list of any of `choices` (a list default with `choices` implies it). The value
  lists the chosen items in the order of `choices`; a choice cannot contain a comma.
- `"key"`: a key name as Unity spells it (`"V"`, `"F12"`, `"PageUp"`), set in the form by
  pressing the key.

The value saved in an earlier session is kept when it is still valid. Declaring a setting gives the plugin a Settings form
in the Mods menu. Declare settings when the plugin loads (module body or `on_load`).

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>key</code> | <code>str</code> | required | The setting's key: lowercase letters, digits and `_`, starting with a letter. |
| <code>default</code> | <code>bool &#124; int &#124; float &#124; str &#124; list[str]</code> | required | The value until the player changes it; its type sets the setting's type unless `type` names one. |
| <code>type</code> | <code>str &#124; None</code> | <code>None</code> | `"color"`, `"choice"`, `"multi"` or `"key"`. None: the type of `default`. |
| <code>label</code> | <code>str &#124; None</code> | <code>None</code> | The name the settings form shows. None: the key. |
| <code>subtitle</code> | <code>str &#124; None</code> | <code>None</code> | A short line the form shows under the label. |
| <code>help</code> | <code>str &#124; None</code> | <code>None</code> | Longer text the form shows in a "?" box beside the label. |
| <code>min</code> | <code>float &#124; None</code> | <code>None</code> | The lowest number allowed. None: no bound. |
| <code>max</code> | <code>float &#124; None</code> | <code>None</code> | The highest number allowed. None: no bound. |
| <code>choices</code> | <code>list[str] &#124; None</code> | <code>None</code> | The values a `"choice"` or `"multi"` setting offers, in the order the form lists them. |

</details>

<a id="get"></a>

<div class="api-signature" markdown="1">

```python
# Value of key for the calling plugin.
def get(key: str, default: object = None) -> object
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>key</code> | <code>str</code> | required | The setting's key, as [add](API-Plugin-settings#add) declared it. |
| <code>default</code> | <code>object</code> | <code>None</code> | Returned when the plugin has no setting `key`. |

</details>

<a id="set"></a>

<div class="api-signature" markdown="1">

```python
# Set key for the calling plugin.
def set(key: str, value: object) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>key</code> | <code>str</code> | required | The setting's key, as [add](API-Plugin-settings#add) declared it. |
| <code>value</code> | <code>object</code> | required | The new value; it must fit the setting's type and bounds. |

</details>

<a id="as_dict"></a>

<div class="api-signature" markdown="1">

```python
# All settings of the calling plugin.
def as_dict() -> dict[str, object]
```

</div>

<a id="on_change"></a>

<div class="api-signature" markdown="1">

```python
# Decorator: call fn(key, value) after one of the calling plugin's settings
# changes, from code or from the Mods menu.
def on_change(fn: Callable[[str, object], None]) -> Callable[[str, object], None]
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable[[str, object], None]</code> | required | Called as <code>fn(key,&nbsp;value)</code> with the setting's key and its new value. |

</details>

<a id="settings-class"></a>

<div class="api-signature" markdown="1">

```python
# Settings of one plugin (ctx.settings in on_load).
class Settings
```

</div>

| Method | Returns | Description |
|---|---|---|
| <code><a href="#settings-get"><b>get</b></a>(key: str, default: object = None)</code> | <code>object</code> | Value of `key`, or `default` when there is no such setting. |
| <code><a href="#settings-set"><b>set</b></a>(key: str, value: object)</code> | <code>None</code> | Validate against plugin.yml and save. |
| <code><a href="#settings-as_dict"><b>as_dict</b></a>()</code> | <code>dict[str, object]</code> | All settings as a dict. |

### Method documentation

<a id="settings-get"></a>

<div class="api-signature" markdown="1">

```python
# Value of key, or default when there is no such setting.
def get(key: str, default: object = None) -> object
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>key</code> | <code>str</code> | required | The setting's key, as [add](API-Plugin-settings#add) declared it. |
| <code>default</code> | <code>object</code> | <code>None</code> | Returned when the plugin has no setting `key`. |

</details>

<a id="settings-set"></a>

<div class="api-signature" markdown="1">

```python
# Validate against plugin.yml and save. Raises ValueError when out of range.
def set(key: str, value: object) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>key</code> | <code>str</code> | required | The setting's key, as [add](API-Plugin-settings#add) declared it. |
| <code>value</code> | <code>object</code> | required | The new value; it must fit the setting's type and bounds. |

</details>

<a id="settings-as_dict"></a>

<div class="api-signature" markdown="1">

```python
# All settings as a dict.
def as_dict() -> dict[str, object]
```

</div>

<a id="setting-class"></a>

<div class="api-signature" markdown="1">

```python
# One setting the plugin declared with add.
class Setting(SettingBinding)
```

</div>

Inherits <code><a href="API-User-interface#settingbinding-class">SettingBinding</a></code>.

| Property | Type | Description |
|---|---|---|
| <code><a href="#setting-value"><b>value</b></a></code> <sub>read-only</sub> | <code>object</code> | The saved value; assigning one validates and saves it. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#setting-on_change"><b>on_change</b></a>(fn: Callable[[object], None])</code> | <code>Callable[[object], None]</code> | Decorator: call `fn(value)` after this setting changes, from code or the Mods menu. |

### Detailed description

`value` reads the saved value and, when assigned, validates and saves a new one. Pass the
setting itself where the UI takes a value, such as a widget's `bind=`, and the UI follows
every change.

### Property documentation

<a id="setting-value"></a>

<div class="api-signature" markdown="1">

```python
# The saved value; assigning one validates and saves it.
value: object  # read-only
```

</div>

### Method documentation

<a id="setting-on_change"></a>

<div class="api-signature" markdown="1">

```python
# Decorator: call fn(value) after this setting changes, from code or the
# Mods menu.
def on_change(fn: Callable[[object], None]) -> Callable[[object], None]
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>fn</code> | <code>Callable[[object], None]</code> | required | Called as `fn(value)` with the new value. |

</details>

---

[Previous: Plugin lifecycle](API-Plugin-lifecycle) | [Next: Raw game access](API-Raw-game-access)
