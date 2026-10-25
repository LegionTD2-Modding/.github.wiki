# User interface

```python
from proleak import ui
```

Game UI: menu entries, pages built from widgets, popups and toasts, and raw HTML panels.

Pages are drawn by the game's own React and components. Everything a plugin creates is
removed when it unloads.

[Classes](#classes) | [Functions](#functions) | [Values](#values)

## Classes

| Class | Description |
|---|---|
| <code><a href="#state-class"><b>State</b></a></code> | A value widgets can bind to. |
| <code><a href="#settingbinding-class"><b>SettingBinding</b></a></code> | Binds a widget to one of the plugin's settings (saved, validated against plugin.yml). |
| <code><a href="#widget-class"><b>Widget</b></a></code> | One piece of a page, made by the functions of this module (`text`, `button`, `row`, ...). |
| <code><a href="#page-class"><b>Page</b></a></code> | What a page builder receives. |
| <code><a href="#menuitem-class"><b>MenuItem</b></a></code> | An entry in the main or in-game menu. |
| <code><a href="#menu-class"><b>Menu</b></a></code> | The main menu or the in-game menu ([main_menu](API-User-interface#main_menu), [game_menu](API-User-interface#game_menu)). |
| <code><a href="#unitmenuitem-class"><b>UnitMenuItem</b></a></code> | An entry in the menu a right-click on a unit opens. |
| <code><a href="#unitmenu-class"><b>UnitMenu</b></a></code> | The menu a right-click on a unit opens ([unit_menu](API-User-interface#unit_menu)). |
| <code><a href="#panel-class"><b>Panel</b></a></code> | A raw HTML panel owned by a plugin. |
| <code><a href="#scripthandle-class"><b>ScriptHandle</b></a></code> | A JavaScript file loaded into the game page. |
| <code><a href="#nameplate-class"><b>Nameplate</b></a></code> | A label floating above a unit. |

<a id="state-class"></a>

<div class="api-signature" markdown="1">

```python
# A value widgets can bind to. Setting .value redraws the bound widgets.
class State
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="state-value"></a><code><b>value</b></code> <sub>read-only</sub> | <code>object</code> | The value; setting it redraws the widgets bound to it. |

<a id="settingbinding-class"></a>

<div class="api-signature" markdown="1">

```python
# Binds a widget to one of the plugin's settings (saved, validated against
# plugin.yml).
class SettingBinding
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="settingbinding-key"></a><code><b>key</b></code> | <code>str</code> | The setting's key. |

<a id="widget-class"></a>

<div class="api-signature" markdown="1">

```python
# One piece of a page, made by the functions of this module (text, button,
# row, ...).
class Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

Pass widgets to `p.add(...)` in a page builder, or to a layout such as `row` or `column`.

</details>

<a id="page-class"></a>

<div class="api-signature" markdown="1">

```python
# What a page builder receives. Add widgets with p.add(...) or p.tabs(...).
class Page
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="page-owner"></a><code><b>owner</b></code> | <code>str</code> | The id of the plugin that owns it. |
| <a id="page-id"></a><code><b>id</b></code> | <code>str</code> | <code>"&lt;plugin&nbsp;id&gt;/&lt;name&gt;"</code>. |
| <a id="page-title"></a><code><b>title</b></code> | <code>str</code> | The title shown above it. |
| <a id="page-builder"></a><code><b>builder</b></code> | <code><a href="#builder">Builder</a></code> | The function that builds it. |
| <a id="page-is_open"></a><code><b>is_open</b></code> | <code>bool</code> | True while the page is shown. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#page-add"><b>add</b></a>(*widgets: <a href="#widget-class">Widget</a>)</code> | <code>None</code> | Append widgets to the page. |
| <code><a href="#page-tabs"><b>tabs</b></a>(*tabs: <a href="#widget-class">Widget</a>)</code> | <code>None</code> | A tab bar of [tab](API-User-interface#tab) widgets. |
| <code><a href="#page-redraw"><b>redraw</b></a>()</code> | <code>None</code> | Run the builder again and send the page. |

<a id="page-add"></a>

<div class="api-signature" markdown="1">

```python
# Append widgets to the page.
def add(*widgets: Widget) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>*widgets</code> | <code><a href="#widget-class">Widget</a></code> | any number | The widgets, in order. |

</details>

---

<a id="page-tabs"></a>

<div class="api-signature" markdown="1">

```python
# A tab bar of tab widgets.
def tabs(*tabs: Widget) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>*tabs</code> | <code><a href="#widget-class">Widget</a></code> | any number | The [tab](API-User-interface#tab) widgets, in order. |

</details>

---

<a id="page-redraw"></a>

<div class="api-signature" markdown="1">

```python
# Run the builder again and send the page.
def redraw() -> None
```

</div>

<a id="menuitem-class"></a>

<div class="api-signature" markdown="1">

```python
# An entry in the main or in-game menu.
class MenuItem
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="menuitem-owner"></a><code><b>owner</b></code> | <code>str</code> | The id of the plugin that added it. |
| <a id="menuitem-menu"></a><code><b>menu</b></code> | <code>str</code> | `"main"` or `"game"`. |
| <a id="menuitem-id"></a><code><b>id</b></code> | <code>str</code> | Its id. |
| <a id="menuitem-page"></a><code><b>page</b></code> | <code>str &#124; None</code> | The page it opens, or None. |
| <a id="menuitem-on_click"></a><code><b>on_click</b></code> | <code>Callable[[], None] &#124; None</code> | The function it calls, or None. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#menuitem-remove"><b>remove</b></a>()</code> | <code>None</code> | Remove the entry. |

<a id="menuitem-remove"></a>

<div class="api-signature" markdown="1">

```python
# Remove the entry.
def remove() -> None
```

</div>

<a id="menu-class"></a>

<div class="api-signature" markdown="1">

```python
# The main menu or the in-game menu (main_menu, game_menu).
class Menu
```

</div>

| Method | Returns | Description |
|---|---|---|
| <code><a href="#menu-add"><b>add</b></a>(label: str, page: str &#124; None = None, on_click: Callable[[], None] &#124; None = None, after: str &#124; None = None, before: str &#124; None = None, huge: bool = False, badge: str &#124; None = None)</code> | <code><a href="#menuitem-class">MenuItem</a></code> | Add an entry. |

<a id="menu-add"></a>

<div class="api-signature" markdown="1">

```python
# Add an entry. Without after/before it goes at the end, before the
# promotional slot.
def add(
    label: str,
    page: str | None = None,
    on_click: Callable[[], None] | None = None,
    after: str | None = None,
    before: str | None = None,
    huge: bool = False,
    badge: str | None = None,
) -> MenuItem
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The entry's text. |
| <code>page</code> | <code>str &#124; None</code> | <code>None</code> | A page of the plugin to open when clicked; give it or `on_click`. |
| <code>on_click</code> | <code>Callable[[], None] &#124; None</code> | <code>None</code> | Called without arguments when clicked. |
| <code>after</code> | <code>str &#124; None</code> | <code>None</code> | Places the entry after the game's entry of that name (at the end when there is none). |
| <code>before</code> | <code>str &#124; None</code> | <code>None</code> | Places the entry before the game's entry of that name. |
| <code>huge</code> | <code>bool</code> | <code>False</code> | True draws it as the game's large entries. |
| <code>badge</code> | <code>str &#124; None</code> | <code>None</code> | A short text shown small beside the label. |

```python
from proleak import ui

ui.main_menu.add("Overview", page="overview", badge="new")
ui.game_menu.add("Say hi", on_click=lambda: ui.toast("hi"))
```

</details>

<a id="unitmenuitem-class"></a>

<div class="api-signature" markdown="1">

```python
# An entry in the menu a right-click on a unit opens.
class UnitMenuItem
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="unitmenuitem-owner"></a><code><b>owner</b></code> | <code>str</code> | The id of the plugin that added it. |
| <a id="unitmenuitem-id"></a><code><b>id</b></code> | <code>str</code> | Its id. |
| <a id="unitmenuitem-label"></a><code><b>label</b></code> | <code>str</code> | Its text. |
| <a id="unitmenuitem-on_click"></a><code><b>on_click</b></code> | <code>Callable[[<a href="API-World#unit-class">Unit</a>], None]</code> | Called with the unit the menu was opened on. |
| <a id="unitmenuitem-when"></a><code><b>when</b></code> | <code>Callable[[<a href="API-World#unit-class">Unit</a>], bool] &#124; None</code> | Decides whether it shows for a unit; None: always. |
| <a id="unitmenuitem-alt"></a><code><b>alt</b></code> <sub>read-only</sub> | <code>bool</code> | True: the entry shows only on Alt + right-click. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#unitmenuitem-remove"><b>remove</b></a>()</code> | <code>None</code> | Remove the entry. |

<a id="unitmenuitem-remove"></a>

<div class="api-signature" markdown="1">

```python
# Remove the entry.
def remove() -> None
```

</div>

<a id="unitmenu-class"></a>

<div class="api-signature" markdown="1">

```python
# The menu a right-click on a unit opens (unit_menu).
class UnitMenu
```

</div>

| Method | Returns | Description |
|---|---|---|
| <code><a href="#unitmenu-add"><b>add</b></a>(label: str, on_click: Callable[[<a href="API-World#unit-class">Unit</a>], None], when: Callable[[<a href="API-World#unit-class">Unit</a>], bool] &#124; None = None, alt: bool = False)</code> | <code><a href="#unitmenuitem-class">UnitMenuItem</a></code> | Add an entry to the menu a right-click on a unit opens, and return it as a [UnitMenuItem](API-User-interface#unitmenuitem-class). |

<a id="unitmenu-add"></a>

<div class="api-signature" markdown="1">

```python
# Add an entry to the menu a right-click on a unit opens, and return it as a
# UnitMenuItem.
def add(
    label: str,
    on_click: Callable[[Unit], None],
    when: Callable[[Unit], bool] | None = None,
    alt: bool = False,
) -> UnitMenuItem
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

An entry whose `when` raises is left out; set `item.alt` to change `alt` later. A
right-click on a unit opens the menu, in place of the game's ping wheel, when at least one
entry shows for that click.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The entry's text. |
| <code>on_click</code> | <code>Callable[[<a href="API-World#unit-class">Unit</a>], None]</code> | required | Called with the [Unit](API-World#unit-class) the menu was opened on. |
| <code>when</code> | <code>Callable[[<a href="API-World#unit-class">Unit</a>], bool] &#124; None</code> | <code>None</code> | Called with the unit; the entry shows when it returns True. None: always. |
| <code>alt</code> | <code>bool</code> | <code>False</code> | True shows the entry only on Alt + right-click. |

```python
from proleak import camera, ui

ui.unit_menu.add("First person", lambda unit: camera.pov(unit))
follow = ui.unit_menu.add("Follow", lambda unit: camera.third_person(unit),
                          when=lambda unit: unit.owner is not None and unit.owner.is_local)
follow.alt = True                       # Alt + right-click only
```

</details>

<a id="panel-class"></a>

<div class="api-signature" markdown="1">

```python
# A raw HTML panel owned by a plugin.
class Panel
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="panel-owner"></a><code><b>owner</b></code> | <code>str</code> | The id of the plugin that owns it. |
| <a id="panel-id"></a><code><b>id</b></code> | <code>str</code> | Its id. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#panel-send"><b>send</b></a>(evt: str, data: object = None)</code> | <code>None</code> | Deliver `evt` to this plugin's scripts (<code>api.on(evt,&nbsp;fn)</code>) and to the panel element as a `proleak` DOM event. |
| <code><a href="#panel-remove"><b>remove</b></a>()</code> | <code>None</code> | Remove the panel now. |

<a id="panel-send"></a>

<div class="api-signature" markdown="1">

```python
# Deliver evt to this plugin's scripts (api.on(evt, fn)) and to the panel
# element as a proleak DOM event.
def send(evt: str, data: object = None) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>evt</code> | <code>str</code> | required | The event's name. |
| <code>data</code> | <code>object</code> | <code>None</code> | Data that converts to JSON, handed to the handlers. |

</details>

---

<a id="panel-remove"></a>

<div class="api-signature" markdown="1">

```python
# Remove the panel now.
def remove() -> None
```

</div>

<a id="scripthandle-class"></a>

<div class="api-signature" markdown="1">

```python
# A JavaScript file loaded into the game page.
class ScriptHandle
```

</div>

| Property | Type | Description |
|---|---|---|
| <a id="scripthandle-owner"></a><code><b>owner</b></code> | <code>str</code> | The id of the plugin that loaded it. |
| <a id="scripthandle-id"></a><code><b>id</b></code> | <code>str</code> | Its id. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#scripthandle-remove"><b>remove</b></a>()</code> | <code>None</code> | Unload the script (its onUnload callbacks run). |

<a id="scripthandle-remove"></a>

<div class="api-signature" markdown="1">

```python
# Unload the script (its onUnload callbacks run).
def remove() -> None
```

</div>

<a id="nameplate-class"></a>

<div class="api-signature" markdown="1">

```python
# A label floating above a unit. Removed when the unit dies or is sold, or
# the plugin unloads; alive tells whether the game still shows it.
class Nameplate
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import on, ui

@on("unit.built")
def tag(ev):
    if ev.player.is_local:
        plate = ui.nameplate(ev.unit, "new", color="#33ff33")
        plate.set_style(size=1.5)

@on("wave.started")
def retag(ev):
    for plate in ui.nameplates():
        plate.set_text(f"wave {ev.wave}")
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="nameplate-owner"></a><code><b>owner</b></code> | <code>str &#124; None</code> | The id of the plugin that owns it. |
| <a id="nameplate-unit"></a><code><b>unit</b></code> | <code>int &#124; None</code> | The id of the unit it floats above; None for a label at a map point. |
| <a id="nameplate-text"></a><code><b>text</b></code> | <code>str</code> | Its text. |
| <a id="nameplate-alive"></a><code><b>alive</b></code> <sub>read-only</sub> | <code>bool</code> | False once the game or the plugin removed the label. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#nameplate-set_text"><b>set_text</b></a>(text: str)</code> | <code>None</code> | Change the label. |
| <code><a href="#nameplate-set_style"><b>set_style</b></a>(color: str &#124; None = None, size: float &#124; None = None, spacing: float &#124; None = None)</code> | <code>None</code> | Change the color, size or spacing of the label; `None` keeps the current one. |
| <code><a href="#nameplate-remove"><b>remove</b></a>()</code> | <code>None</code> | Remove the label now. |

<a id="nameplate-set_text"></a>

<div class="api-signature" markdown="1">

```python
# Change the label.
def set_text(text: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The new text. |

</details>

---

<a id="nameplate-set_style"></a>

<div class="api-signature" markdown="1">

```python
# Change the color, size or spacing of the label; None keeps the current
# one.
def set_style(
    color: str | None = None,
    size: float | None = None,
    spacing: float | None = None,
) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>color</code> | <code>str &#124; None</code> | <code>None</code> | The colour as `"#rrggbb"`. |
| <code>size</code> | <code>float &#124; None</code> | <code>None</code> | The size against the default. |
| <code>spacing</code> | <code>float &#124; None</code> | <code>None</code> | The gap above the health bar, in the bar's own pixels. |

</details>

---

<a id="nameplate-remove"></a>

<div class="api-signature" markdown="1">

```python
# Remove the label now.
def remove() -> None
```

</div>

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#state"><b>state</b></a>(value: object)</code> | <code><a href="#state-class">State</a></code> | A [State](API-User-interface#state-class) holding `value`. |
| <code><a href="#setting"><b>setting</b></a>(key: str)</code> | <code><a href="#settingbinding-class">SettingBinding</a></code> | Bind a widget to the plugin setting `key`. |
| <code><a href="#text"><b>text</b></a>(s: str)</code> | <code><a href="#widget-class">Widget</a></code> | A line of text. |
| <code><a href="#heading"><b>heading</b></a>(s: str)</code> | <code><a href="#widget-class">Widget</a></code> | A section heading. |
| <code><a href="#button"><b>button</b></a>(label: str, on_click: Callable[[], None] &#124; None = None, style: str = 'standard', tone: str &#124; None = None)</code> | <code><a href="#widget-class">Widget</a></code> | A button. |
| <code><a href="#toggle"><b>toggle</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[bool], None] &#124; None = None)</code> | <code><a href="#widget-class">Widget</a></code> | An On/Off toggle, like the game options. |
| <code><a href="#slider"><b>slider</b></a>(label: str, min: float, max: float, step: float = 1, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[float], None] &#124; None = None)</code> | <code><a href="#widget-class">Widget</a></code> | A number slider from `min` to `max`. |
| <code><a href="#choice"><b>choice</b></a>(label: str, options: list[str], bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | <code><a href="#widget-class">Widget</a></code> | A drop-down of `options`. |
| <code><a href="#multi"><b>multi</b></a>(label: str, options: list[str], bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[list[str]], None] &#124; None = None)</code> | <code><a href="#widget-class">Widget</a></code> | A drop-down where any number of `options` can be ticked; its value is the list of ticked options. |
| <code><a href="#key"><b>key</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | <code><a href="#widget-class">Widget</a></code> | A key binding: click it, then press a key; its value is the key's Unity name (`"V"`, `"F12"`). |
| <code><a href="#color"><b>color</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | <code><a href="#widget-class">Widget</a></code> | A color field showing its `#rrggbb` code; clicking the code opens a color picker. |
| <code><a href="#input"><b>input</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | <code><a href="#widget-class">Widget</a></code> | A one-line text field; reports on Enter or when it loses focus. |
| <code><a href="#image"><b>image</b></a>(src: str)</code> | <code><a href="#widget-class">Widget</a></code> | An image from the game's UI files. |
| <code><a href="#row"><b>row</b></a>(*widgets: <a href="#widget-class">Widget</a>, align: str = 'start')</code> | <code><a href="#widget-class">Widget</a></code> | Widgets side by side. |
| <code><a href="#column"><b>column</b></a>(*widgets: <a href="#widget-class">Widget</a>)</code> | <code><a href="#widget-class">Widget</a></code> | Widgets stacked. |
| <code><a href="#group"><b>group</b></a>(*widgets: <a href="#widget-class">Widget</a>)</code> | <code><a href="#widget-class">Widget</a></code> | Widgets stacked in a framed box, one entry of a list. |
| <code><a href="#table"><b>table</b></a>(headers: list[str], rows: list[list[str]])</code> | <code><a href="#widget-class">Widget</a></code> | A table of strings. |
| <code><a href="#entry"><b>entry</b></a>(title: str, *lines: str, buttons: list[tuple] = (), badge: str &#124; None = None, tone: str = 'neutral', author: str &#124; None = None, version: str &#124; None = None)</code> | <code><a href="#widget-class">Widget</a></code> | One entry of a list: a framed box with a heading, lines of text and small buttons. |
| <code><a href="#settings_form"><b>settings_form</b></a>()</code> | <code>list[<a href="#widget-class">Widget</a>]</code> | Widgets for every setting the calling plugin declares (`settings.add` or plugin.yml), the same form the Mods menu shows. |
| <code><a href="#tab"><b>tab</b></a>(label: str, *widgets: <a href="#widget-class">Widget</a>)</code> | <code><a href="#widget-class">Widget</a></code> | One tab of a page's `tabs` (the builder's `p.tabs(...)`). |
| <code><a href="#page"><b>page</b></a>(name: str, title: str &#124; None = None)</code> | <code>Callable[[<a href="#builder">Builder</a>], <a href="#builder">Builder</a>]</code> | Decorator: `fn(p)` builds the page `name`. |
| <code><a href="#open"><b>open</b></a>(name: str)</code> | <code>None</code> | Show the page `name` of the calling plugin. |
| <code><a href="#refresh"><b>refresh</b></a>(name: str)</code> | <code>None</code> | Run the builder of the calling plugin's page `name` again if it is open. |
| <code><a href="#close"><b>close</b></a>(name: str)</code> | <code>None</code> | Close the page `name` if it is open (back to the launcher). |
| <code><a href="#popup"><b>popup</b></a>(title: str, text: str, buttons: tuple[str, ...] = ('OK',), on_result: Callable[[str], None] &#124; None = None)</code> | <code>None</code> | A modal popup. |
| <code><a href="#toast"><b>toast</b></a>(text: str, header: str = '', seconds: float = 4)</code> | <code>None</code> | A short notification in the corner of the screen. |
| <code><a href="#panel"><b>panel</b></a>(name: str, html: str, css: str = '', anchor: str = 'top-right')</code> | <code><a href="#panel-class">Panel</a></code> | Raw HTML in a corner of the screen. |
| <code><a href="#on_js"><b>on_js</b></a>(evt: str, fn: Callable[[object], None] &#124; None = None)</code> | <code>Callable</code> | Handle `evt` sent by this plugin's panels and scripts (decorator or call). |
| <code><a href="#script"><b>script</b></a>(path: str)</code> | <code><a href="#scripthandle-class">ScriptHandle</a></code> | Load `path` (a .js file inside the plugin folder) into the game page. |
| <code><a href="#nameplate"><b>nameplate</b></a>(unit_id: int, text: str, color: str &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, size: float &#124; <a href="#settingbinding-class">SettingBinding</a> = 1.0, name_suffix: bool = False, spacing: float &#124; <a href="#settingbinding-class">SettingBinding</a> = 16)</code> | <code><a href="#nameplate-class">Nameplate</a></code> | A text label above `unit_id`; one per unit for each plugin. |
| <code><a href="#nameplates"><b>nameplates</b></a>(unit: int &#124; None = None)</code> | <code>list[<a href="#nameplate-class">Nameplate</a>]</code> | The calling plugin's labels the game still shows, or only the one on `unit`. |
| <code><a href="#world_text"><b>world_text</b></a>(x: float, z: float, text: str, color: str &#124; None = None, size: float = 1.0)</code> | <code><a href="#nameplate-class">Nameplate</a></code> | A text label at map point <code>(x,&nbsp;z)</code>. |

<a id="state"></a>

<div class="api-signature" markdown="1">

```python
# A State holding value.
def state(value: object) -> State
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>value</code> | <code>object</code> | required | The value it starts with. |

```python
from proleak import ui

speed = ui.state(2.0)

def reset():
    speed.value = 2.0                   # the slider follows

@ui.page("options")
def options(p):
    p.add(ui.slider("Speed", 1, 5, step=0.5, bind=speed), ui.button("Reset", on_click=reset))
```

</details>

---

<a id="setting"></a>

<div class="api-signature" markdown="1">

```python
# Bind a widget to the plugin setting key.
def setting(key: str) -> SettingBinding
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>key</code> | <code>str</code> | required | The setting's key, as [settings.add](API-Plugin-settings#add) declared it. |

```python
from proleak import settings, ui

settings.add("enabled", True, label="Show names")

@ui.page("options")
def options(p):
    p.add(ui.toggle("Show names", bind=ui.setting("enabled")))
```

</details>

---

<a id="text"></a>

<div class="api-signature" markdown="1">

```python
# A line of text.
def text(s: str) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>s</code> | <code>str</code> | required | The text. |

</details>

---

<a id="heading"></a>

<div class="api-signature" markdown="1">

```python
# A section heading.
def heading(s: str) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>s</code> | <code>str</code> | required | The heading's text. |

</details>

---

<a id="button"></a>

<div class="api-signature" markdown="1">

```python
# A button.
def button(
    label: str,
    on_click: Callable[[], None] | None = None,
    style: str = 'standard',
    tone: str | None = None,
) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The button's text. |
| <code>on_click</code> | <code>Callable[[], None] &#124; None</code> | <code>None</code> | Called without arguments when the player clicks it. |
| <code>style</code> | <code>str</code> | <code>'standard'</code> | `standard`, `emphasized` or `text` (the game's menu buttons), or `small` (a compact button for lists). |
| <code>tone</code> | <code>str &#124; None</code> | <code>None</code> | A small button's tone: `primary` (the game's gold button, for the main action), `quiet` (dimmed, for secondary actions) or `danger` (red, for an action that removes something). None: the plain small button. |

```python
from proleak import ui

def save():
    ui.toast("Saved")

@ui.page("tools")
def tools(p):
    p.add(ui.button("Save", on_click=save, style="emphasized"),
          ui.button("Close", on_click=lambda: ui.close("tools"), style="small", tone="quiet"))
```

</details>

---

<a id="toggle"></a>

<div class="api-signature" markdown="1">

```python
# An On/Off toggle, like the game options.
def toggle(
    label: str,
    bind: State | SettingBinding | None = None,
    on_change: Callable[[bool], None] | None = None,
) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[bool], None] &#124; None</code> | <code>None</code> | Called with the new value (True or False) when the player changes it. |

```python
from proleak import log, ui

@ui.page("options")
def options(p):
    p.add(ui.toggle("Sounds", on_change=lambda value: log.info(f"sounds: {value}")))
```

</details>

---

<a id="slider"></a>

<div class="api-signature" markdown="1">

```python
# A number slider from min to max.
def slider(
    label: str,
    min: float,
    max: float,
    step: float = 1,
    bind: State | SettingBinding | None = None,
    on_change: Callable[[float], None] | None = None,
) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>min</code> | <code>float</code> | required | The lowest value. |
| <code>max</code> | <code>float</code> | required | The highest value. |
| <code>step</code> | <code>float</code> | <code>1</code> | The step between two values. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[float], None] &#124; None</code> | <code>None</code> | Called with the new value (a number) when the player changes it. |

```python
from proleak import ui

@ui.page("options")
def options(p):
    p.add(ui.slider("Size", 0.5, 3, step=0.1, bind=ui.setting("size")))
```

</details>

---

<a id="choice"></a>

<div class="api-signature" markdown="1">

```python
# A drop-down of options.
def choice(
    label: str,
    options: list[str],
    bind: State | SettingBinding | None = None,
    on_change: Callable[[str], None] | None = None,
) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>options</code> | <code>list[str]</code> | required | The options, as strings. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[str], None] &#124; None</code> | <code>None</code> | Called with the new value (the chosen option) when the player changes it. |

```python
from proleak import ui

@ui.page("options")
def options(p):
    p.add(ui.choice("Mode", ["fast", "full"], on_change=lambda mode: ui.toast(f"Mode: {mode}")))
```

</details>

---

<a id="multi"></a>

<div class="api-signature" markdown="1">

```python
# A drop-down where any number of options can be ticked; its value is the
# list of ticked options.
def multi(
    label: str,
    options: list[str],
    bind: State | SettingBinding | None = None,
    on_change: Callable[[list[str]], None] | None = None,
) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>options</code> | <code>list[str]</code> | required | The options, as strings. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[list[str]], None] &#124; None</code> | <code>None</code> | Called with the new value (the list of ticked options) when the player changes it. |

```python
from proleak import ui

@ui.page("options")
def options(p):
    p.add(ui.multi("Lanes", ["left", "middle", "right"], bind=ui.setting("lanes")))
```

</details>

---

<a id="key"></a>

<div class="api-signature" markdown="1">

```python
# A key binding: click it, then press a key; its value is the key's Unity
# name ("V", "F12"). Escape cancels.
def key(
    label: str,
    bind: State | SettingBinding | None = None,
    on_change: Callable[[str], None] | None = None,
) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[str], None] &#124; None</code> | <code>None</code> | Called with the new value (the key's Unity name) when the player changes it. |

```python
from proleak import ui

@ui.page("options")
def options(p):
    p.add(ui.key("Show key", bind=ui.setting("show_key")))
```

</details>

---

<a id="color"></a>

<div class="api-signature" markdown="1">

```python
# A color field showing its #rrggbb code; clicking the code opens a color
# picker.
def color(
    label: str,
    bind: State | SettingBinding | None = None,
    on_change: Callable[[str], None] | None = None,
) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[str], None] &#124; None</code> | <code>None</code> | Called with the new value (`#rrggbb`) when the player changes it. |

```python
from proleak import ui

@ui.page("options")
def options(p):
    p.add(ui.color("Tint", bind=ui.setting("tint")))
```

</details>

---

<a id="input"></a>

<div class="api-signature" markdown="1">

```python
# A one-line text field; reports on Enter or when it loses focus.
def input(
    label: str,
    bind: State | SettingBinding | None = None,
    on_change: Callable[[str], None] | None = None,
) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[str], None] &#124; None</code> | <code>None</code> | Called with the new value (the text) when the player changes it. |

```python
from proleak import chat, ui

@ui.page("options")
def options(p):
    p.add(ui.input("Say", on_change=chat.say))
```

</details>

---

<a id="image"></a>

<div class="api-signature" markdown="1">

```python
# An image from the game's UI files.
def image(src: str) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>src</code> | <code>str</code> | required | A path of the game's UI files, such as `hud/img/icons/Gold.png`. |

</details>

---

<a id="row"></a>

<div class="api-signature" markdown="1">

```python
# Widgets side by side.
def row(*widgets: Widget, align: str = 'start') -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>*widgets</code> | <code><a href="#widget-class">Widget</a></code> | any number | The widgets, in order. |
| <code>align</code> | <code>str</code> | <code>'start'</code> | `"start"` lines them up from the left, `"end"` against the right, `"split"` from the left with the last one against the right. |

```python
from proleak import ui, world

@ui.page("stats")
def stats(p):
    you = world.player()
    p.add(ui.row(ui.text(f"{you.gold if you else 0} gold"),
                 ui.button("Refresh", on_click=lambda: ui.refresh("stats"), style="small"),
                 align="split"))
```

</details>

---

<a id="column"></a>

<div class="api-signature" markdown="1">

```python
# Widgets stacked.
def column(*widgets: Widget) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>*widgets</code> | <code><a href="#widget-class">Widget</a></code> | any number | The widgets, in order. |

</details>

---

<a id="group"></a>

<div class="api-signature" markdown="1">

```python
# Widgets stacked in a framed box, one entry of a list.
def group(*widgets: Widget) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>*widgets</code> | <code><a href="#widget-class">Widget</a></code> | any number | The widgets, in order. |

```python
from proleak import ui

@ui.page("history")
def history(p):
    p.add(ui.group(ui.heading("Wave 5"), ui.text("Leaked 12%")),
          ui.group(ui.heading("Wave 6"), ui.text("Held")))
```

</details>

---

<a id="table"></a>

<div class="api-signature" markdown="1">

```python
# A table of strings.
def table(headers: list[str], rows: list[list[str]]) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>headers</code> | <code>list[str]</code> | required | The column headings. |
| <code>rows</code> | <code>list[list[str]]</code> | required | The rows, each a list of cells, as strings. |

```python
from proleak import data, ui

@ui.page("waves")
def waves(p):
    p.add(ui.table(["Wave", "Name", "Units"], [[w.number, w.name, w.count] for w in data.waves()]))
```

</details>

---

<a id="entry"></a>

<div class="api-signature" markdown="1">

```python
# One entry of a list: a framed box with a heading, lines of text and small
# buttons.
def entry(
    title: str,
    *lines: str,
    buttons: list[tuple] = (),
    badge: str | None = None,
    tone: str = 'neutral',
    author: str | None = None,
    version: str | None = None,
) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

`author` and `version` close the entry as "By author (vversion)".

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>title</code> | <code>str</code> | required | The entry's heading. |
| <code>*lines</code> | <code>str</code> | any number | Lines of text under the heading; empty lines are left out. |
| <code>buttons</code> | <code>list[tuple]</code> | <code>()</code> | Small buttons, as <code>(label,&nbsp;on&#95;click)</code> or <code>(label,&nbsp;on&#95;click,&nbsp;tone)</code> with `tone` `primary` or `quiet`, as for [button](API-User-interface#button). |
| <code>badge</code> | <code>str &#124; None</code> | <code>None</code> | A short status shown small beside the title. None: no badge. |
| <code>tone</code> | <code>str</code> | <code>'neutral'</code> | The badge's colour: `neutral`, `good` (green), `bad` (red) or `busy` (amber). |
| <code>author</code> | <code>str &#124; None</code> | <code>None</code> | Closes the entry as "By author"; None leaves it out. |
| <code>version</code> | <code>str &#124; None</code> | <code>None</code> | Added as "(vversion)" after the author. |

```python
from proleak import ui

@ui.page("saves")
def saves(p):
    for name in ("first", "second"):
        p.add(ui.entry(name.title(), "Saved after wave 10", badge="ok", tone="good",
                       buttons=[("Load", lambda n=name: ui.toast(f"Loading {n}"), "primary")]))
```

</details>

---

<a id="settings_form"></a>

<div class="api-signature" markdown="1">

```python
# Widgets for every setting the calling plugin declares (settings.add or
# plugin.yml), the same form the Mods menu shows. Changes are validated and
# saved like settings.set.
def settings_form() -> list[Widget]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import ui

@ui.page("settings", title="My plugin")
def settings_page(p):
    p.add(ui.heading("Settings"), *ui.settings_form())
```

</details>

---

<a id="tab"></a>

<div class="api-signature" markdown="1">

```python
# One tab of a page's tabs (the builder's p.tabs(...)).
def tab(label: str, *widgets: Widget) -> Widget
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The tab's title. |
| <code>*widgets</code> | <code><a href="#widget-class">Widget</a></code> | any number | The tab's content. |

```python
from proleak import ui

@ui.page("stats")
def stats(p):
    p.tabs(ui.tab("Waves", ui.text("Nothing leaked yet")),
           ui.tab("Settings", *ui.settings_form()))
```

</details>

---

<a id="page"></a>

<div class="api-signature" markdown="1">

```python
# Decorator: fn(p) builds the page name. Open it with open or a menu item.
def page(name: str, title: str | None = None) -> Callable[[Builder], Builder]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The page's name within the plugin; registering it again replaces its builder. |
| <code>title</code> | <code>str &#124; None</code> | <code>None</code> | The title the page shows. None: `name`. |

```python
from proleak import ui, world

@ui.page("overview", title="Overview")
def overview(p):
    you = world.player()
    p.add(ui.heading("Your lane"),
          ui.text(f"{you.value} value" if you else "Not in a game"),
          ui.button("Refresh", on_click=lambda: ui.refresh("overview")))

ui.main_menu.add("Overview", page="overview")
```

</details>

---

<a id="open"></a>

<div class="api-signature" markdown="1">

```python
# Show the page name of the calling plugin.
def open(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The page's name, as [page](API-User-interface#page) registered it. |

```python
from proleak import input, ui

@input.key("F6")
def show(ev):
    ui.open("overview")
```

</details>

---

<a id="refresh"></a>

<div class="api-signature" markdown="1">

```python
# Run the builder of the calling plugin's page name again if it is open.
def refresh(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The page's name, as [page](API-User-interface#page) registered it. |

```python
from proleak import on, ui

@on("wave.ended")
def update(ev):
    ui.refresh("overview")              # does nothing while it is closed
```

</details>

---

<a id="close"></a>

<div class="api-signature" markdown="1">

```python
# Close the page name if it is open (back to the launcher).
def close(name: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The page's name, as [page](API-User-interface#page) registered it. |

</details>

---

<a id="popup"></a>

<div class="api-signature" markdown="1">

```python
# A modal popup.
def popup(
    title: str,
    text: str,
    buttons: tuple[str, ...] = ('OK',),
    on_result: Callable[[str], None] | None = None,
) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>title</code> | <code>str</code> | required | The popup's title. |
| <code>text</code> | <code>str</code> | required | Its text. |
| <code>buttons</code> | <code>tuple[str, ...]</code> | <code>('OK',)</code> | The buttons' labels, in order. |
| <code>on_result</code> | <code>Callable[[str], None] &#124; None</code> | <code>None</code> | Called with the clicked button's label. None: nothing is called. |

```python
from proleak import ui

def answered(label):
    if label == "Yes":
        ui.toast("Cleared")

ui.popup("Reset?", "Clear all names?", buttons=("Yes", "No"), on_result=answered)
```

</details>

---

<a id="toast"></a>

<div class="api-signature" markdown="1">

```python
# A short notification in the corner of the screen.
def toast(text: str, header: str = '', seconds: float = 4) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The notification's text. |
| <code>header</code> | <code>str</code> | <code>''</code> | A title above the text; empty shows none. |
| <code>seconds</code> | <code>float</code> | <code>4</code> | How long it shows. |

```python
from proleak import on, ui

@on("wave.started")
def announce(ev):
    ui.toast(ev.info.name, header=f"Wave {ev.wave}", seconds=6)
```

</details>

---

<a id="panel"></a>

<div class="api-signature" markdown="1">

```python
# Raw HTML in a corner of the screen. Elements with data-proleak-evt call
# on_js handlers.
def panel(name: str, html: str, css: str = '', anchor: str = 'top-right') -> Panel
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The panel's name within the plugin; the same name again updates that panel. |
| <code>html</code> | <code>str</code> | required | The panel's HTML. |
| <code>css</code> | <code>str</code> | <code>''</code> | CSS for the panel's HTML. |
| <code>anchor</code> | <code>str</code> | <code>'top-right'</code> | Where it sits: `top-left`, `top-right`, `bottom-left`, `bottom-right` or `center`. |

```python
from proleak import ui

hud = ui.panel("score", '<b>Score</b> <button data-proleak-evt="reset">Reset</button>',
               css="button { color: gold; }", anchor="top-left")

@ui.on_js("reset")
def reset(data):
    hud.send("score", 0)
```

</details>

---

<a id="on_js"></a>

<div class="api-signature" markdown="1">

```python
# Handle evt sent by this plugin's panels and scripts (decorator or call).
def on_js(evt: str, fn: Callable[[object], None] | None = None) -> Callable
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>evt</code> | <code>str</code> | required | The event's name, as the panel's `data-proleak-evt` or a script sends it. |
| <code>fn</code> | <code>Callable[[object], None] &#124; None</code> | <code>None</code> | Called with the event's data. None: `on_js` returns a decorator. |

```python
from proleak import log, ui

@ui.on_js("picked")
def picked(data):
    log.info(f"the panel sent {data}")
```

</details>

---

<a id="script"></a>

<div class="api-signature" markdown="1">

```python
# Load path (a .js file inside the plugin folder) into the game page.
def script(path: str) -> ScriptHandle
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | The `.js` file's path in the plugin's folder. |

```python
from proleak import ui

overlay = ui.script("ui/overlay.js")    # a file of the plugin's folder
```

</details>

---

<a id="nameplate"></a>

<div class="api-signature" markdown="1">

```python
# A text label above unit_id; one per unit for each plugin.
def nameplate(
    unit_id: int,
    text: str,
    color: str | SettingBinding | None = None,
    size: float | SettingBinding = 1.0,
    name_suffix: bool = False,
    spacing: float | SettingBinding = 16,
) -> Nameplate
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

Calling it again for the same unit updates that label's text and style and returns it. The
label scales with the unit's health bar as the camera zooms. With `name_suffix`, the unit
fighting for a placed fighter in a wave counts as that fighter.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_id</code> | <code>int</code> | required | The unit's id. |
| <code>text</code> | <code>str</code> | required | The label's text. |
| <code>color</code> | <code>str &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | Its colour as `"#rrggbb"`, or a [setting](API-User-interface#setting) it follows. None: white. |
| <code>size</code> | <code>float &#124; <a href="#settingbinding-class">SettingBinding</a></code> | <code>1.0</code> | Its size against the default, or a [setting](API-User-interface#setting) it follows. |
| <code>name_suffix</code> | <code>bool</code> | <code>False</code> | True also shows the text in brackets after the unit's name when the player selects it. |
| <code>spacing</code> | <code>float &#124; <a href="#settingbinding-class">SettingBinding</a></code> | <code>16</code> | The gap between the top of the health bar and the bottom of the label, in the bar's own pixels (negative moves it down onto the bar), or a [setting](API-User-interface#setting) it follows. |

```python
from proleak import on, ui

@on("unit.built")
def tier(ev):
    if ev.player.is_local:
        ui.nameplate(ev.unit, f"T{ev.info.tier}", color="#ffd700", name_suffix=True)
```

</details>

---

<a id="nameplates"></a>

<div class="api-signature" markdown="1">

```python
# The calling plugin's labels the game still shows, or only the one on unit.
def nameplates(unit: int | None = None) -> list[Nameplate]
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code>int &#124; None</code> | <code>None</code> | A unit's id. None: every label of the plugin. |

```python
from proleak import on, ui

@on("wave.ended")
def clear(ev):
    for plate in ui.nameplates():
        plate.remove()
```

</details>

---

<a id="world_text"></a>

<div class="api-signature" markdown="1">

```python
# A text label at map point (x, z). Returns a Nameplate.
def world_text(
    x: float,
    z: float,
    text: str,
    color: str | None = None,
    size: float = 1.0,
) -> Nameplate
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |
| <code>text</code> | <code>str</code> | required | The label's text. |
| <code>color</code> | <code>str &#124; None</code> | <code>None</code> | Its colour as `"#rrggbb"`. None: white. |
| <code>size</code> | <code>float</code> | <code>1.0</code> | Its size against the default. |

```python
from proleak import on, ui

@on("ping.received")
def label(ev):
    ui.world_text(ev.x, ev.z, ev.player.name, color="#ffd700")
```

</details>

## Values

| Value | Type | Description |
|---|---|---|
| <a id="builder"></a><code><b>Builder</b></code> | <code>type</code> | A page builder: it gets the [Page](API-User-interface#page-class) and adds its widgets. |
| <a id="main_menu"></a><code><b>main_menu</b></code> <sub>read-only</sub> | <code><a href="#menu-class">Menu</a></code> | The game's main menu. |
| <a id="game_menu"></a><code><b>game_menu</b></code> <sub>read-only</sub> | <code><a href="#menu-class">Menu</a></code> | The menu Escape opens in a game. |
| <a id="unit_menu"></a><code><b>unit_menu</b></code> <sub>read-only</sub> | <code><a href="#unitmenu-class">UnitMenu</a></code> | The menu a right-click on a unit opens. |

---

[Previous: Timers](API-Timers) | [Next: World](API-World)
