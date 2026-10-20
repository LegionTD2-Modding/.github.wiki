# Chat

Module `proleak.chat`.

Chat commands and messages.

**Classes**

- [Command](#command)

**Functions**

- [command](#command-1)
- [say](#say)
- [send](#send)

## Command

```python
Command(name, args, raw, owner)
```

A chat command as typed by the player: `!name arg1 arg2`.

### reply

```python
reply(text, color=None)
```

Answer in the player's own chat (nobody else sees it). `color` is `"#rrggbb"`.

## command

```python
command(name, fn=None, send=False)
```

Register `<prefix>name` (prefix `!` by default).

By default the message stays on this client: teammates never see it. `send=True`
lets it go to the server as typed and still runs the handler.

Use as `@chat.command("hello")` or `chat.command("hello", fn)`. The handler gets a
[Command](API-Chat#command). When two plugins register the same name, the first keeps `!name` and
both stay reachable as `!<plugin id>:name`.

## say

```python
say(text, color=None)
```

Show a line in your own chat only. `color` is `"#rrggbb"` (default: normal chat colour).

## send

```python
send(text)
```

Send a chat message as the player. Needs the `actions` capability.

---

[Previous: Camera](API-Camera) | [Next: Errors](API-Errors)
