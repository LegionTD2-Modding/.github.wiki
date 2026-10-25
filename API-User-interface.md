# User interface

```python
from proleak import ui
```

Game UI: menu entries, pages built from widgets, popups and toasts, and raw HTML panels.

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

## Functions

| Returns | Function | Description |
|---|---|---|
| <code><a href="#state-class">State</a></code> | <code><a href="#state"><b>state</b></a>(value: object)</code> | A [State](API-User-interface#state-class) holding `value`. |
| <code><a href="#settingbinding-class">SettingBinding</a></code> | <code><a href="#setting"><b>setting</b></a>(key: str)</code> | Bind a widget to the plugin setting `key`. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#text"><b>text</b></a>(s: str)</code> | A line of text. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#heading"><b>heading</b></a>(s: str)</code> | A section heading. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#button"><b>button</b></a>(label: str, on_click: Callable[[], None] &#124; None = None, style: str = 'standard', tone: str &#124; None = None)</code> | A button. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#toggle"><b>toggle</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[bool], None] &#124; None = None)</code> | An On/Off toggle, like the game options. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#slider"><b>slider</b></a>(label: str, min: float, max: float, step: float = 1, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[float], None] &#124; None = None)</code> | A number slider from `min` to `max`. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#choice"><b>choice</b></a>(label: str, options: list[str], bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | A drop-down of `options`. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#multi"><b>multi</b></a>(label: str, options: list[str], bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[list[str]], None] &#124; None = None)</code> | A drop-down where any number of `options` can be ticked; its value is the list of ticked options. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#key"><b>key</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | A key binding: click it, then press a key; its value is the key's Unity name (`"V"`, `"F12"`). |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#color"><b>color</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | A color field showing its `#rrggbb` code; clicking the code opens a color picker. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#input"><b>input</b></a>(label: str, bind: <a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, on_change: Callable[[str], None] &#124; None = None)</code> | A one-line text field; reports on Enter or when it loses focus. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#image"><b>image</b></a>(src: str)</code> | An image from the game's UI files. |
| <code><a href="#widget-class">Widget</a></code> | <code><a href="#row"><b>row</b></a>(*widgets: <a href="#widget-class">Widget</a>, align: str = 'start')</code> | Widgets side by side. |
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
| <code>None</code> | <code><a href="#popup"><b>popup</b></a>(title: str, text: str, buttons: tuple[str, ...] = ('OK',), on_result: Callable[[str], None] &#124; None = None)</code> | A modal popup. |
| <code>None</code> | <code><a href="#toast"><b>toast</b></a>(text: str, header: str = '', seconds: float = 4)</code> | A short notification in the corner of the screen. |
| <code><a href="#panel-class">Panel</a></code> | <code><a href="#panel"><b>panel</b></a>(name: str, html: str, css: str = '', anchor: str = 'top-right')</code> | Raw HTML in a corner of the screen. |
| <code>Callable</code> | <code><a href="#on_js"><b>on_js</b></a>(evt: str, fn: Callable[[object], None] &#124; None = None)</code> | Handle `evt` sent by this plugin's panels and scripts (decorator or call). |
| <code><a href="#scripthandle-class">ScriptHandle</a></code> | <code><a href="#script"><b>script</b></a>(path: str)</code> | Load `path` (a .js file inside the plugin folder) into the game page. |
| <code><a href="#nameplate-class">Nameplate</a></code> | <code><a href="#nameplate"><b>nameplate</b></a>(unit_id: int, text: str, color: str &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None = None, size: float &#124; <a href="#settingbinding-class">SettingBinding</a> = 1.0, name_suffix: bool = False, spacing: float &#124; <a href="#settingbinding-class">SettingBinding</a> = 16)</code> | A text label above `unit_id`; one per unit for each plugin. |
| <code>list[<a href="#nameplate-class">Nameplate</a>]</code> | <code><a href="#nameplates"><b>nameplates</b></a>(unit: int &#124; None = None)</code> | The calling plugin's labels the game still shows, or only the one on `unit`. |
| <code><a href="#nameplate-class">Nameplate</a></code> | <code><a href="#world_text"><b>world_text</b></a>(x: float, z: float, text: str, color: str &#124; None = None, size: float = 1.0)</code> | A text label at map point <code>(x,&nbsp;z)</code>. |

## Values

| Type | Value | Description |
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

### `state`

<details class="api-signature" markdown="1">
<summary><code><b>state</b>(value) -&gt; State</code></summary>

```python
def state(value: object) -> State
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>value</code> | <code>object</code> | required | The value it starts with. |

</details>

A [State](API-User-interface#state-class) holding `value`.

<a id="setting"></a>

### `setting`

<details class="api-signature" markdown="1">
<summary><code><b>setting</b>(key) -&gt; SettingBinding</code></summary>

```python
def setting(key: str) -> SettingBinding
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>key</code> | <code>str</code> | required | The setting's key, as [settings.add](API-Plugin-settings#add) declared it. |

</details>

Bind a widget to the plugin setting `key`.

<a id="text"></a>

### `text`

<details class="api-signature" markdown="1">
<summary><code><b>text</b>(s) -&gt; Widget</code></summary>

```python
def text(s: str) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>s</code> | <code>str</code> | required | The text. |

</details>

A line of text.

<a id="heading"></a>

### `heading`

<details class="api-signature" markdown="1">
<summary><code><b>heading</b>(s) -&gt; Widget</code></summary>

```python
def heading(s: str) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>s</code> | <code>str</code> | required | The heading's text. |

</details>

A section heading.

<a id="button"></a>

### `button`

<details class="api-signature" markdown="1">
<summary><code><b>button</b>(label, on_click, style, tone) -&gt; Widget</code></summary>

```python
def button(
    label: str,
    on_click: Callable[[], None] | None = None,
    style: str = 'standard',
    tone: str | None = None,
) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The button's text. |
| <code>on_click</code> | <code>Callable[[], None] &#124; None</code> | <code>None</code> | Called without arguments when the player clicks it. |
| <code>style</code> | <code>str</code> | <code>'standard'</code> | `standard`, `emphasized` or `text` (the game's menu buttons), or `small` (a compact button for lists). |
| <code>tone</code> | <code>str &#124; None</code> | <code>None</code> | A small button's tone: `primary` (the game's gold button, for the main action), `quiet` (dimmed, for secondary actions) or `danger` (red, for an action that removes something). None: the plain small button. |

</details>

A button.

<a id="toggle"></a>

### `toggle`

<details class="api-signature" markdown="1">
<summary><code><b>toggle</b>(label, bind, on_change) -&gt; Widget</code></summary>

```python
def toggle(
    label: str,
    bind: State | SettingBinding | None = None,
    on_change: Callable[[bool], None] | None = None,
) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[bool], None] &#124; None</code> | <code>None</code> | Called with the new value (True or False) when the player changes it. |

</details>

An On/Off toggle, like the game options.

<a id="slider"></a>

### `slider`

<details class="api-signature" markdown="1">
<summary><code><b>slider</b>(label, min, max, step, bind, on_change) -&gt; Widget</code></summary>

```python
def slider(
    label: str,
    min: float,
    max: float,
    step: float = 1,
    bind: State | SettingBinding | None = None,
    on_change: Callable[[float], None] | None = None,
) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>min</code> | <code>float</code> | required | The lowest value. |
| <code>max</code> | <code>float</code> | required | The highest value. |
| <code>step</code> | <code>float</code> | <code>1</code> | The step between two values. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[float], None] &#124; None</code> | <code>None</code> | Called with the new value (a number) when the player changes it. |

</details>

A number slider from `min` to `max`.

<a id="choice"></a>

### `choice`

<details class="api-signature" markdown="1">
<summary><code><b>choice</b>(label, options, bind, on_change) -&gt; Widget</code></summary>

```python
def choice(
    label: str,
    options: list[str],
    bind: State | SettingBinding | None = None,
    on_change: Callable[[str], None] | None = None,
) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>options</code> | <code>list[str]</code> | required | The options, as strings. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[str], None] &#124; None</code> | <code>None</code> | Called with the new value (the chosen option) when the player changes it. |

</details>

A drop-down of `options`.

<a id="multi"></a>

### `multi`

<details class="api-signature" markdown="1">
<summary><code><b>multi</b>(label, options, bind, on_change) -&gt; Widget</code></summary>

```python
def multi(
    label: str,
    options: list[str],
    bind: State | SettingBinding | None = None,
    on_change: Callable[[list[str]], None] | None = None,
) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>options</code> | <code>list[str]</code> | required | The options, as strings. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[list[str]], None] &#124; None</code> | <code>None</code> | Called with the new value (the list of ticked options) when the player changes it. |

</details>

A drop-down where any number of `options` can be ticked; its value is the list of ticked
options.

<a id="key"></a>

### `key`

<details class="api-signature" markdown="1">
<summary><code><b>key</b>(label, bind, on_change) -&gt; Widget</code></summary>

```python
def key(
    label: str,
    bind: State | SettingBinding | None = None,
    on_change: Callable[[str], None] | None = None,
) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[str], None] &#124; None</code> | <code>None</code> | Called with the new value (the key's Unity name) when the player changes it. |

</details>

A key binding: click it, then press a key; its value is the key's Unity name (`"V"`,
`"F12"`). Escape cancels.

<a id="color"></a>

### `color`

<details class="api-signature" markdown="1">
<summary><code><b>color</b>(label, bind, on_change) -&gt; Widget</code></summary>

```python
def color(
    label: str,
    bind: State | SettingBinding | None = None,
    on_change: Callable[[str], None] | None = None,
) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[str], None] &#124; None</code> | <code>None</code> | Called with the new value (`#rrggbb`) when the player changes it. |

</details>

A color field showing its `#rrggbb` code; clicking the code opens a color picker.

<a id="input"></a>

### `input`

<details class="api-signature" markdown="1">
<summary><code><b>input</b>(label, bind, on_change) -&gt; Widget</code></summary>

```python
def input(
    label: str,
    bind: State | SettingBinding | None = None,
    on_change: Callable[[str], None] | None = None,
) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The text shown beside the control. |
| <code>bind</code> | <code><a href="#state-class">State</a> &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | A [state](API-User-interface#state) or [setting](API-User-interface#setting) the control shows and sets. None: it holds its own value. |
| <code>on_change</code> | <code>Callable[[str], None] &#124; None</code> | <code>None</code> | Called with the new value (the text) when the player changes it. |

</details>

A one-line text field; reports on Enter or when it loses focus.

<a id="image"></a>

### `image`

<details class="api-signature" markdown="1">
<summary><code><b>image</b>(src) -&gt; Widget</code></summary>

```python
def image(src: str) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>src</code> | <code>str</code> | required | A path of the game's UI files, such as `hud/img/icons/Gold.png`. |

</details>

An image from the game's UI files.

<a id="row"></a>

### `row`

<details class="api-signature" markdown="1">
<summary><code><b>row</b>(*widgets, align) -&gt; Widget</code></summary>

```python
def row(*widgets: Widget, align: str = 'start') -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>*widgets</code> | <code><a href="#widget-class">Widget</a></code> | any number | The widgets, in order. |
| <code>align</code> | <code>str</code> | <code>'start'</code> | `"start"` lines them up from the left, `"end"` against the right, `"split"` from the left with the last one against the right. |

</details>

Widgets side by side.

<a id="column"></a>

### `column`

<details class="api-signature" markdown="1">
<summary><code><b>column</b>(*widgets) -&gt; Widget</code></summary>

```python
def column(*widgets: Widget) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>*widgets</code> | <code><a href="#widget-class">Widget</a></code> | any number | The widgets, in order. |

</details>

Widgets stacked.

<a id="group"></a>

### `group`

<details class="api-signature" markdown="1">
<summary><code><b>group</b>(*widgets) -&gt; Widget</code></summary>

```python
def group(*widgets: Widget) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>*widgets</code> | <code><a href="#widget-class">Widget</a></code> | any number | The widgets, in order. |

</details>

Widgets stacked in a framed box, one entry of a list.

<a id="table"></a>

### `table`

<details class="api-signature" markdown="1">
<summary><code><b>table</b>(headers, rows) -&gt; Widget</code></summary>

```python
def table(headers: list[str], rows: list[list[str]]) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>headers</code> | <code>list[str]</code> | required | The column headings. |
| <code>rows</code> | <code>list[list[str]]</code> | required | The rows, each a list of cells, as strings. |

</details>

A table of strings.

<a id="entry"></a>

### `entry`

<details class="api-signature" markdown="1">
<summary><code><b>entry</b>(title, *lines, buttons, badge, tone, author, version) -&gt; Widget</code></summary>

```python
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

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>title</code> | <code>str</code> | required | The entry's heading. |
| <code>*lines</code> | <code>str</code> | any number | Lines of text under the heading; empty lines are left out. |
| <code>buttons</code> | <code>list[tuple]</code> | <code>()</code> | Small buttons, as <code>(label,&nbsp;on&#95;click)</code> or <code>(label,&nbsp;on&#95;click,&nbsp;tone)</code> with `tone` `primary` or `quiet`, as for [button](API-User-interface#button). |
| <code>badge</code> | <code>str &#124; None</code> | <code>None</code> | A short status shown small beside the title. None: no badge. |
| <code>tone</code> | <code>str</code> | <code>'neutral'</code> | The badge's colour: `neutral`, `good` (green), `bad` (red) or `busy` (amber). |
| <code>author</code> | <code>str &#124; None</code> | <code>None</code> | Closes the entry as "By author"; None leaves it out. |
| <code>version</code> | <code>str &#124; None</code> | <code>None</code> | Added as "(vversion)" after the author. |

</details>

One entry of a list: a framed box with a heading, lines of text and small buttons.

`author` and `version` close the entry as "By author (vversion)".

<a id="settings_form"></a>

### `settings_form`

<div class="api-signature" markdown="1">

```python
def settings_form() -> list[Widget]
```

</div>

Widgets for every setting the calling plugin declares (`settings.add` or plugin.yml), the
same form the Mods menu shows. Changes are validated and saved like `settings.set`.

<a id="tab"></a>

### `tab`

<details class="api-signature" markdown="1">
<summary><code><b>tab</b>(label, *widgets) -&gt; Widget</code></summary>

```python
def tab(label: str, *widgets: Widget) -> Widget
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The tab's title. |
| <code>*widgets</code> | <code><a href="#widget-class">Widget</a></code> | any number | The tab's content. |

</details>

One tab of a page's `tabs` (the builder's `p.tabs(...)`).

<a id="page"></a>

### `page`

<details class="api-signature" markdown="1">
<summary><code><b>page</b>(name, title) -&gt; Callable[[Builder], Builder]</code></summary>

```python
def page(name: str, title: str | None = None) -> Callable[[Builder], Builder]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The page's name within the plugin; registering it again replaces its builder. |
| <code>title</code> | <code>str &#124; None</code> | <code>None</code> | The title the page shows. None: `name`. |

</details>

Decorator: `fn(p)` builds the page `name`. Open it with [open](API-User-interface#open) or a menu item.

<a id="open"></a>

### `open`

<details class="api-signature" markdown="1">
<summary><code><b>open</b>(name) -&gt; None</code></summary>

```python
def open(name: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The page's name, as [page](API-User-interface#page) registered it. |

</details>

Show the page `name` of the calling plugin.

<a id="refresh"></a>

### `refresh`

<details class="api-signature" markdown="1">
<summary><code><b>refresh</b>(name) -&gt; None</code></summary>

```python
def refresh(name: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The page's name, as [page](API-User-interface#page) registered it. |

</details>

Run the builder of the calling plugin's page `name` again if it is open.

<a id="close"></a>

### `close`

<details class="api-signature" markdown="1">
<summary><code><b>close</b>(name) -&gt; None</code></summary>

```python
def close(name: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The page's name, as [page](API-User-interface#page) registered it. |

</details>

Close the page `name` if it is open (back to the launcher).

<a id="popup"></a>

### `popup`

<details class="api-signature" markdown="1">
<summary><code><b>popup</b>(title, text, buttons, on_result) -&gt; None</code></summary>

```python
def popup(
    title: str,
    text: str,
    buttons: tuple[str, ...] = ('OK',),
    on_result: Callable[[str], None] | None = None,
) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>title</code> | <code>str</code> | required | The popup's title. |
| <code>text</code> | <code>str</code> | required | Its text. |
| <code>buttons</code> | <code>tuple[str, ...]</code> | <code>('OK',)</code> | The buttons' labels, in order. |
| <code>on_result</code> | <code>Callable[[str], None] &#124; None</code> | <code>None</code> | Called with the clicked button's label. None: nothing is called. |

</details>

A modal popup.

<a id="toast"></a>

### `toast`

<details class="api-signature" markdown="1">
<summary><code><b>toast</b>(text, header, seconds) -&gt; None</code></summary>

```python
def toast(text: str, header: str = '', seconds: float = 4) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The notification's text. |
| <code>header</code> | <code>str</code> | <code>''</code> | A title above the text; empty shows none. |
| <code>seconds</code> | <code>float</code> | <code>4</code> | How long it shows. |

</details>

A short notification in the corner of the screen.

<a id="panel"></a>

### `panel`

<details class="api-signature" markdown="1">
<summary><code><b>panel</b>(name, html, css, anchor) -&gt; Panel</code></summary>

```python
def panel(name: str, html: str, css: str = '', anchor: str = 'top-right') -> Panel
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The panel's name within the plugin; the same name again updates that panel. |
| <code>html</code> | <code>str</code> | required | The panel's HTML. |
| <code>css</code> | <code>str</code> | <code>''</code> | CSS for the panel's HTML. |
| <code>anchor</code> | <code>str</code> | <code>'top-right'</code> | Where it sits: `top-left`, `top-right`, `bottom-left`, `bottom-right` or `center`. |

</details>

Raw HTML in a corner of the screen. Elements with `data-proleak-evt` call [on_js](API-User-interface#on_js) handlers.

<a id="on_js"></a>

### `on_js`

<details class="api-signature" markdown="1">
<summary><code><b>on_js</b>(evt, fn) -&gt; Callable</code></summary>

```python
def on_js(evt: str, fn: Callable[[object], None] | None = None) -> Callable
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>evt</code> | <code>str</code> | required | The event's name, as the panel's `data-proleak-evt` or a script sends it. |
| <code>fn</code> | <code>Callable[[object], None] &#124; None</code> | <code>None</code> | Called with the event's data. None: `on_js` returns a decorator. |

</details>

Handle `evt` sent by this plugin's panels and scripts (decorator or call).

<a id="script"></a>

### `script`

<details class="api-signature" markdown="1">
<summary><code><b>script</b>(path) -&gt; ScriptHandle</code></summary>

```python
def script(path: str) -> ScriptHandle
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>path</code> | <code>str</code> | required | The `.js` file's path in the plugin's folder. |

</details>

Load `path` (a .js file inside the plugin folder) into the game page.

<a id="nameplate"></a>

### `nameplate`

<details class="api-signature" markdown="1">
<summary><code><b>nameplate</b>(unit_id, text, color, size, name_suffix, spacing) -&gt; Nameplate</code></summary>

```python
def nameplate(
    unit_id: int,
    text: str,
    color: str | SettingBinding | None = None,
    size: float | SettingBinding = 1.0,
    name_suffix: bool = False,
    spacing: float | SettingBinding = 16,
) -> Nameplate
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit_id</code> | <code>int</code> | required | The unit's id. |
| <code>text</code> | <code>str</code> | required | The label's text. |
| <code>color</code> | <code>str &#124; <a href="#settingbinding-class">SettingBinding</a> &#124; None</code> | <code>None</code> | Its colour as `"#rrggbb"`, or a [setting](API-User-interface#setting) it follows. None: white. |
| <code>size</code> | <code>float &#124; <a href="#settingbinding-class">SettingBinding</a></code> | <code>1.0</code> | Its size against the default, or a [setting](API-User-interface#setting) it follows. |
| <code>name_suffix</code> | <code>bool</code> | <code>False</code> | True also shows the text in brackets after the unit's name when the player selects it. |
| <code>spacing</code> | <code>float &#124; <a href="#settingbinding-class">SettingBinding</a></code> | <code>16</code> | The gap between the top of the health bar and the bottom of the label, in the bar's own pixels (negative moves it down onto the bar), or a [setting](API-User-interface#setting) it follows. |

</details>

A text label above `unit_id`; one per unit for each plugin.

Calling it again for the same unit updates that label's text and style and returns it. The
label scales with the unit's health bar as the camera zooms. With `name_suffix`, the unit
fighting for a placed fighter in a wave counts as that fighter.

<a id="nameplates"></a>

### `nameplates`

<details class="api-signature" markdown="1">
<summary><code><b>nameplates</b>(unit) -&gt; list[Nameplate]</code></summary>

```python
def nameplates(unit: int | None = None) -> list[Nameplate]
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>unit</code> | <code>int &#124; None</code> | <code>None</code> | A unit's id. None: every label of the plugin. |

</details>

The calling plugin's labels the game still shows, or only the one on `unit`.

<a id="world_text"></a>

### `world_text`

<details class="api-signature" markdown="1">
<summary><code><b>world_text</b>(x, z, text, color, size) -&gt; Nameplate</code></summary>

```python
def world_text(
    x: float,
    z: float,
    text: str,
    color: str | None = None,
    size: float = 1.0,
) -> Nameplate
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>x</code> | <code>float</code> | required | The map point's x. |
| <code>z</code> | <code>float</code> | required | The map point's z. |
| <code>text</code> | <code>str</code> | required | The label's text. |
| <code>color</code> | <code>str &#124; None</code> | <code>None</code> | Its colour as `"#rrggbb"`. None: white. |
| <code>size</code> | <code>float</code> | <code>1.0</code> | Its size against the default. |

</details>

A text label at map point <code>(x,&nbsp;z)</code>. Returns a [Nameplate](API-User-interface#nameplate-class).

## Value documentation

<a id="builder"></a>

### `Builder`

<div class="api-signature" markdown="1">

```python
Builder = Callable[[Page], None]
```

</div>

A page builder: it gets the [Page](API-User-interface#page-class) and adds its widgets.

<a id="main_menu"></a>

### `main_menu`

<div class="api-signature" markdown="1">

```python
main_menu: Menu  # read-only
```

</div>

The game's main menu.

<a id="game_menu"></a>

### `game_menu`

<div class="api-signature" markdown="1">

```python
game_menu: Menu  # read-only
```

</div>

The menu Escape opens in a game.

<a id="unit_menu"></a>

### `unit_menu`

<div class="api-signature" markdown="1">

```python
unit_menu: UnitMenu  # read-only
```

</div>

The menu a right-click on a unit opens.

<a id="state-class"></a>

## State class

A value widgets can bind to. Setting `.value` redraws the bound widgets.

| Type | Property | Description |
|---|---|---|
| <code>object</code> | <code><a href="#state-value"><b>value</b></a></code> <sub>read-only</sub> | The value; setting it redraws the widgets bound to it. |

### Property documentation

<a id="state-value"></a>

#### `value`

<div class="api-signature" markdown="1">

```python
value: object  # read-only
```

</div>

The value; setting it redraws the widgets bound to it.

<a id="settingbinding-class"></a>

## SettingBinding class

Binds a widget to one of the plugin's settings (saved, validated against plugin.yml).

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#settingbinding-key"><b>key</b></a></code> | The setting's key. |

### Property documentation

<a id="settingbinding-key"></a>

#### `key`

<div class="api-signature" markdown="1">

```python
key: str
```

</div>

The setting's key.

<a id="widget-class"></a>

## Widget class

One piece of a page, made by the functions of this module (`text`, `button`, `row`, ...).

### Detailed description

Pass widgets to `p.add(...)` in a page builder, or to a layout such as `row` or `column`.

<a id="page-class"></a>

## Page class

What a page builder receives. Add widgets with `p.add(...)` or `p.tabs(...)`.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#page-owner"><b>owner</b></a></code> | The id of the plugin that owns it. |
| <code>str</code> | <code><a href="#page-id"><b>id</b></a></code> | <code>"&lt;plugin&nbsp;id&gt;/&lt;name&gt;"</code>. |
| <code>str</code> | <code><a href="#page-title"><b>title</b></a></code> | The title shown above it. |
| <code><a href="#builder">Builder</a></code> | <code><a href="#page-builder"><b>builder</b></a></code> | The function that builds it. |
| <code>bool</code> | <code><a href="#page-is_open"><b>is_open</b></a></code> | True while the page is shown. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#page-add"><b>add</b></a>(*widgets: <a href="#widget-class">Widget</a>)</code> | Append widgets to the page. |
| <code>None</code> | <code><a href="#page-tabs"><b>tabs</b></a>(*tabs: <a href="#widget-class">Widget</a>)</code> | A tab bar of [tab](API-User-interface#tab) widgets. |
| <code>None</code> | <code><a href="#page-redraw"><b>redraw</b></a>()</code> | Run the builder again and send the page. |

### Property documentation

<a id="page-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: str
```

</div>

The id of the plugin that owns it.

<a id="page-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: str
```

</div>

<code>"&lt;plugin&nbsp;id&gt;/&lt;name&gt;"</code>.

<a id="page-title"></a>

#### `title`

<div class="api-signature" markdown="1">

```python
title: str
```

</div>

The title shown above it.

<a id="page-builder"></a>

#### `builder`

<div class="api-signature" markdown="1">

```python
builder: Builder
```

</div>

The function that builds it.

<a id="page-is_open"></a>

#### `is_open`

<div class="api-signature" markdown="1">

```python
is_open: bool
```

</div>

True while the page is shown.

### Method documentation

<a id="page-add"></a>

#### `add`

<details class="api-signature" markdown="1">
<summary><code><b>add</b>(*widgets) -&gt; None</code></summary>

```python
def add(*widgets: Widget) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>*widgets</code> | <code><a href="#widget-class">Widget</a></code> | any number | The widgets, in order. |

</details>

Append widgets to the page.

<a id="page-tabs"></a>

#### `tabs`

<details class="api-signature" markdown="1">
<summary><code><b>tabs</b>(*tabs) -&gt; None</code></summary>

```python
def tabs(*tabs: Widget) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>*tabs</code> | <code><a href="#widget-class">Widget</a></code> | any number | The [tab](API-User-interface#tab) widgets, in order. |

</details>

A tab bar of [tab](API-User-interface#tab) widgets.

<a id="page-redraw"></a>

#### `redraw`

<div class="api-signature" markdown="1">

```python
def redraw() -> None
```

</div>

Run the builder again and send the page.

<a id="menuitem-class"></a>

## MenuItem class

An entry in the main or in-game menu.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#menuitem-owner"><b>owner</b></a></code> | The id of the plugin that added it. |
| <code>str</code> | <code><a href="#menuitem-menu"><b>menu</b></a></code> | `"main"` or `"game"`. |
| <code>str</code> | <code><a href="#menuitem-id"><b>id</b></a></code> | Its id. |
| <code>str &#124; None</code> | <code><a href="#menuitem-page"><b>page</b></a></code> | The page it opens, or None. |
| <code>Callable[[], None] &#124; None</code> | <code><a href="#menuitem-on_click"><b>on_click</b></a></code> | The function it calls, or None. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#menuitem-remove"><b>remove</b></a>()</code> | Remove the entry. |

### Property documentation

<a id="menuitem-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: str
```

</div>

The id of the plugin that added it.

<a id="menuitem-menu"></a>

#### `menu`

<div class="api-signature" markdown="1">

```python
menu: str
```

</div>

`"main"` or `"game"`.

<a id="menuitem-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: str
```

</div>

Its id.

<a id="menuitem-page"></a>

#### `page`

<div class="api-signature" markdown="1">

```python
page: str | None
```

</div>

The page it opens, or None.

<a id="menuitem-on_click"></a>

#### `on_click`

<div class="api-signature" markdown="1">

```python
on_click: Callable[[], None] | None
```

</div>

The function it calls, or None.

### Method documentation

<a id="menuitem-remove"></a>

#### `remove`

<div class="api-signature" markdown="1">

```python
def remove() -> None
```

</div>

Remove the entry.

<a id="menu-class"></a>

## Menu class

The main menu or the in-game menu ([main_menu](API-User-interface#main_menu), [game_menu](API-User-interface#game_menu)).

| Returns | Method | Description |
|---|---|---|
| <code><a href="#menuitem-class">MenuItem</a></code> | <code><a href="#menu-add"><b>add</b></a>(label: str, page: str &#124; None = None, on_click: Callable[[], None] &#124; None = None, after: str &#124; None = None, before: str &#124; None = None, huge: bool = False, badge: str &#124; None = None)</code> | Add an entry. |

### Method documentation

<a id="menu-add"></a>

#### `add`

<details class="api-signature" markdown="1">
<summary><code><b>add</b>(label, page, on_click, after, before, huge, badge) -&gt; MenuItem</code></summary>

```python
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

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The entry's text. |
| <code>page</code> | <code>str &#124; None</code> | <code>None</code> | A page of the plugin to open when clicked; give it or `on_click`. |
| <code>on_click</code> | <code>Callable[[], None] &#124; None</code> | <code>None</code> | Called without arguments when clicked. |
| <code>after</code> | <code>str &#124; None</code> | <code>None</code> | Places the entry after the game's entry of that name (at the end when there is none). |
| <code>before</code> | <code>str &#124; None</code> | <code>None</code> | Places the entry before the game's entry of that name. |
| <code>huge</code> | <code>bool</code> | <code>False</code> | True draws it as the game's large entries. |
| <code>badge</code> | <code>str &#124; None</code> | <code>None</code> | A short text shown small beside the label. |

</details>

Add an entry. Without `after`/`before` it goes at the end, before the promotional slot.

<a id="unitmenuitem-class"></a>

## UnitMenuItem class

An entry in the menu a right-click on a unit opens.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#unitmenuitem-owner"><b>owner</b></a></code> | The id of the plugin that added it. |
| <code>str</code> | <code><a href="#unitmenuitem-id"><b>id</b></a></code> | Its id. |
| <code>str</code> | <code><a href="#unitmenuitem-label"><b>label</b></a></code> | Its text. |
| <code>Callable[[<a href="API-World#unit-class">Unit</a>], None]</code> | <code><a href="#unitmenuitem-on_click"><b>on_click</b></a></code> | Called with the unit the menu was opened on. |
| <code>Callable[[<a href="API-World#unit-class">Unit</a>], bool] &#124; None</code> | <code><a href="#unitmenuitem-when"><b>when</b></a></code> | Decides whether it shows for a unit; None: always. |
| <code>bool</code> | <code><a href="#unitmenuitem-alt"><b>alt</b></a></code> <sub>read-only</sub> | True: the entry shows only on Alt + right-click. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#unitmenuitem-remove"><b>remove</b></a>()</code> | Remove the entry. |

### Property documentation

<a id="unitmenuitem-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: str
```

</div>

The id of the plugin that added it.

<a id="unitmenuitem-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: str
```

</div>

Its id.

<a id="unitmenuitem-label"></a>

#### `label`

<div class="api-signature" markdown="1">

```python
label: str
```

</div>

Its text.

<a id="unitmenuitem-on_click"></a>

#### `on_click`

<div class="api-signature" markdown="1">

```python
on_click: Callable[[Unit], None]
```

</div>

Called with the unit the menu was opened on.

<a id="unitmenuitem-when"></a>

#### `when`

<div class="api-signature" markdown="1">

```python
when: Callable[[Unit], bool] | None
```

</div>

Decides whether it shows for a unit; None: always.

<a id="unitmenuitem-alt"></a>

#### `alt`

<div class="api-signature" markdown="1">

```python
alt: bool  # read-only
```

</div>

True: the entry shows only on Alt + right-click.

### Method documentation

<a id="unitmenuitem-remove"></a>

#### `remove`

<div class="api-signature" markdown="1">

```python
def remove() -> None
```

</div>

Remove the entry.

<a id="unitmenu-class"></a>

## UnitMenu class

The menu a right-click on a unit opens ([unit_menu](API-User-interface#unit_menu)).

| Returns | Method | Description |
|---|---|---|
| <code><a href="#unitmenuitem-class">UnitMenuItem</a></code> | <code><a href="#unitmenu-add"><b>add</b></a>(label: str, on_click: Callable[[<a href="API-World#unit-class">Unit</a>], None], when: Callable[[<a href="API-World#unit-class">Unit</a>], bool] &#124; None = None, alt: bool = False)</code> | Add an entry to the menu a right-click on a unit opens, and return it as a [UnitMenuItem](API-User-interface#unitmenuitem-class). |

### Method documentation

<a id="unitmenu-add"></a>

#### `add`

<details class="api-signature" markdown="1">
<summary><code><b>add</b>(label, on_click, when, alt) -&gt; UnitMenuItem</code></summary>

```python
def add(
    label: str,
    on_click: Callable[[Unit], None],
    when: Callable[[Unit], bool] | None = None,
    alt: bool = False,
) -> UnitMenuItem
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>label</code> | <code>str</code> | required | The entry's text. |
| <code>on_click</code> | <code>Callable[[<a href="API-World#unit-class">Unit</a>], None]</code> | required | Called with the [Unit](API-World#unit-class) the menu was opened on. |
| <code>when</code> | <code>Callable[[<a href="API-World#unit-class">Unit</a>], bool] &#124; None</code> | <code>None</code> | Called with the unit; the entry shows when it returns True. None: always. |
| <code>alt</code> | <code>bool</code> | <code>False</code> | True shows the entry only on Alt + right-click. |

</details>

Add an entry to the menu a right-click on a unit opens, and return it as a
[UnitMenuItem](API-User-interface#unitmenuitem-class).

An entry whose `when` raises is left out; set `item.alt` to change `alt` later. A
right-click on a unit opens the menu, in place of the game's ping wheel, when at least one
entry shows for that click.

<a id="panel-class"></a>

## Panel class

A raw HTML panel owned by a plugin.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#panel-owner"><b>owner</b></a></code> | The id of the plugin that owns it. |
| <code>str</code> | <code><a href="#panel-id"><b>id</b></a></code> | Its id. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#panel-send"><b>send</b></a>(evt: str, data: object = None)</code> | Deliver `evt` to this plugin's scripts (<code>api.on(evt,&nbsp;fn)</code>) and to the panel element as a `proleak` DOM event. |
| <code>None</code> | <code><a href="#panel-remove"><b>remove</b></a>()</code> | Remove the panel now. |

### Property documentation

<a id="panel-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: str
```

</div>

The id of the plugin that owns it.

<a id="panel-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: str
```

</div>

Its id.

### Method documentation

<a id="panel-send"></a>

#### `send`

<details class="api-signature" markdown="1">
<summary><code><b>send</b>(evt, data) -&gt; None</code></summary>

```python
def send(evt: str, data: object = None) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>evt</code> | <code>str</code> | required | The event's name. |
| <code>data</code> | <code>object</code> | <code>None</code> | Data that converts to JSON, handed to the handlers. |

</details>

Deliver `evt` to this plugin's scripts (<code>api.on(evt,&nbsp;fn)</code>) and to the panel element as a `proleak` DOM event.

<a id="panel-remove"></a>

#### `remove`

<div class="api-signature" markdown="1">

```python
def remove() -> None
```

</div>

Remove the panel now.

<a id="scripthandle-class"></a>

## ScriptHandle class

A JavaScript file loaded into the game page.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#scripthandle-owner"><b>owner</b></a></code> | The id of the plugin that loaded it. |
| <code>str</code> | <code><a href="#scripthandle-id"><b>id</b></a></code> | Its id. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#scripthandle-remove"><b>remove</b></a>()</code> | Unload the script (its onUnload callbacks run). |

### Property documentation

<a id="scripthandle-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: str
```

</div>

The id of the plugin that loaded it.

<a id="scripthandle-id"></a>

#### `id`

<div class="api-signature" markdown="1">

```python
id: str
```

</div>

Its id.

### Method documentation

<a id="scripthandle-remove"></a>

#### `remove`

<div class="api-signature" markdown="1">

```python
def remove() -> None
```

</div>

Unload the script (its onUnload callbacks run).

<a id="nameplate-class"></a>

## Nameplate class

A label floating above a unit. Removed when the unit dies or is sold, or the plugin unloads; `alive` tells whether the game still shows it.

| Type | Property | Description |
|---|---|---|
| <code>str &#124; None</code> | <code><a href="#nameplate-owner"><b>owner</b></a></code> | The id of the plugin that owns it. |
| <code>int &#124; None</code> | <code><a href="#nameplate-unit"><b>unit</b></a></code> | The id of the unit it floats above; None for a label at a map point. |
| <code>str</code> | <code><a href="#nameplate-text"><b>text</b></a></code> | Its text. |
| <code>bool</code> | <code><a href="#nameplate-alive"><b>alive</b></a></code> <sub>read-only</sub> | False once the game or the plugin removed the label. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#nameplate-set_text"><b>set_text</b></a>(text: str)</code> | Change the label. |
| <code>None</code> | <code><a href="#nameplate-set_style"><b>set_style</b></a>(color: str &#124; None = None, size: float &#124; None = None, spacing: float &#124; None = None)</code> | Change the color, size or spacing of the label; `None` keeps the current one. |
| <code>None</code> | <code><a href="#nameplate-remove"><b>remove</b></a>()</code> | Remove the label now. |

### Property documentation

<a id="nameplate-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: str | None
```

</div>

The id of the plugin that owns it.

<a id="nameplate-unit"></a>

#### `unit`

<div class="api-signature" markdown="1">

```python
unit: int | None
```

</div>

The id of the unit it floats above; None for a label at a map point.

<a id="nameplate-text"></a>

#### `text`

<div class="api-signature" markdown="1">

```python
text: str
```

</div>

Its text.

<a id="nameplate-alive"></a>

#### `alive`

<div class="api-signature" markdown="1">

```python
alive: bool  # read-only
```

</div>

False once the game or the plugin removed the label.

### Method documentation

<a id="nameplate-set_text"></a>

#### `set_text`

<details class="api-signature" markdown="1">
<summary><code><b>set_text</b>(text) -&gt; None</code></summary>

```python
def set_text(text: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The new text. |

</details>

Change the label.

<a id="nameplate-set_style"></a>

#### `set_style`

<details class="api-signature" markdown="1">
<summary><code><b>set_style</b>(color, size, spacing) -&gt; None</code></summary>

```python
def set_style(
    color: str | None = None,
    size: float | None = None,
    spacing: float | None = None,
) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>color</code> | <code>str &#124; None</code> | <code>None</code> | The colour as `"#rrggbb"`. |
| <code>size</code> | <code>float &#124; None</code> | <code>None</code> | The size against the default. |
| <code>spacing</code> | <code>float &#124; None</code> | <code>None</code> | The gap above the health bar, in the bar's own pixels. |

</details>

Change the color, size or spacing of the label; `None` keeps the current one.

<a id="nameplate-remove"></a>

#### `remove`

<div class="api-signature" markdown="1">

```python
def remove() -> None
```

</div>

Remove the label now.

---

[Previous: Timers](API-Timers) | [Next: World](API-World)
