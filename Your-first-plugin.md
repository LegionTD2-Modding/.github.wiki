# Your first plugin

This tutorial builds a small plugin: a toast at the start of every wave, a chat command, and a
setting the player can change from the Mods menu. It takes about ten minutes and needs ProLeak
[installed](Installing) and the game running.

**Contents**

- [1. Make the plugin folder](#1-make-the-plugin-folder)
- [2. Load it](#2-load-it)
- [3. Add a chat command](#3-add-a-chat-command)
- [4. Add a setting](#4-add-a-setting)
- [A bigger example](#a-bigger-example)
- [Where to go next](#where-to-go-next)

## 1. Make the plugin folder

A plugin is a folder in `ProLeak/plugins/` inside the game folder. The folder name is the
plugin id. Make `ProLeak/plugins/my.wave-toast/` and put a `plugin.yml` in it:

```yaml
id: my.wave-toast
name: Wave toast
version: 0.1.0
author: me
description: Says what each wave is and how your value compares.
proleak: ">=0.1"
```

Every key is described in [Plugin basics](Plugin-basics#pluginyml). Then a `main.py`
beside it:

```python
from proleak import on, ui, world


@on("wave.started")
def announce(ev):
    you = world.player()
    if you is None:
        return
    wave = ev.info
    ui.toast(f"{wave.name}: recommended value {wave.recommended_value}, yours {you.value}",
             header=f"Wave {ev.wave}")
```

- `@on("wave.started")` calls `announce` each time a wave number shows. [Handling
  events](Handling-events) explains handlers, and [Events](Events) lists every event.
- `ev.info` is the wave's data record (`data.WaveInfo`): its name, unit, count and recommended
  value.
- `world.player()` is you: a `Player` with your gold, value, fighters and more. It is None
  outside a game.

## 2. Load it

Start the game. ProLeak finds plugin folders as the game starts, so a folder made while the
game runs needs a restart. Open **Mods**: the page lists **Wave toast** as `loaded`. Play a game
and a toast shows at each wave.

After a change to `main.py`, press **Reload** on the plugin in the Mods page.

> [!TIP]
> **Reload on save**
>
> With `dev: true` in `ProLeak/config/proleak.yml`, ProLeak reloads a plugin each time a file
> in its folder changes. Save `main.py` and the new code runs at once.

When something goes wrong the plugin shows another state with the reason, and its traceback
goes to the **Logs** tab of the Mods page and to `ProLeak/logs/my.wave-toast.log`. See
[Troubleshooting](Troubleshooting#plugin-states).

## 3. Add a chat command

Commands stay on your client: teammates never see them. Add to `main.py`:

```python
from proleak import chat


@chat.command("value")
def value(cmd):
    you = world.player()
    if you is None:
        cmd.reply("not in a game")
        return
    cmd.reply(f"value {you.value}, {len(you.fighters())} fighters", color="#33ff33")
```

Type `!value` in the game chat. The reply shows in your chat only.

## 4. Add a setting

A setting gets a form in the Mods menu without any UI code. Make the toast optional:

```python
from proleak import settings

show_toast = settings.add("show_toast", True, label="Toast each wave")


@on("wave.started")
def announce(ev):
    if not show_toast.value:
        return
    ...
```

The plugin now has a **Settings** button in the Mods menu. The value is saved in
`ProLeak/config/my.wave-toast.yml` and survives restarts. [Plugin settings](Plugin-settings)
covers numbers, choices, colors and keys.

## A bigger example

This plugin puts a name from a list above each fighter you place, in a color the player picks:

```python
from proleak import on, settings, ui

tag_color = settings.add("tag_color", "#9146ff", type="color", label="Tag color")
_names = ["alice", "bob", "carol"]
_carried = {}           # unit id -> name


@on("unit.built")
def name_fighter(ev):
    if not ev.player.is_local:
        return
    free = [n for n in _names if n not in _carried.values()]
    if free:
        _carried[ev.unit.id] = free[0]
        ui.nameplate(ev.unit, free[0], color=tag_color, name_suffix=True)


@on("unit.sold")
def free_name(ev):
    _carried.pop(ev.unit.id, None)
```

- `unit.built` fires once for each fighter any player places; `ev.player.is_local` keeps yours.
- A fighter keeps its unit id, and so its nameplate, when it is upgraded. During a wave a
  separate unit fights for the placed fighter; the nameplate follows that unit and comes back
  after the wave.
- Selling the fighter removes its nameplate, and `unit.sold` frees the name.
- Passing the setting itself as `color=` makes the nameplate change color as soon as the
  player changes the setting.

## Where to go next

| To | Read |
|---|---|
| Understand the folder, `plugin.yml` and when your code runs | [Plugin basics](Plugin-basics) |
| React to more of the game | [Handling events](Handling-events) |
| Show menus, pages and popups | [User interface](User-interface) |
| Read players, units and game data | [Players, units and game data](Players-units-and-game-data) |
| Share the plugin | [Publishing plugins](Publishing-plugins) |

---

[Previous: Local games](Local-games) | [Next: Plugin basics](Plugin-basics)
