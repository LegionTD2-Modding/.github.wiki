# User interface

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;ui</code> |

Game UI: menu entries, pages built from widgets, popups and toasts, and raw HTML panels.

## Classes

| Class | |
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

## Functions

| Returns | Function | |
|---|---|---|
| <code><a href="#state-class">State</a></code> | <code><a href="#state"><b>state</b></a>(value: object)</code> | A [State](API-User-interface#state-class) holding `value`. |
| <code><a href="#settingbinding-class">SettingBinding</a></code> | <code><a href="#setting"><b>setting</b></a>(key: str)</code> | Bind a widget to the plugin setting `key`. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#text"><b>text</b></a>(s: str)</code> | A line of text. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#heading"><b>heading</b></a>(s: str)</code> | A section heading. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#button"><b>button</b></a>(label: str, on_click: Callable[[], None] &#124; None = None, style: str = 'standard', tone: str &#124; None = None)</code> | A button; `style` is `standard`, `emphasized` or `text` (the game's menu buttons), or `small` (a compact button for lists). |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#toggle"><b>toggle</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[bool], None] &#124; None = None)</code> | An On/Off toggle, like the game options. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#slider"><b>slider</b></a>(label: str, min: float, max: float, step: float = 1, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[float], None] &#124; None = None)</code> | A number slider from `min` to `max`. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#choice"><b>choice</b></a>(label: str, options: list[str], bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | A drop-down of `options` (strings). |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#multi"><b>multi</b></a>(label: str, options: list[str], bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[list[str]], None] &#124; None = None)</code> | A drop-down where any number of `options` (strings) can be ticked; its value is the list of ticked options. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#key"><b>key</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | A key binding: click it, then press a key; its value is the key's Unity name (`"V"`, `"F12"`). |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#color"><b>color</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | A color field showing its `#rrggbb` code; clicking the code opens a color picker. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#input"><b>input</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | A one-line text field; reports on Enter or when it loses focus. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#image"><b>image</b></a>(src: str)</code> | An image from the game's UI files (for example `hud/img/icons/Gold.png`). |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#row"><b>row</b></a>(*widgets: <a href="#widget-class">Widget</a>, align: str = 'start')</code> | Widgets side by side: from the left (`align="start"`), against the right (`"end"`), or from the left with the last one against the right (`"split"`). |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#column"><b>column</b></a>(*widgets: <a href="#widget-class">Widget</a>)</code> | Widgets stacked. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#group"><b>group</b></a>(*widgets: <a href="#widget-class">Widget</a>)</code> | Widgets stacked in a framed box, one entry of a list. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#table"><b>table</b></a>(headers: list[str], rows: list[list[str]])</code> | A table of strings. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#entry"><b>entry</b></a>(title: str, *lines: str, buttons: list[tuple] = (), badge: str &#124; None = None, tone: str = 'neutral', author: str &#124; None = None, version: str &#124; None = None)</code> | One entry of a list: a framed box with a heading, lines of text and small buttons. |
| <code>list[<a href="#widget-class">Widget</a>]</code> | <code><a href="#settings_form"><b>settings_form</b></a>()</code> | Widgets for every setting the calling plugin declares (`settings.add` or plugin.yml), the same form the Mods menu shows. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#tab"><b>tab</b></a>(label: str, *widgets: <a href="#widget-class">Widget</a>)</code> | One tab of a page's `tabs` (the builder's `p.tabs(...)`). |
| <code>Callable[[<a href="#builder">Builder</a>], <a href="#builder">Builder</a>]</code> | <code><a href="#page"><b>page</b></a>(name: str, title: str &#124; None = None)</code> | Decorator: `fn(p)` builds the page `name`. |
| <code>None</code> | <code><a href="#open"><b>open</b></a>(name: str)</code> | Show the page `name` of the calling plugin. |
| <code>None</code> | <code><a href="#refresh"><b>refresh</b></a>(name: str)</code> | Run the builder of the calling plugin's page `name` again if it is open. |
| <code>None</code> | <code><a href="#close"><b>close</b></a>(name: str)</code> | Close the page `name` if it is open (back to the launcher). |
| <code>None</code> | <code><a href="#popup"><b>popup</b></a>(title: str, text: str, buttons: tuple[str, ...] = ('OK',), on_result: Callable[[str], None] &#124; None = None)</code> | A modal popup; `on_result(label)` gets the clicked button's label. |
| <code>None</code> | <code><a href="#toast"><b>toast</b></a>(text: str, header: str = '', seconds: float = 4)</code> | A short notification in the corner of the screen. |
| <code><a href="#panel-class">Panel</a></code> | <code><a href="#panel"><b>panel</b></a>(name: str, html: str, css: str = '', anchor: str = 'top-right')</code> | Raw HTML in a corner of the screen. |
| <code>Callable</code> | <code><a href="#on_js"><b>on_js</b></a>(evt: str, fn: Callable[[object], None] &#124; None = None)</code> | Handle `evt` sent by this plugin's panels and scripts (decorator or call). |
| <code><a href="#scripthandle-class">ScriptHandle</a></code> | <code><a href="#script"><b>script</b></a>(path: str)</code> | Load `path` (a .js file inside the plugin folder) into the game page. |
| <code><a href="#nameplate-class">Nameplate</a></code> | <code><a href="#nameplate"><b>nameplate</b></a>(unit_id: int, text: str, color: str &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, size: float &#124; <a href="#settingbinding-class">SettingBinding</a> = 1.0, name_suffix: bool = False, spacing: float &#124; <a href="#settingbinding-class">SettingBinding</a> = 16)</code> | A text label above `unit_id`; one per unit for each plugin. |
| <code>list[<a href="#nameplate-class">Nameplate</a>]</code> | <code><a href="#nameplates"><b>nameplates</b></a>(unit: int &#124; None = None)</code> | The calling plugin's labels the game still shows, or only the one on `unit`. |
| <code><a href="#nameplate-class">Nameplate</a></code> | <code><a href="#world_text"><b>world_text</b></a>(x: float, z: float, text: str, color: str &#124; None = None, size: float = 1.0)</code> | A text label at map point <code>(x,&nbsp;z)</code>. |

## Values

| Type | Value | |
|---|---|---|
| <code>type</code> | <code><a href="#builder"><b>Builder</b></a></code> | A page builder: it gets the [Page](API-User-interface#page-class) and adds its widgets. |
| <code><a href="#menu-class">Menu</a></code> | <code><a href="#main_menu"><b>main_menu</b></a></code> <sub>read-only</sub> | The game's main menu. |
| <code><a href="#menu-class">Menu</a></code> | <code><a href="#game_menu"><b>game_menu</b></a></code> <sub>read-only</sub> | The menu Escape opens in a game. |
| <code><a href="#unitmenu-class">UnitMenu</a></code> | <code><a href="#unit_menu"><b>unit_menu</b></a></code> <sub>read-only</sub> | The menu a right-click on a unit opens. |

## Detailed description

Pages are drawn by the game's own React and components. Everything a plugin creates is
removed when it unloads.

## Function documentation

<a id="state"></a>

### state

<pre><b>state</b>(value: object) -&gt; <a href="#state-class">State</a></pre>

A [State](API-User-interface#state-class) holding `value`.

<a id="setting"></a>

### setting

<pre><b>setting</b>(key: str) -&gt; <a href="#settingbinding-class">SettingBinding</a></pre>

Bind a widget to the plugin setting `key`.

<a id="text"></a>

### text

<pre><b>text</b>(s: str) -&gt; <a href="#widget-class">Widget</a></pre>

A line of text.

<a id="heading"></a>

### heading

<pre><b>heading</b>(s: str) -&gt; <a href="#widget-class">Widget</a></pre>

A section heading.

<a id="button"></a>

### button

<pre><b>button</b>(label: str, on_click: Callable[[], None] | None = None, style: str = 'standard', tone: str | None = None) -&gt; <a href="#widget-class">Widget</a></pre>

A button; `style` is `standard`, `emphasized` or `text` (the game's menu buttons), or
`small` (a compact button for lists). A small button's `tone` is `primary` (the game's gold
button, for the main action), `quiet` (dimmed, for secondary actions) or `danger` (red, for
an action that removes something).

<a id="toggle"></a>

### toggle

<pre><b>toggle</b>(label: str, bind: <a href="#state-class">State</a> | <a href="#settingbinding-class">SettingBinding</a> | None = None, on_change: Callable[[bool], None] | None = None) -&gt; <a href="#widget-class">Widget</a></pre>

An On/Off toggle, like the game options. `bind` is a [state](API-User-interface#state) or [setting](API-User-interface#setting).

<a id="slider"></a>

### slider

<pre><b>slider</b>(label: str, min: float, max: float, step: float = 1, bind: <a href="#state-class">State</a> | <a href="#settingbinding-class">SettingBinding</a> | None = None, on_change: Callable[[float], None] | None = None) -&gt; <a href="#widget-class">Widget</a></pre>

A number slider from `min` to `max`.

<a id="choice"></a>

### choice

<pre><b>choice</b>(label: str, options: list[str], bind: <a href="#state-class">State</a> | <a href="#settingbinding-class">SettingBinding</a> | None = None, on_change: Callable[[str], None] | None = None) -&gt; <a href="#widget-class">Widget</a></pre>

A drop-down of `options` (strings).

<a id="multi"></a>

### multi

<pre><b>multi</b>(label: str, options: list[str], bind: <a href="#state-class">State</a> | <a href="#settingbinding-class">SettingBinding</a> | None = None, on_change: Callable[[list[str]], None] | None = None) -&gt; <a href="#widget-class">Widget</a></pre>

A drop-down where any number of `options` (strings) can be ticked; its value is the list of
ticked options.

<a id="key"></a>

### key

<pre><b>key</b>(label: str, bind: <a href="#state-class">State</a> | <a href="#settingbinding-class">SettingBinding</a> | None = None, on_change: Callable[[str], None] | None = None) -&gt; <a href="#widget-class">Widget</a></pre>

A key binding: click it, then press a key; its value is the key's Unity name (`"V"`,
`"F12"`). Escape cancels.

<a id="color"></a>

### color

<pre><b>color</b>(label: str, bind: <a href="#state-class">State</a> | <a href="#settingbinding-class">SettingBinding</a> | None = None, on_change: Callable[[str], None] | None = None) -&gt; <a href="#widget-class">Widget</a></pre>

A color field showing its `#rrggbb` code; clicking the code opens a color picker.

<a id="input"></a>

### input

<pre><b>input</b>(label: str, bind: <a href="#state-class">State</a> | <a href="#settingbinding-class">SettingBinding</a> | None = None, on_change: Callable[[str], None] | None = None) -&gt; <a href="#widget-class">Widget</a></pre>

A one-line text field; reports on Enter or when it loses focus.

<a id="image"></a>

### image

<pre><b>image</b>(src: str) -&gt; <a href="#widget-class">Widget</a></pre>

An image from the game's UI files (for example `hud/img/icons/Gold.png`).

<a id="row"></a>

### row

<pre><b>row</b>(*widgets: <a href="#widget-class">Widget</a>, align: str = 'start') -&gt; <a href="#widget-class">Widget</a></pre>

Widgets side by side: from the left (`align="start"`), against the right (`"end"`), or
from the left with the last one against the right (`"split"`).

<a id="column"></a>

### column

<pre><b>column</b>(*widgets: <a href="#widget-class">Widget</a>) -&gt; <a href="#widget-class">Widget</a></pre>

Widgets stacked.

<a id="group"></a>

### group

<pre><b>group</b>(*widgets: <a href="#widget-class">Widget</a>) -&gt; <a href="#widget-class">Widget</a></pre>

Widgets stacked in a framed box, one entry of a list.

<a id="table"></a>

### table

<pre><b>table</b>(headers: list[str], rows: list[list[str]]) -&gt; <a href="#widget-class">Widget</a></pre>

A table of strings.

<a id="entry"></a>

### entry

<pre><b>entry</b>(title: str, *lines: str, buttons: list[tuple] = (), badge: str | None = None, tone: str = 'neutral', author: str | None = None, version: str | None = None) -&gt; <a href="#widget-class">Widget</a></pre>

One entry of a list: a framed box with a heading, lines of text and small buttons.

`buttons` is a list of <code>(label,&nbsp;on&#95;click)</code> pairs, or <code>(label,&nbsp;on&#95;click,&nbsp;button&#95;tone)</code> with
`primary` or `quiet` as for [button](API-User-interface#button). Empty lines are left out. `badge`
is a short status shown small beside the title, coloured by `tone`: `neutral`, `good`
(green), `bad` (red) or `busy` (amber). `author` and `version` close the entry as
"By author (vversion)".

<a id="settings_form"></a>

### settings_form

<pre><b>settings_form</b>() -&gt; list[<a href="#widget-class">Widget</a>]</pre>

Widgets for every setting the calling plugin declares (`settings.add` or plugin.yml), the
same form the Mods menu shows. Changes are validated and saved like `settings.set`.

<a id="tab"></a>

### tab

<pre><b>tab</b>(label: str, *widgets: <a href="#widget-class">Widget</a>) -&gt; <a href="#widget-class">Widget</a></pre>

One tab of a page's `tabs` (the builder's `p.tabs(...)`).

<a id="page"></a>

### page

<pre><b>page</b>(name: str, title: str | None = None) -&gt; Callable[[<a href="#builder">Builder</a>], <a href="#builder">Builder</a>]</pre>

Decorator: `fn(p)` builds the page `name`. Open it with [open](API-User-interface#open) or a menu item.

<a id="open"></a>

### open

<pre><b>open</b>(name: str) -&gt; None</pre>

Show the page `name` of the calling plugin.

<a id="refresh"></a>

### refresh

<pre><b>refresh</b>(name: str) -&gt; None</pre>

Run the builder of the calling plugin's page `name` again if it is open.

<a id="close"></a>

### close

<pre><b>close</b>(name: str) -&gt; None</pre>

Close the page `name` if it is open (back to the launcher).

<a id="popup"></a>

### popup

<pre><b>popup</b>(title: str, text: str, buttons: tuple[str, ...] = ('OK',), on_result: Callable[[str], None] | None = None) -&gt; None</pre>

A modal popup; `on_result(label)` gets the clicked button's label.

<a id="toast"></a>

### toast

<pre><b>toast</b>(text: str, header: str = '', seconds: float = 4) -&gt; None</pre>

A short notification in the corner of the screen.

<a id="panel"></a>

### panel

<pre><b>panel</b>(name: str, html: str, css: str = '', anchor: str = 'top-right') -&gt; <a href="#panel-class">Panel</a></pre>

Raw HTML in a corner of the screen. Elements with `data-proleak-evt` call [on_js](API-User-interface#on_js) handlers.

<a id="on_js"></a>

### on_js

<pre><b>on_js</b>(evt: str, fn: Callable[[object], None] | None = None) -&gt; Callable</pre>

Handle `evt` sent by this plugin's panels and scripts (decorator or call).

<a id="script"></a>

### script

<pre><b>script</b>(path: str) -&gt; <a href="#scripthandle-class">ScriptHandle</a></pre>

Load `path` (a .js file inside the plugin folder) into the game page.

<a id="nameplate"></a>

### nameplate

<pre><b>nameplate</b>(unit_id: int, text: str, color: str | <a href="#settingbinding-class">SettingBinding</a> | None = None, size: float | <a href="#settingbinding-class">SettingBinding</a> = 1.0, name_suffix: bool = False, spacing: float | <a href="#settingbinding-class">SettingBinding</a> = 16) -&gt; <a href="#nameplate-class">Nameplate</a></pre>

A text label above `unit_id`; one per unit for each plugin.

Calling it again for the same unit updates that label's text and style and returns it. `color`
is `"#rrggbb"`. The label scales with the unit's health bar as the camera zooms. `spacing`
is the gap between the top of the bar and the bottom of the label, in the bar's own pixels; a
negative value moves the label down onto or below the bar. `color`, `size` and
`spacing` also take `ui.setting(key)`: the label then follows that setting as it changes.

With `name_suffix=True` the text also appears in brackets after the unit's name when the
player selects it (the unit fighting for a placed fighter in a wave counts as that fighter).

<a id="nameplates"></a>

### nameplates

<pre><b>nameplates</b>(unit: int | None = None) -&gt; list[<a href="#nameplate-class">Nameplate</a>]</pre>

The calling plugin's labels the game still shows, or only the one on `unit`.

<a id="world_text"></a>

### world_text

<pre><b>world_text</b>(x: float, z: float, text: str, color: str | None = None, size: float = 1.0) -&gt; <a href="#nameplate-class">Nameplate</a></pre>

A text label at map point <code>(x,&nbsp;z)</code>. Returns a [Nameplate](API-User-interface#nameplate-class).

## Value documentation

<a id="builder"></a>

### Builder

<pre><b>Builder</b> = Callable[[<a href="#page-class">Page</a>], None]</pre>

A page builder: it gets the [Page](API-User-interface#page-class) and adds its widgets.

<a id="main_menu"></a>

### main_menu

<pre><b>main_menu</b>: <a href="#menu-class">Menu</a> [read-only]</pre>

The game's main menu.

<a id="game_menu"></a>

### game_menu

<pre><b>game_menu</b>: <a href="#menu-class">Menu</a> [read-only]</pre>

The menu Escape opens in a game.

<a id="unit_menu"></a>

### unit_menu

<pre><b>unit_menu</b>: <a href="#unitmenu-class">UnitMenu</a> [read-only]</pre>

The menu a right-click on a unit opens.

<a id="state-class"></a>

## State class

A value widgets can bind to. Setting `.value` redraws the bound widgets.

| Type | Property | |
|---|---|---|
| <code>object</code> | <code><a href="#state-value"><b>value</b></a></code> <sub>read-only</sub> | The value; setting it redraws the widgets bound to it. |

### Property documentation

<a id="state-value"></a>

#### value

<pre><b>value</b>: object [read-only]</pre>

The value; setting it redraws the widgets bound to it.

<a id="settingbinding-class"></a>

## SettingBinding class

Binds a widget to one of the plugin's settings (saved, validated against plugin.yml).

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#settingbinding-key"><b>key</b></a></code> | The setting's key. |

### Property documentation

<a id="settingbinding-key"></a>

#### key

<pre><b>key</b>: str</pre>

The setting's key.

<a id="widget-class"></a>

## Widget class

One piece of a page, made by the functions of this module (`text`, `button`, `row`, ...).

### Detailed description

Pass widgets to `p.add(...)` in a page builder, or to a layout such as `row` or `column`.

<a id="page-class"></a>

## Page class

What a page builder receives. Add widgets with `p.add(...)` or `p.tabs(...)`.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#page-owner"><b>owner</b></a></code> | The id of the plugin that owns it. |
| <code>str</code> | <code><a href="#page-id"><b>id</b></a></code> | <code>"&lt;plugin&nbsp;id&gt;/&lt;name&gt;"</code>. |
| <code>str</code> | <code><a href="#page-title"><b>title</b></a></code> | The title shown above it. |
| <code><a href="#builder">Builder</a></code> | <code><a href="#page-builder"><b>builder</b></a></code> | The function that builds it. |
| <code>bool</code> | <code><a href="#page-is_open"><b>is_open</b></a></code> | True while the page is shown. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#page-add"><b>add</b></a>(*widgets: <a href="#widget-class">Widget</a>)</code> | Append widgets to the page. |
| <code>None</code> | <code><a href="#page-tabs"><b>tabs</b></a>(*tabs: <a href="#widget-class">Widget</a>)</code> | A tab bar of [tab](API-User-interface#tab) widgets. |
| <code>None</code> | <code><a href="#page-redraw"><b>redraw</b></a>()</code> | Run the builder again and send the page. |

### Property documentation

<a id="page-owner"></a>

#### owner

<pre><b>owner</b>: str</pre>

The id of the plugin that owns it.

<a id="page-id"></a>

#### id

<pre><b>id</b>: str</pre>

<code>"&lt;plugin&nbsp;id&gt;/&lt;name&gt;"</code>.

<a id="page-title"></a>

#### title

<pre><b>title</b>: str</pre>

The title shown above it.

<a id="page-builder"></a>

#### builder

<pre><b>builder</b>: <a href="#builder">Builder</a></pre>

The function that builds it.

<a id="page-is_open"></a>

#### is_open

<pre><b>is_open</b>: bool</pre>

True while the page is shown.

### Method documentation

<a id="page-add"></a>

#### add

<pre><b>add</b>(*widgets: <a href="#widget-class">Widget</a>) -&gt; None</pre>

Append widgets to the page.

<a id="page-tabs"></a>

#### tabs

<pre><b>tabs</b>(*tabs: <a href="#widget-class">Widget</a>) -&gt; None</pre>

A tab bar of [tab](API-User-interface#tab) widgets.

<a id="page-redraw"></a>

#### redraw

<pre><b>redraw</b>() -&gt; None</pre>

Run the builder again and send the page.

<a id="menuitem-class"></a>

## MenuItem class

An entry in the main or in-game menu.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#menuitem-owner"><b>owner</b></a></code> | The id of the plugin that added it. |
| <code>str</code> | <code><a href="#menuitem-menu"><b>menu</b></a></code> | `"main"` or `"game"`. |
| <code>str</code> | <code><a href="#menuitem-id"><b>id</b></a></code> | Its id. |
| <code>str &#124; None</code> | <code><a href="#menuitem-page"><b>page</b></a></code> | The page it opens, or None. |
| <code>Callable[[], None] &#124; None</code> | <code><a href="#menuitem-on_click"><b>on_click</b></a></code> | The function it calls, or None. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#menuitem-remove"><b>remove</b></a>()</code> | Remove the entry. |

### Property documentation

<a id="menuitem-owner"></a>

#### owner

<pre><b>owner</b>: str</pre>

The id of the plugin that added it.

<a id="menuitem-menu"></a>

#### menu

<pre><b>menu</b>: str</pre>

`"main"` or `"game"`.

<a id="menuitem-id"></a>

#### id

<pre><b>id</b>: str</pre>

Its id.

<a id="menuitem-page"></a>

#### page

<pre><b>page</b>: str | None</pre>

The page it opens, or None.

<a id="menuitem-on_click"></a>

#### on_click

<pre><b>on_click</b>: Callable[[], None] | None</pre>

The function it calls, or None.

### Method documentation

<a id="menuitem-remove"></a>

#### remove

<pre><b>remove</b>() -&gt; None</pre>

Remove the entry.

<a id="menu-class"></a>

## Menu class

The main menu or the in-game menu ([main_menu](API-User-interface#main_menu), [game_menu](API-User-interface#game_menu)).

| Returns | Method | |
|---|---|---|
| <code><a href="#menuitem-class">MenuItem</a></code> | <code><a href="#menu-add"><b>add</b></a>(label: str, page: str &#124; None = None, on_click: Callable[[], None] &#124; None = None, after: str &#124; None = None, before: str &#124; None = None, huge: bool = False, badge: str &#124; None = None)</code> | Add an entry. |

### Method documentation

<a id="menu-add"></a>

#### add

<pre><b>add</b>(label: str, page: str | None = None, on_click: Callable[[], None] | None = None, after: str | None = None, before: str | None = None, huge: bool = False, badge: str | None = None) -&gt; <a href="#menuitem-class">MenuItem</a></pre>

Add an entry. Without `after`/`before` it goes at the end, before the promotional slot.

<a id="unitmenuitem-class"></a>

## UnitMenuItem class

An entry in the menu a right-click on a unit opens.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#unitmenuitem-owner"><b>owner</b></a></code> | The id of the plugin that added it. |
| <code>str</code> | <code><a href="#unitmenuitem-id"><b>id</b></a></code> | Its id. |
| <code>str</code> | <code><a href="#unitmenuitem-label"><b>label</b></a></code> | Its text. |
| <code>Callable[[<a href="API-World#unit-class">Unit</a>], None]</code> | <code><a href="#unitmenuitem-on_click"><b>on_click</b></a></code> | Called with the unit the menu was opened on. |
| <code>Callable[[<a href="API-World#unit-class">Unit</a>], bool] &#124; None</code> | <code><a href="#unitmenuitem-when"><b>when</b></a></code> | Decides whether it shows for a unit; None: always. |
| <code>bool</code> | <code><a href="#unitmenuitem-alt"><b>alt</b></a></code> <sub>read-only</sub> | True: the entry shows only on Alt + right-click. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#unitmenuitem-remove"><b>remove</b></a>()</code> | Remove the entry. |

### Property documentation

<a id="unitmenuitem-owner"></a>

#### owner

<pre><b>owner</b>: str</pre>

The id of the plugin that added it.

<a id="unitmenuitem-id"></a>

#### id

<pre><b>id</b>: str</pre>

Its id.

<a id="unitmenuitem-label"></a>

#### label

<pre><b>label</b>: str</pre>

Its text.

<a id="unitmenuitem-on_click"></a>

#### on_click

<pre><b>on_click</b>: Callable[[<a href="API-World#unit-class">Unit</a>], None]</pre>

Called with the unit the menu was opened on.

<a id="unitmenuitem-when"></a>

#### when

<pre><b>when</b>: Callable[[<a href="API-World#unit-class">Unit</a>], bool] | None</pre>

Decides whether it shows for a unit; None: always.

<a id="unitmenuitem-alt"></a>

#### alt

<pre><b>alt</b>: bool [read-only]</pre>

True: the entry shows only on Alt + right-click.

### Method documentation

<a id="unitmenuitem-remove"></a>

#### remove

<pre><b>remove</b>() -&gt; None</pre>

Remove the entry.

<a id="unitmenu-class"></a>

## UnitMenu class

The menu a right-click on a unit opens ([unit_menu](API-User-interface#unit_menu)).

| Returns | Method | |
|---|---|---|
| <code><a href="#unitmenuitem-class">UnitMenuItem</a></code> | <code><a href="#unitmenu-add"><b>add</b></a>(label: str, on_click: Callable[[<a href="API-World#unit-class">Unit</a>], None], when: Callable[[<a href="API-World#unit-class">Unit</a>], bool] &#124; None = None, alt: bool = False)</code> | Add an entry to the menu a right-click on a unit opens, and return it as a [UnitMenuItem](API-User-interface#unitmenuitem-class). |

### Method documentation

<a id="unitmenu-add"></a>

#### add

<pre><b>add</b>(label: str, on_click: Callable[[<a href="API-World#unit-class">Unit</a>], None], when: Callable[[<a href="API-World#unit-class">Unit</a>], bool] | None = None, alt: bool = False) -&gt; <a href="#unitmenuitem-class">UnitMenuItem</a></pre>

Add an entry to the menu a right-click on a unit opens, and return it as a
[UnitMenuItem](API-User-interface#unitmenuitem-class).

`on_click(unit)` runs with the [Unit](API-World#unit-class) the menu was opened on.
`when(unit)`, when given, decides whether the entry shows for that unit; an entry whose
`when` raises is left out. With `alt=True` the entry shows only on Alt + right-click
(set `item.alt` to change it later). A right-click on a unit opens the menu, in place of
the game's ping wheel, when at least one entry shows for that click.

<a id="panel-class"></a>

## Panel class

A raw HTML panel owned by a plugin.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#panel-owner"><b>owner</b></a></code> | The id of the plugin that owns it. |
| <code>str</code> | <code><a href="#panel-id"><b>id</b></a></code> | Its id. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#panel-send"><b>send</b></a>(evt: str, data: object = None)</code> | Deliver `evt` to this plugin's scripts (<code>api.on(evt,&nbsp;fn)</code>) and to the panel element as a `proleak` DOM event. |
| <code>None</code> | <code><a href="#panel-remove"><b>remove</b></a>()</code> | Remove the panel now. |

### Property documentation

<a id="panel-owner"></a>

#### owner

<pre><b>owner</b>: str</pre>

The id of the plugin that owns it.

<a id="panel-id"></a>

#### id

<pre><b>id</b>: str</pre>

Its id.

### Method documentation

<a id="panel-send"></a>

#### send

<pre><b>send</b>(evt: str, data: object = None) -&gt; None</pre>

Deliver `evt` to this plugin's scripts (<code>api.on(evt,&nbsp;fn)</code>) and to the panel element as a `proleak` DOM event.

<a id="panel-remove"></a>

#### remove

<pre><b>remove</b>() -&gt; None</pre>

Remove the panel now.

<a id="scripthandle-class"></a>

## ScriptHandle class

A JavaScript file loaded into the game page.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#scripthandle-owner"><b>owner</b></a></code> | The id of the plugin that loaded it. |
| <code>str</code> | <code><a href="#scripthandle-id"><b>id</b></a></code> | Its id. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#scripthandle-remove"><b>remove</b></a>()</code> | Unload the script (its onUnload callbacks run). |

### Property documentation

<a id="scripthandle-owner"></a>

#### owner

<pre><b>owner</b>: str</pre>

The id of the plugin that loaded it.

<a id="scripthandle-id"></a>

#### id

<pre><b>id</b>: str</pre>

Its id.

### Method documentation

<a id="scripthandle-remove"></a>

#### remove

<pre><b>remove</b>() -&gt; None</pre>

Unload the script (its onUnload callbacks run).

<a id="nameplate-class"></a>

## Nameplate class

A label floating above a unit. Removed when the unit dies or is sold, or the plugin unloads; `alive` tells whether the game still shows it.

| Type | Property | |
|---|---|---|
| <code>str &#124; None</code> | <code><a href="#nameplate-owner"><b>owner</b></a></code> | The id of the plugin that owns it. |
| <code>int &#124; None</code> | <code><a href="#nameplate-unit"><b>unit</b></a></code> | The id of the unit it floats above; None for a label at a map point. |
| <code>str</code> | <code><a href="#nameplate-text"><b>text</b></a></code> | Its text. |
| <code>bool</code> | <code><a href="#nameplate-alive"><b>alive</b></a></code> <sub>read-only</sub> | False once the game or the plugin removed the label. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#nameplate-set_text"><b>set_text</b></a>(text: str)</code> | Change the label. |
| <code>None</code> | <code><a href="#nameplate-set_style"><b>set_style</b></a>(color: str &#124; None = None, size: float &#124; None = None, spacing: float &#124; None = None)</code> | Change the color, size or spacing of the label; `None` keeps the current one. |
| <code>None</code> | <code><a href="#nameplate-remove"><b>remove</b></a>()</code> | Remove the label now. |

### Property documentation

<a id="nameplate-owner"></a>

#### owner

<pre><b>owner</b>: str | None</pre>

The id of the plugin that owns it.

<a id="nameplate-unit"></a>

#### unit

<pre><b>unit</b>: int | None</pre>

The id of the unit it floats above; None for a label at a map point.

<a id="nameplate-text"></a>

#### text

<pre><b>text</b>: str</pre>

Its text.

<a id="nameplate-alive"></a>

#### alive

<pre><b>alive</b>: bool [read-only]</pre>

False once the game or the plugin removed the label.

### Method documentation

<a id="nameplate-set_text"></a>

#### set_text

<pre><b>set_text</b>(text: str) -&gt; None</pre>

Change the label.

<a id="nameplate-set_style"></a>

#### set_style

<pre><b>set_style</b>(color: str | None = None, size: float | None = None, spacing: float | None = None) -&gt; None</pre>

Change the color, size or spacing of the label; `None` keeps the current one.

<a id="nameplate-remove"></a>

#### remove

<pre><b>remove</b>() -&gt; None</pre>

Remove the label now.

---

[Previous: Timers](API-Timers) | [Next: World](API-World)
