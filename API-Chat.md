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

| Returns | Function | Description |
|---|---|---|
| <code>Callable</code> | <code><a href="#command"><b>command</b></a>(name: str, fn: Callable[[<a href="#command-class">Command</a>], None] &#124; None = None, send: bool = False)</code> | Register `<prefix>name` (prefix `!` by default). |
| <code>None</code> | <code><a href="#say"><b>say</b></a>(text: str, color: str &#124; None = None)</code> | Show a line in your own chat only. |
| <code>None</code> | <code><a href="#send"><b>send</b></a>(text: str)</code> | Send a chat message as the player. |

## Function documentation

<a id="command"></a>

### `command`

<details class="api-signature" markdown="1">
<summary><code><b>command</b>(name, fn, send) -&gt; Callable</code></summary>

```python
def command(
    name: str,
    fn: Callable[[Command], None] | None = None,
    send: bool = False,
) -> Callable
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>name</code> | <code>str</code> | required | The command's name without its prefix: a to z, 0 to 9, `_` and `-`, at most 32 characters. |
| <code>fn</code> | <code>Callable[[<a href="#command-class">Command</a>], None] &#124; None</code> | <code>None</code> | Called with a [Command](API-Chat#command-class) each time the player types it. None: `command` returns a decorator. |
| <code>send</code> | <code>bool</code> | <code>False</code> | True sends the message on to the server as typed; False keeps it on this client. |

</details>

Register `<prefix>name` (prefix `!` by default).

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

<a id="say"></a>

### `say`

<details class="api-signature" markdown="1">
<summary><code><b>say</b>(text, color) -&gt; None</code></summary>

```python
def say(text: str, color: str | None = None) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The line to show. |
| <code>color</code> | <code>str &#124; None</code> | <code>None</code> | The line's colour as `"#rrggbb"`. None: the chat's normal colour. |

</details>

Show a line in your own chat only.


Args:
    text: The line to show.
    color: The line's colour as `"#rrggbb"`. None: the chat's normal colour.

<a id="send"></a>

### `send`

<details class="api-signature" markdown="1">
<summary><code><b>send</b>(text) -&gt; None</code></summary>

```python
def send(text: str) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The message, as the player would type it. |

</details>

Send a chat message as the player. Needs the `actions` capability.


Args:
    text: The message, as the player would type it.

<a id="command-class"></a>

## Command class

A chat command as typed by the player: <code>!name&nbsp;arg1&nbsp;arg2</code>.

| Type | Property | Description |
|---|---|---|
| <code>str</code> | <code><a href="#command-name"><b>name</b></a></code> | The command's name, without the prefix. |
| <code>list[str]</code> | <code><a href="#command-args"><b>args</b></a></code> | The words after the name. |
| <code>str</code> | <code><a href="#command-raw"><b>raw</b></a></code> | Everything after the name, as typed. |
| <code>str</code> | <code><a href="#command-owner"><b>owner</b></a></code> | The id of the plugin that registered it. |

| Returns | Method | Description |
|---|---|---|
| <code>None</code> | <code><a href="#command-reply"><b>reply</b></a>(text: str, color: str &#124; None = None)</code> | Answer in the player's own chat (nobody else sees it). |

### Property documentation

<a id="command-name"></a>

#### `name`

<div class="api-signature" markdown="1">

```python
name: str
```

</div>

The command's name, without the prefix.

<a id="command-args"></a>

#### `args`

<div class="api-signature" markdown="1">

```python
args: list[str]
```

</div>

The words after the name.

<a id="command-raw"></a>

#### `raw`

<div class="api-signature" markdown="1">

```python
raw: str
```

</div>

Everything after the name, as typed.

<a id="command-owner"></a>

#### `owner`

<div class="api-signature" markdown="1">

```python
owner: str
```

</div>

The id of the plugin that registered it.

### Method documentation

<a id="command-reply"></a>

#### `reply`

<details class="api-signature" markdown="1">
<summary><code><b>reply</b>(text, color) -&gt; None</code></summary>

```python
def reply(text: str, color: str | None = None) -> None
```

| Argument | Type | Default | Description |
|---|---|---|---|
| <code>text</code> | <code>str</code> | required | The line to show. |
| <code>color</code> | <code>str &#124; None</code> | <code>None</code> | The line's colour as `"#rrggbb"`. None: the chat's normal colour. |

</details>

Answer in the player's own chat (nobody else sees it).


Args:
    text: The line to show.
    color: The line's colour as `"#rrggbb"`. None: the chat's normal colour.

---

[Previous: Camera](API-Camera) | [Next: Errors](API-Errors)
