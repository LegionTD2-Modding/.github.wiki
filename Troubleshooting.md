# Troubleshooting

**Contents**

- [Logs](#logs)
- [ProLeak failed to start](#proleak-failed-to-start)
- [Plugin states](#plugin-states)
- [Installs and updates](#installs-and-updates)
- [Another game version](#another-game-version)

## Logs

| Where | What |
|---|---|
| `BepInEx/LogOutput.log` | Everything: BepInEx, the core (`ProLeak/core`) and every plugin (`ProLeak/<id>`). |
| `ProLeak/logs/core.log` | The core alone. |
| `ProLeak/logs/<id>.log` | One plugin. Files rotate at 5 MB, and three old files are kept. |
| Mods menu, Logs tab | The last 200 lines, in the game. |

## ProLeak failed to start

    ProLeak failed to start; the game runs unmodified.

ProLeak hit an error while starting and switched itself off: the game runs without ProLeak and
its plugins. The rest of the line is the error. If it names `ProLeak/python` or a missing
Python file, run the installer again.

## Plugin states

The Mods menu shows each plugin's state, with a reason for every state except `loaded`.

| State | Meaning | What to do |
|---|---|---|
| `loaded` | Running. | |
| `disabled` | Switched off in the Mods menu (saved in `config/proleak.yml`). | Enable it in the Mods menu. |
| `refused` | `plugin.yml` is missing or invalid, the entry file is missing, a dependency did not load, or the module name collides with another plugin. | Fix what the reason names. |
| `unavailable` | The plugin's `proleak:` range excludes this version of ProLeak. | Update the plugin or ProLeak. |
| `faulted` | `on_load` failed, handlers ran past their budget three times within 10 s, or the plugin raised five errors within 10 s. | Read the traceback in the plugin's log, then reload it. |

## Installs and updates

| Message | Meaning |
|---|---|
| <code>the&nbsp;plugin&nbsp;registry&nbsp;could&nbsp;not&nbsp;be&nbsp;reached</code> | GitHub did not answer. Installed plugins keep running; the Browse tab lists nothing until the next start. |
| <code>needs&nbsp;ProLeak&nbsp;&gt;=x.y</code> | The release's `proleak:` range excludes this ProLeak version. Update ProLeak first. |
| <code>tag&nbsp;vX&nbsp;does&nbsp;not&nbsp;match&nbsp;plugin.yml&nbsp;Y</code> | The plugin's author tagged the release wrongly. Nothing was installed. |
| <code>a&nbsp;plugin&nbsp;with&nbsp;the&nbsp;id&nbsp;X&nbsp;is&nbsp;already&nbsp;installed&nbsp;by&nbsp;hand</code> | Remove `ProLeak/plugins/<id>` to install the registry version. |
| <code>Install&nbsp;failed:&nbsp;...</code> in the Browse tab | The download failed or the release was refused. Nothing was installed. |
| <code>Update&nbsp;failed:&nbsp;...</code> on a plugin | The download failed or the release was refused, and nothing changed; or the new version did not load, and the previous version was put back and loaded again. The text after the colon says which. |
| <code>SHA256SUMS&nbsp;does&nbsp;not&nbsp;carry&nbsp;a&nbsp;valid&nbsp;signature&nbsp;from&nbsp;a&nbsp;ProLeak&nbsp;release&nbsp;key</code> | The release was not signed with a ProLeak release key. Nothing was installed or changed. |
| <code>this&nbsp;ProLeak&nbsp;build&nbsp;has&nbsp;no&nbsp;release&nbsp;key&nbsp;to&nbsp;check&nbsp;updates&nbsp;with</code> | This copy of ProLeak cannot check signatures. Run the installer to update. |
| <code>checksum&nbsp;mismatch</code> on a ProLeak update | The download was damaged or altered. Nothing changed; try again later. |
| <code>a&nbsp;ProLeak&nbsp;update&nbsp;was&nbsp;interrupted;&nbsp;the&nbsp;previous&nbsp;version&nbsp;was&nbsp;restored;&nbsp;restart&nbsp;the&nbsp;game&nbsp;to&nbsp;run&nbsp;it</code> | The game closed while files were being replaced. This start put the previous version back and left ProLeak off for the session; the next start runs it. |

## Another game version

    built for game 26.10a, running 26.10b; 3 changed, 0 missing (checked in 410 ms)
    changed: method Assets.Api.HudApi::TryHireUnit(System.Int16,System.String):System.Boolean (actions.hire): its code or signature changed

The game updated after this ProLeak was built. At start ProLeak checks every part of the game it
uses, and switches off only the features that depend on a part that changed (an event, a
player action, the recorder, and so on). The rest works as usual.
<code>Mods&nbsp;&gt;&nbsp;Advanced&nbsp;&gt;&nbsp;Game&nbsp;version</code> lists each feature that is off and why.

| State | Meaning |
|---|---|
| changed | Off. **Run anyway** turns it back on, at each start too, until the game no longer changes it; it may misbehave. |
| missing | Off. The game no longer has something it needs, so it cannot run. |
| failed | Off until the game restarts: it hit an error, and the log has it. |
| running anyway | Turned back on. Each start says so in a toast. |

If the game crashes while features run anyway, the next start leaves them off and says so;
**Run anyway** turns them back on.

When the game's UI itself changed, the Game version panel cannot open. Write the parts to run
anyway in `ProLeak/config/run-anyway.json`:

```json
{"features": ["ui"]}
```

The recorder is the exception: if the game changed how it logs in, recording stays off and
cannot be run anyway, so a recording never holds your login.

<code>the&nbsp;server&nbsp;sent&nbsp;X&nbsp;(2,&nbsp;371),&nbsp;which&nbsp;ProLeak&nbsp;does&nbsp;not&nbsp;know</code> means the server sends a message this
ProLeak was not built for. <code>the&nbsp;game&nbsp;left&nbsp;4&nbsp;bytes&nbsp;of&nbsp;X&nbsp;unread</code> means a message's format changed;
recordings that hold it do not play back. A ProLeak release built for the new game version
fixes all of these.

---

[Previous: Plugin permissions](Plugin-permissions) | [Next: Replay your games](Replay-your-games)
