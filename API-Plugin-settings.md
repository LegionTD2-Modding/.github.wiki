# Plugin settings

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;settings</code> |

Plugin settings: declared with [add](API-Plugin-settings#add) (or in plugin.yml), saved between sessions and editable from the plugin's Settings form in the Mods menu.

## Classes

| Class | |
|---|---|
| <code><a href="#settings-class"><b>Settings</b></a></code> | Settings of one plugin (`ctx.settings` in `on_load`). |
| <code><a href="#setting-class"><b>Setting</b></a></code> | One setting the plugin declared with [add](API-Plugin-settings#add). |

## Functions

| Returns | Function | |
|---|---|---|
| <code><a href="#setting-class">Setting</a></code> | <code><a href="#add"><b>add</b></a>(key: str, default: bool &#124; int &#124; float &#124; str &#124; list[str], *, type: str &#124; None = None, label: str &#124; None = None, subtitle: str &#124; None = None, help: str &#124; None = None, min: float &#124; None = None, max: float &#124; None = None, choices: list[str] &#124; None = None)</code> | Declare a setting of the calling plugin and return it as a [Setting](API-Plugin-settings#setting-class). |
| <code>object</code> | <code><a href="#get"><b>get</b></a>(key: str, default: object = None)</code> | Value of `key` for the calling plugin. |
| <code>None</code> | <code><a href="#set"><b>set</b></a>(key: str, value: object)</code> | Set `key` for the calling plugin. |
| <code>dict[str, object]</code> | <code><a href="#as_dict"><b>as_dict</b></a>()</code> | All settings of the calling plugin. |
| <code>Callable[[str, object], None]</code> | <code><a href="#on_change"><b>on_change</b></a>(fn: Callable[[str, object], None])</code> | Decorator: call <code>fn(key,&nbsp;value)</code> after one of the calling plugin's settings changes, from code or from the Mods menu. |

## Detailed description

`settings.<key>` reads the calling plugin's value; <code>settings.set(key,&nbsp;value)</code>
validates and saves it.

## Function documentation

<a id="add"></a>

### add

<pre><b>add</b>(key: str, default: bool | int | float | str | list[str], *, type: str | None = None, label: str | None = None, subtitle: str | None = None, help: str | None = None, min: float | None = None, max: float | None = None, choices: list[str] | None = None) -&gt; <a href="#setting-class">Setting</a></pre>

Declare a setting of the calling plugin and return it as a [Setting](API-Plugin-settings#setting-class).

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

<a id="get"></a>

### get

<pre><b>get</b>(key: str, default: object = None) -&gt; object</pre>

Value of `key` for the calling plugin.

<a id="set"></a>

### set

<pre><b>set</b>(key: str, value: object) -&gt; None</pre>

Set `key` for the calling plugin.

<a id="as_dict"></a>

### as_dict

<pre><b>as_dict</b>() -&gt; dict[str, object]</pre>

All settings of the calling plugin.

<a id="on_change"></a>

### on_change

<pre><b>on_change</b>(fn: Callable[[str, object], None]) -&gt; Callable[[str, object], None]</pre>

Decorator: call <code>fn(key,&nbsp;value)</code> after one of the calling plugin's settings changes, from
code or from the Mods menu.

<a id="settings-class"></a>

## Settings class

Settings of one plugin (`ctx.settings` in `on_load`).

| Returns | Method | |
|---|---|---|
| <code>object</code> | <code><a href="#settings-get"><b>get</b></a>(key: str, default: object = None)</code> | Value of `key`, or `default` when there is no such setting. |
| <code>None</code> | <code><a href="#settings-set"><b>set</b></a>(key: str, value: object)</code> | Validate against plugin.yml and save. |
| <code>dict[str, object]</code> | <code><a href="#settings-as_dict"><b>as_dict</b></a>()</code> | All settings as a dict. |

### Method documentation

<a id="settings-get"></a>

#### get

<pre><b>get</b>(key: str, default: object = None) -&gt; object</pre>

Value of `key`, or `default` when there is no such setting.

<a id="settings-set"></a>

#### set

<pre><b>set</b>(key: str, value: object) -&gt; None</pre>

Validate against plugin.yml and save. Raises `ValueError` when out of range.

<a id="settings-as_dict"></a>

#### as_dict

<pre><b>as_dict</b>() -&gt; dict[str, object]</pre>

All settings as a dict.

<a id="setting-class"></a>

## Setting class

One setting the plugin declared with [add](API-Plugin-settings#add).

Inherits <code><a href="API-User-interface#settingbinding-class">SettingBinding</a></code>.

| Type | Property | |
|---|---|---|
| <code>object</code> | <code><a href="#setting-value"><b>value</b></a></code> <sub>read-only</sub> | The saved value; assigning one validates and saves it. |

| Returns | Method | |
|---|---|---|
| <code>Callable[[object], None]</code> | <code><a href="#setting-on_change"><b>on_change</b></a>(fn: Callable[[object], None])</code> | Decorator: call `fn(value)` after this setting changes, from code or the Mods menu. |

### Detailed description

`value` reads the saved value and, when assigned, validates and saves a new one. Pass the
setting itself where the UI takes a value, such as a widget's `bind=`, and the UI follows
every change.

### Property documentation

<a id="setting-value"></a>

#### value

<pre><b>value</b>: object [read-only]</pre>

The saved value; assigning one validates and saves it.

### Method documentation

<a id="setting-on_change"></a>

#### on_change

<pre><b>on_change</b>(fn: Callable[[object], None]) -&gt; Callable[[object], None]</pre>

Decorator: call `fn(value)` after this setting changes, from code or the Mods menu.

---

[Previous: Plugin lifecycle](API-Plugin-lifecycle) | [Next: Raw game access](API-Raw-game-access)
