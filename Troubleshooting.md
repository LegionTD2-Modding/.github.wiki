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

ProLeak hit an error while starting, removed its hooks and stopped Python. The line goes on
with the error itself. The game runs without ProLeak and without plugins. If the error
names `ProLeak/python` or a missing Python file, run the installer again.

## Plugin states

The Mods menu shows each plugin's state, with a reason for every state except `loaded`.

| State | Meaning | What to do |
|---|---|---|
| `loaded` | Running. | |
| `disabled` | Switched off in the Mods menu (saved in `config/proleak.yml`). | Enable it in the Mods menu. |
| `refused` | `plugin.yml` is missing or invalid, the entry file is missing, a dependency did not load, or the module name collides with another plugin. | Fix what the reason names. |
| `unavailable` | The plugin's `proleak:` range excludes this version of ProLeak. | Update the plugin or ProLeak. |
| `faulted` | `on_load` failed, a handler ran past its budget, or the plugin raised five errors within 10 s. | Read the traceback in the plugin's log, then reload it. |

## Installs and updates

| Message | Meaning |
|---|---|
| `the plugin registry could not be reached` | GitHub did not answer. Installed plugins keep running; the Browse tab lists nothing until the next start. |
| `needs ProLeak >=x.y` | The release's `proleak:` range excludes this ProLeak version. Update ProLeak first. |
| `tag vX does not match plugin.yml Y` | The plugin's author tagged the release wrongly. Nothing was installed. |
| `a plugin with the id X is already installed by hand` | Remove `ProLeak/plugins/<id>` to install the registry version. |
| `Install failed: ...` in the Browse tab | The download failed or the release was refused. Nothing was installed. |
| `Update failed: ...` on a plugin | The download failed or the release was refused, and nothing changed; or the new version did not load, and the previous version was put back and loaded again. The text after the colon says which. |
| `SHA256SUMS does not carry a valid signature from a ProLeak release key` | The release was not signed with a ProLeak release key. Nothing was installed or changed. |
| `this ProLeak build has no release key to check updates with` | This copy of ProLeak cannot check signatures. Run the installer to update. |
| `checksum mismatch` on a ProLeak update | The download was damaged or altered. Nothing changed; try again later. |
| `a ProLeak update was interrupted; the previous version was restored; restart the game to run it` | The game closed while files were being replaced. This start put the previous version back and left ProLeak off for the session; the next start runs it. |

## Another game version

    built for game 26.10a, running 26.10b; 3 changed, 0 missing (checked in 410 ms)
    changed: method Assets.Api.HudApi::TryHireUnit(System.Int16,System.String):System.Boolean (actions.hire): its code or signature changed

The game updated after this ProLeak was built. At start ProLeak compares every part of the game
it uses with the build, and switches off only what depends on a part that changed: an event, a
player action, the recorder, the local server, the world API, and so on. The rest works as
usual. Mods > Advanced > Game version lists each part that is off and why.

| State | Meaning |
|---|---|
| changed | Off. **Run anyway** turns it back on, at each start too, until the game no longer changes it; it may misbehave. |
| missing | Off. The game no longer has something it needs, so it cannot run. |
| failed | Off until the game restarts: ProLeak's code inside the game threw, and the log has the error. |
| running anyway | Turned back on. Each start says so in a toast. |

A part run anyway stays on at each start while the game still changes it; once the game no
longer does, or no longer has what it needs, it leaves the list. If the game does not close
cleanly while parts run anyway, the next start leaves them off and says so; **Run anyway**
turns them back on. A part run anyway that fails is also taken off the list.

When the game's UI itself changed, the Game version panel cannot open. Write the parts to run
anyway in `ProLeak/config/run-anyway.json`:

```json
{"features": ["ui"]}
```

The recorder runs only while the game still sends its login ticket on the channel the recorder
leaves out; if that changed, recording stays off and cannot be turned back on.

`the server sent X (2, 371), which ProLeak does not know` means the server sends a message this
ProLeak was not built for. `the game left 4 bytes of X unread` means a message's format changed;
recordings that hold it do not play back. A ProLeak release built for the new game version
fixes all of these.

---

[Previous: Server rules](Server-rules) | [Next: Replaying your games](Replaying-your-games)
