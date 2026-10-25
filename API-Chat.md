# Chat

```python
from proleak import chat
```

Chat commands and messages.

## Classes

| Class | Description |
|---|---|
| <code><a href="#command-class"><b>Command</b></a></code> | A chat command as typed by the player: <code>!name&nbsp;arg1&nbsp;arg2</code>. |

## Functions

| Function | Returns | Description |
|---|---|---|
| <code><a href="#command"><b>command</b></a>(name: str, fn: Callable[[<a href="#command-class">Command</a>], None] &#124; None = None, send: bool = False)</code> | <code>Callable</code> | Register `<prefix>name` (prefix `!` by default). |
| <code><a href="#say"><b>say</b></a>(text: str, color: str &#124; None = None)</code> | <code>None</code> | Show a line in your own chat only. |
| <code><a href="#send"><b>send</b></a>(text: str)</code> | <code>None</code> | Send a chat message as the player. |

## Function documentation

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
<summary>Details</summary>

By default the message stays on this client: teammates never see it. `send=True`
lets it go to the server as typed and still runs the handler.

Use as `@chat.command("hello")` or <code>chat.command("hello",&nbsp;fn)</code>. The handler gets a
[Command](API-Chat#command-class). When two plugins register the same name, the first keeps `!name` and
both stay reachable as <code>!&lt;plugin&nbsp;id&gt;:name</code>.

Args:
    name: The command's name without its prefix: a to z, 0 to 9, `_` and `-`, at most 32
        characters.
    fn: Called with a [Command](API-Chat#command-class) each time the player types it. None:
        `command` returns a decorator.
    send: True sends the message on to the server as typed; False keeps it on this client.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The command's name without its prefix: a to z, 0 to 9, `_` and `-`, at most 32 characters. |
| <code>fn</code> | <code>Callable[[<a href="#command-class">Command</a>], None] &#124; None</code> | <code>None</code> | Called with a [Command](API-Chat#command-class) each time the player types it. None: `command` returns a decorator. |
| <code>send</code> | <code>bool</code> | <code>False</code> | True sends the message on to the server as typed; False keeps it on this client. |

</details>

<a id="say"></a>

<div class="api-signature" markdown="1">

```python
# Show a line in your own chat only.
def say(text: str, color: str | None = None) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

Args:
    text: The line to show.
    color: The line's colour as `"#rrggbb"`. None: the chat's normal colour.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The line to show. |
| <code>color</code> | <code>str &#124; None</code> | <code>None</code> | The line's colour as `"#rrggbb"`. None: the chat's normal colour. |

</details>

<a id="send"></a>

<div class="api-signature" markdown="1">

```python
# Send a chat message as the player. Needs the actions capability.
def send(text: str) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

Args:
    text: The message, as the player would type it.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The message, as the player would type it. |

</details>

<a id="command-class"></a>

<div class="api-signature" markdown="1">

```python
# A chat command as typed by the player: !name arg1 arg2.
class Command
```

</div>

| Property | Type | Description |
|---|---|---|
| <code><a href="#command-name"><b>name</b></a></code> | <code>str</code> | The command's name, without the prefix. |
| <code><a href="#command-args"><b>args</b></a></code> | <code>list[str]</code> | The words after the name. |
| <code><a href="#command-raw"><b>raw</b></a></code> | <code>str</code> | Everything after the name, as typed. |
| <code><a href="#command-owner"><b>owner</b></a></code> | <code>str</code> | The id of the plugin that registered it. |

| Method | Returns | Description |
|---|---|---|
| <code><a href="#command-reply"><b>reply</b></a>(text: str, color: str &#124; None = None)</code> | <code>None</code> | Answer in the player's own chat (nobody else sees it). |

### Property documentation

<a id="command-name"></a>

<div class="api-signature" markdown="1">

```python
# The command's name, without the prefix.
name: str
```

</div>

<a id="command-args"></a>

<div class="api-signature" markdown="1">

```python
# The words after the name.
args: list[str]
```

</div>

<a id="command-raw"></a>

<div class="api-signature" markdown="1">

```python
# Everything after the name, as typed.
raw: str
```

</div>

<a id="command-owner"></a>

<div class="api-signature" markdown="1">

```python
# The id of the plugin that registered it.
owner: str
```

</div>

### Method documentation

<a id="command-reply"></a>

<div class="api-signature" markdown="1">

```python
# Answer in the player's own chat (nobody else sees it).
def reply(text: str, color: str | None = None) -> None
```

</div>

<details class="api-details" markdown="1">
<summary>Details</summary>

Args:
    text: The line to show.
    color: The line's colour as `"#rrggbb"`. None: the chat's normal colour.

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The line to show. |
| <code>color</code> | <code>str &#124; None</code> | <code>None</code> | The line's colour as `"#rrggbb"`. None: the chat's normal colour. |

</details>

---

[Previous: Camera](API-Camera) | [Next: Errors](API-Errors)
