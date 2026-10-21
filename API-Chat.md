# Chat

| | |
|---|---|
| Import | <code>from&nbsp;proleak&nbsp;import&nbsp;chat</code> |

Chat commands and messages.

## Classes

| Class | |
|---|---|
| <code><a href="#command-class"><b>Command</b></a></code> | A chat command as typed by the player: <code>!name&nbsp;arg1&nbsp;arg2</code>. |

## Functions

| Returns | Function | |
|---|---|---|
| <code>Callable</code> | <code><a href="#command"><b>command</b></a>(name: str, fn: Callable[[<a href="#command-class">Command</a>], None] &#124; None = None, send: bool = False)</code> | Register `<prefix>name` (prefix `!` by default). |
| <code>None</code> | <code><a href="#say"><b>say</b></a>(text: str, color: str &#124; None = None)</code> | Show a line in your own chat only. |
| <code>None</code> | <code><a href="#send"><b>send</b></a>(text: str)</code> | Send a chat message as the player. |

## Function documentation

<a id="command"></a>

### command

<pre><b>command</b>(name: str, fn: Callable[[<a href="#command-class">Command</a>], None] | None = None, send: bool = False) -&gt; Callable</pre>

Register `<prefix>name` (prefix `!` by default).

By default the message stays on this client: teammates never see it. `send=True`
lets it go to the server as typed and still runs the handler.

Use as `@chat.command("hello")` or <code>chat.command("hello",&nbsp;fn)</code>. The handler gets a
[Command](API-Chat#command-class). When two plugins register the same name, the first keeps `!name` and
both stay reachable as <code>!&lt;plugin&nbsp;id&gt;:name</code>.

<a id="say"></a>

### say

<pre><b>say</b>(text: str, color: str | None = None) -&gt; None</pre>

Show a line in your own chat only. `color` is `"#rrggbb"` (default: normal chat colour).

<a id="send"></a>

### send

<pre><b>send</b>(text: str) -&gt; None</pre>

Send a chat message as the player. Needs the `actions` capability.

<a id="command-class"></a>

## Command class

A chat command as typed by the player: <code>!name&nbsp;arg1&nbsp;arg2</code>.

| Type | Property | |
|---|---|---|
| <code>str</code> | <code><a href="#command-name"><b>name</b></a></code> | The command's name, without the prefix. |
| <code>list[str]</code> | <code><a href="#command-args"><b>args</b></a></code> | The words after the name. |
| <code>str</code> | <code><a href="#command-raw"><b>raw</b></a></code> | Everything after the name, as typed. |
| <code>str</code> | <code><a href="#command-owner"><b>owner</b></a></code> | The id of the plugin that registered it. |

| Returns | Method | |
|---|---|---|
| <code>None</code> | <code><a href="#command-reply"><b>reply</b></a>(text: str, color: str &#124; None = None)</code> | Answer in the player's own chat (nobody else sees it). |

### Property documentation

<a id="command-name"></a>

#### name

<pre><b>name</b>: str</pre>

The command's name, without the prefix.

<a id="command-args"></a>

#### args

<pre><b>args</b>: list[str]</pre>

The words after the name.

<a id="command-raw"></a>

#### raw

<pre><b>raw</b>: str</pre>

Everything after the name, as typed.

<a id="command-owner"></a>

#### owner

<pre><b>owner</b>: str</pre>

The id of the plugin that registered it.

### Method documentation

<a id="command-reply"></a>

#### reply

<pre><b>reply</b>(text: str, color: str | None = None) -&gt; None</pre>

Answer in the player's own chat (nobody else sees it). `color` is `"#rrggbb"`.

---

[Previous: Camera](API-Camera) | [Next: Cosmetics](API-Cosmetics)
