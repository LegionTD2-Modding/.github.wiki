# Chat

```python
from proleak import chat
```

Chat commands and messages.

[Classes](#classes) | [Functions](#functions)

## Classes

| Class | Description |
|---|---|
| <code><a href="#command-class"><b>Command</b></a></code> | A chat command as typed by the player: <code>!name&nbsp;arg1&nbsp;arg2</code>. |

<a id="command-class"></a>

<div class="api-signature" markdown="1">

```python
# A chat command as typed by the player: !name arg1 arg2.
class Command
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

```python
from proleak import chat

@chat.command("echo")                   # !echo a b c
def echo(cmd):
    cmd.reply(f"{cmd.name}: {len(cmd.args)} words, {cmd.raw!r}")
```

</details>

| Property | Type | Description |
|---|---|---|
| <a id="command-name"></a><code><b>name</b></code> | <code>str</code> | The command's name, without the prefix. |
| <a id="command-args"></a><code><b>args</b></code> | <code>list[str]</code> | The words after the name. |
| <a id="command-raw"></a><code><b>raw</b></code> | <code>str</code> | Everything after the name, as typed. |
| <a id="command-owner"></a><code><b>owner</b></code> | <code>str</code> | The id of the plugin that registered it. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#command-reply"><b>reply</b></a>(text: str, color: str &#124; None = None)</code> | <code>None</code> | Answer in the player's own chat (nobody else sees it). |

<a id="command-reply"></a>

<div class="api-signature" markdown="1">

```python
# Answer in the player's own chat (nobody else sees it).
def reply(text: str, color: str | None = None) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The line to show. |
| <code>color</code> | <code>str &#124; None</code> | <code>None</code> | The line's colour as `"#rrggbb"`. None: the chat's normal colour. |

```python
from proleak import chat

@chat.command("ping")
def ping(cmd):
    cmd.reply("pong", color="#33ff33")
```

</details>

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#command"><b>command</b></a>(name: str, fn: Callable[[<a href="#command-class">Command</a>], None] &#124; None = None, send: bool = False)</code> | <code>Callable</code> | Register `<prefix>name` (prefix `!` by default). |
| <code><a href="#say"><b>say</b></a>(text: str, color: str &#124; None = None)</code> | <code>None</code> | Show a line in your own chat only. |
| <code><a href="#send"><b>send</b></a>(text: str)</code> | <code>None</code> | Send a chat message as the player. |

<a id="command"></a>

<div class="api-signature" markdown="1">

```python
# Register <prefix>name (prefix ! by default).
def command(
    name: str,
    fn: Callable[[Command], None] | None = None,
    send: bool = False,
) -> Callable
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

By default the message stays on this client: teammates never see it. `send=True`
lets it go to the server as typed and still runs the handler.

Use as `@chat.command("hello")` or <code>chat.command("hello",&nbsp;fn)</code>. The handler gets a
[Command](API-Chat#command-class). When two plugins register the same name, the first keeps `!name` and
both stay reachable as <code>!&lt;plugin&nbsp;id&gt;:name</code>.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The command's name without its prefix: a to z, 0 to 9, `_` and `-`, at most 32 characters. |
| <code>fn</code> | <code>Callable[[<a href="#command-class">Command</a>], None] &#124; None</code> | <code>None</code> | Called with a [Command](API-Chat#command-class) each time the player types it. None: `command` returns a decorator. |
| <code>send</code> | <code>bool</code> | <code>False</code> | True sends the message on to the server as typed; False keeps it on this client. |

```python
from proleak import chat, world

@chat.command("value")
def value(cmd):
    you = world.player()
    if you is None:
        cmd.reply("not in a game")
        return
    cmd.reply(f"value {you.value}, {len(you.fighters())} fighters")

@chat.command("gl", send=True)          # teammates see "!gl" too
def good_luck(cmd):
    cmd.reply("sent")
```

</details>

---

<a id="say"></a>

<div class="api-signature" markdown="1">

```python
# Show a line in your own chat only.
def say(text: str, color: str | None = None) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The line to show. |
| <code>color</code> | <code>str &#124; None</code> | <code>None</code> | The line's colour as `"#rrggbb"`. None: the chat's normal colour. |

```python
from proleak import chat, on

@on("player.leaked")
def leaked(ev):
    if ev.player.is_local and ev.percent > 0:
        chat.say(f"You leaked {ev.percent:.0f}% of wave {ev.wave}", color="#ff5555")
```

</details>

---

<a id="send"></a>

<div class="api-signature" markdown="1">

```python
# Send a chat message as the player. Needs the actions capability.
def send(text: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary><em>Details</em></summary>

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The message, as the player would type it. |

```python
from proleak import chat, on

@on("game.ended")
def good_game(ev):
    chat.send("gg")
```

</details>

---

[Previous: Camera](API-Camera) | [Next: Errors](API-Errors)
