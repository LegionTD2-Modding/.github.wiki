# User interface

Module `proleak.ui`.

Game UI: menu entries, pages built from widgets, popups and toasts, and raw HTML panels.

Pages are drawn by the game's own React and components. Everything a plugin creates is
removed when it unloads.

<details>
<summary>Classes and functions (39)</summary>

**Classes**

- [State](#state)
- [SettingBinding](#settingbinding)
- [MenuItem](#menuitem)
- [UnitMenuItem](#unitmenuitem)
- [Panel](#panel)
- [ScriptHandle](#scripthandle)
- [Nameplate](#nameplate)

**Functions**

- [state](#state-1)
- [setting](#setting)
- [text](#text)
- [heading](#heading)
- [button](#button)
- [toggle](#toggle)
- [slider](#slider)
- [choice](#choice)
- [multi](#multi)
- [key](#key)
- [color](#color)
- [input](#input)
- [image](#image)
- [row](#row)
- [column](#column)
- [group](#group)
- [table](#table)
- [entry](#entry)
- [settings_form](#settings_form)
- [tab](#tab)
- [page](#page)
- [open](#open)
- [refresh](#refresh)
- [close](#close)
- [popup](#popup)
- [toast](#toast)
- [panel](#panel-1)
- [on_js](#on_js)
- [script](#script)
- [nameplate](#nameplate-1)
- [nameplates](#nameplates)
- [world_text](#world_text)

</details>

## State

```python
State(value)
```

A value widgets can bind to. Setting `.value` redraws the bound widgets.

## SettingBinding

```python
SettingBinding(key)
```

Binds a widget to one of the plugin's settings (saved, validated against plugin.yml).

## state

```python
state(value)
```

A [State](API-User-interface#state) holding `value`.

## setting

```python
setting(key)
```

Bind a widget to the plugin setting `key`.

## text

```python
text(s)
```

A line of text.

## heading

```python
heading(s)
```

A section heading.

## button

```python
button(label, on_click=None, style='standard', tone=None)
```

A button; `style` is `standard`, `emphasized` or `text` (the game's menu buttons), or
`small` (a compact button for lists). A small button's `tone` is `primary` (the game's gold
button, for the main action), `quiet` (dimmed, for secondary actions) or `danger` (red, for
an action that removes something).

## toggle

```python
toggle(label, bind=None, on_change=None)
```

An On/Off toggle, like the game options. `bind` is a [state](API-User-interface#state) or [setting](API-User-interface#setting).

## slider

```python
slider(label, min, max, step=1, bind=None, on_change=None)
```

A number slider from `min` to `max`.

## choice

```python
choice(label, options, bind=None, on_change=None)
```

A drop-down of `options` (strings).

## multi

```python
multi(label, options, bind=None, on_change=None)
```

A drop-down where any number of `options` (strings) can be ticked; its value is the list of
ticked options.

## key

```python
key(label, bind=None, on_change=None)
```

A key binding: click it, then press a key; its value is the key's Unity name (`"V"`,
`"F12"`). Escape cancels.

## color

```python
color(label, bind=None, on_change=None)
```

A color field showing its `#rrggbb` code; clicking the code opens a color picker.

## input

```python
input(label, bind=None, on_change=None)
```

A one-line text field; reports on Enter or when it loses focus.

## image

```python
image(src)
```

An image from the game's UI files (for example `hud/img/icons/Gold.png`).

## row

```python
row(*widgets, align='start')
```

Widgets side by side: from the left (`align="start"`), against the right (`"end"`), or
from the left with the last one against the right (`"split"`).

## column

```python
column(*widgets)
```

Widgets stacked.

## group

```python
group(*widgets)
```

Widgets stacked in a framed box, one entry of a list.

## table

```python
table(headers, rows)
```

A table of strings.

## entry

```python
entry(title, *lines, buttons=(), badge=None, tone='neutral', author=None, version=None)
```

One entry of a list: a framed box with a heading, lines of text and small buttons.

`buttons` is a list of `(label, on_click)` pairs, or `(label, on_click, button_tone)` with
`primary` or `quiet` as for [button](API-User-interface#button). Empty lines are left out. `badge`
is a short status shown small beside the title, coloured by `tone`: `neutral`, `good`
(green), `bad` (red) or `busy` (amber). `author` and `version` close the entry as
"By author (vversion)".

## settings_form

```python
settings_form()
```

Widgets for every setting the calling plugin declares (`settings.add` or plugin.yml), the
same form the Mods menu shows. Changes are validated and saved like `settings.set`.

## tab

```python
tab(label, *widgets)
```

One tab of a page's `tabs` (the builder's `p.tabs(...)`).

## page

```python
page(name, title=None)
```

Decorator: `fn(p)` builds the page `name`. Open it with [open](API-User-interface#open) or a menu item.

## open

```python
open(name)
```

Show the page `name` of the calling plugin.

## refresh

```python
refresh(name)
```

Run the builder of the calling plugin's page `name` again if it is open.

## close

```python
close(name)
```

Close the page `name` if it is open (back to the launcher).

## MenuItem

```python
MenuItem(owner, menu, item_id, page_name, on_click)
```

An entry in the main or in-game menu.

### remove

```python
remove()
```

Remove the entry.

## UnitMenuItem

```python
UnitMenuItem(owner, item_id, label, on_click, when, alt)
```

An entry in the menu a right-click on a unit opens.

### alt

True: the entry shows only on Alt + right-click.

### remove

```python
remove()
```

Remove the entry.

## popup

```python
popup(title, text, buttons=('OK',), on_result=None)
```

A modal popup; `on_result(label)` gets the clicked button's label.

## toast

```python
toast(text, header='', seconds=4)
```

A short notification in the corner of the screen.

## Panel

```python
Panel(owner, pid)
```

A raw HTML panel owned by a plugin.

### send

```python
send(evt, data=None)
```

Deliver `evt` to this plugin's scripts (`api.on(evt, fn)`) and to the panel element as a `proleak` DOM event.

### remove

```python
remove()
```

Remove the panel now.

## panel

```python
panel(name, html, css='', anchor='top-right')
```

Raw HTML in a corner of the screen. Elements with `data-proleak-evt` call [on_js](API-User-interface#on_js) handlers.

## on_js

```python
on_js(evt, fn=None)
```

Handle `evt` sent by this plugin's panels and scripts (decorator or call).

## ScriptHandle

```python
ScriptHandle(owner, sid)
```

A JavaScript file loaded into the game page.

### remove

```python
remove()
```

Unload the script (its onUnload callbacks run).

## script

```python
script(path)
```

Load `path` (a .js file inside the plugin folder) into the game page.

## Nameplate

```python
Nameplate(token, owner=None, unit=None, text='')
```

A label floating above a unit. Removed when the unit dies or is sold, or the plugin
unloads; `alive` tells whether the game still shows it.

### alive

False once the game or the plugin removed the label.

### set_text

```python
set_text(text)
```

Change the label.

### set_style

```python
set_style(color=None, size=None, spacing=None)
```

Change the color, size or spacing of the label; `None` keeps the current one.

### remove

```python
remove()
```

Remove the label now.

## nameplate

```python
nameplate(unit_id, text, color=None, size=1.0, name_suffix=False, spacing=16)
```

A text label above `unit_id`; one per unit for each plugin.

Calling it again for the same unit updates that label's text and style and returns it. `color`
is `"#rrggbb"`. The label scales with the unit's health bar as the camera zooms. `spacing`
is the gap between the top of the bar and the bottom of the label, in the bar's own pixels; a
negative value moves the label down onto or below the bar. `color`, `size` and
`spacing` also take `ui.setting(key)`: the label then follows that setting as it changes.

With `name_suffix=True` the text also appears in brackets after the unit's name when the
player selects it (the unit fighting for a placed fighter in a wave counts as that fighter).

## nameplates

```python
nameplates(unit=None)
```

The calling plugin's labels the game still shows, or only the one on `unit`.

## world_text

```python
world_text(x, z, text, color=None, size=1.0)
```

A text label at map point `(x, z)`. Returns a [Nameplate](API-User-interface#nameplate).

---

[Previous: Timers](API-Timers) | [Next: World](API-World)
