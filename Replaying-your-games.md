# Replaying your games

ProLeak can save every game you play, official or local, and play it back later in the game:
as a spectator, or from your own seat with your HUD. A recording is a single file you can keep
and share.

**Contents**

- [Recording your games](#recording-your-games)
- [Watching a recording](#watching-a-recording)
- [What a recording holds](#what-a-recording-holds)
- [Reading a recording](#reading-a-recording)
- [The file format](#the-file-format)

## Recording your games

In the game, Mods > Recordings > **Start recording games**. In `ProLeak/config/proleak.yml`:

```yaml
record: true   # record every game to ProLeak/recordings
```

A game records when the setting is on as its server first welcomes the client. Turning it on
or off during a game applies from the next game, so a recording always starts at its game's
start. If the connection drops and the client joins the same game again, the recording goes on
in the same file.

Each game becomes `ProLeak/recordings/<date>-<time>-<game id>.ltd2demo`. When a game's file is closed
whole, a toast says so ("Game saved"); if it could not be written whole, the toast says why.

## Watching a recording

Mods > Recordings lists the newest recordings under Record games, in the style of the game's
match history: the result, the queue, the last wave and the date, then the recorded player's
value, workers, income, leak ratio, build, opening and legion. A recording made before ProLeak
kept that line shows the result, queue, wave and date only. Under each game sit **Watch**,
**Watch as player** and, on the right, **Delete** (which asks first).

The game's own match history (Profile > Match History) gets a **Watch** button beside the date of
each game that has a recording; it plays the recording as the Recordings list's **Watch** does.

A long game is read in the background first; it starts once read. Recordings play whether
Record games is on or off. ProLeak plays
the recording through its local server: the game loads as it did then, and the server sends
what it sent then, at the same pace.

- **Watch** shows the game as a spectator, with the spectator's scoreboard and camera, starting
  on the recorded player's lane. What the server sent the recorded player alone (the playstyle and
  roll windows, their buildable squares) is left out. From the end screen, the other team's legion
  and picks show at each wave, and the win chance after each wave shows as a spectator's does.
- **Watch as player** shows it from the recorded player's seat, with that player's HUD.

Each watch runs under its own game id, never the recorded game's, and the client forgets it on
leaving, so watching a recording reports nothing to the official servers.

While it plays, a bar beside the top bar controls it: **Pause** and **Play**, and **Slower** and
**Faster** (0.5x to 8x, the speed between them). Once the recording has run
out, **Quit** shows beside them: a recording that reached the end screen ends on it, and one left
before the game was over says so. Lines typed in chat work too (`-speed 2`, `-pause`, `-resume`,
`-leave`), and Mods > Recordings has the same controls, Leave among them.

### A recording from another game version

A recording plays as it is on the game that recorded it. On another version, or on the same
version with other game files, **Watch** first says so:

- When every message the recording holds reads the same on the running game, or can be
  converted to its format, ProLeak says the recording can be replayed but cannot be assumed to
  match the original game, names the messages it converts, and offers **Watch anyway**.
  Converting keeps each field's bytes, drops fields the game no longer has, and gives a new
  plain field (a number, a flag, a text) its empty value.
- Otherwise it says why the recording cannot be replayed: a message the game no longer has, a
  field whose type changed, a message whose format has branches or loops and changed, a new
  field with no empty value, or a message the game read short when it was recorded.

The client's own logic (sounds, visuals, the HUD) may also differ between versions, which is why
a converted recording is never called the same game. If the game fails to read a message during
playback, playback pauses and Mods > Recordings says which message and when.

A recording holds what the recorded player's game was sent. What the other team built was not
sent during the game, so playback fills it in from the end screen, which lists every player's
fighters, value, workers and income for each wave: at each wave's start the other team's
fighters stand where they stood for that wave. When each was placed during the build phase is
not known. A recording cut short before the end screen has no such list, and the other team's
fighters stay out of view. There is no seeking back yet; leave and watch again to start over.

## What a recording holds

- Every message the game server sends during the game, byte for byte as received, and every
  message this client sends to it, as the game encodes it. Chat in the game is included.
- The game version, the ProLeak version, the map, the queue, the slots with the players'
  account ids, the legions' builders and, for a local game, the server's random seed. The seed
  comes from the game's mode, its players and the time it started, so each game has its own.
- How the game ended: the result, the highest wave, and how many messages were left out (the
  disk could not keep up).
- The recorded player's line of the end screen: value, workers, income, leak ratio, the build,
  the opening, the legion and the legion spell.

What the client sends while it logs in or joins a game server is never written: that is where
its credentials, such as the session ticket, travel.

> [!WARNING]
> **Sharing a recording**
>
> Recordings hold players' names and account ids: share a file only with people you would
> show the game to.

A file whose game or ProLeak stopped while it was written is cut: everything up to its last
complete ten seconds can still be read. A file whose end does not match what it holds (its
index points elsewhere, or data follows its end) is reported the same way, with the reason.

## Reading a recording

[`tools/DemoInfo`](https://github.com/LegionTD2-Modding/ProLeak/tree/main/tools/DemoInfo)
describes a file: its game, how it ended, whether its checksum holds, and its bytes by
message.

    dotnet run --project tools/DemoInfo -- recordings/20261014-213005-abc123.ltd2demo

It exits with 0 for a whole file, 1 for a cut or damaged one and 2 for a file it cannot read.
With `--against 26.10a` it also says whether the recording plays on that game version, from the
message formats ProLeak recorded for it.

## The file format

For tool authors. All integers are little endian; a varint is an unsigned LEB128 number and a
signed varint is its zigzag form.

```
file    := magic header chunk* index footer trailer
magic   := "LTD2DEMO" u16(version, 1)
header  := u32(length) JSON
chunk   := 'C' u32(compressed length) u32(length) i64(first tick) deflate(records)
record  := varint(kind) signed-varint(tick - previous tick) body
index   := 'I' varint(count) { i64(first tick) i64(offset of the chunk's 'C') varint(records) }*
footer  := 'F' u32(length) JSON
trailer := i64(offset of 'I') u32(CRC-32 of every byte before the trailer) "LTD2DEND"
```

A record's tick is the client's estimate of the server clock in milliseconds; the first
record of a chunk counts from the chunk's first tick. A chunk ends after ten seconds of game
or 256 KiB of records.

| Kind | Body |
|---|---|
| 0, a server message | `u8(tag) varint(subject) varint(length) bytes`: the message's payload as received |
| 1, a client message | the same, with the payload as the game encodes it |
| 2, a dev line | `varint(length) UTF-8 JSON`: the decoded message, written in dev mode only |
| 3 to 15 | `varint(length) bytes`, reserved: a reader skips them |

The header's keys are `format`, `game_version`, `proleak_version`, `map`, `queue`, `slot`
(the local player's index in `slot_ids`), `slot_ids`, `local`, `dev`, `builder_types` and
`seed` (null for an official game), `game_files` (each game assembly's SHA-256), and `mode`
and `mode_version` (the game mode a local game played, as `plugin:name`, and that plugin's
version; empty otherwise). The
footer's are `result`, `waves`, `records`, `dropped`, `messages` (each message type the
recording holds, by full name, with its format: tag, subject, fingerprint and the fields its
reader reads in order), `broken` (message types the game read short while recording) and
`card` (the recorded player's end-screen line: `value`, `workers`, `income`, `leak_first`,
`leak_second`, `wave_unit`, `legion_icon`, `spell_icon`, and `opening` and `build`: the units
of the first and the last wave, each a list of unit types with their count). A reader ignores keys it does not know.

---

[Previous: Troubleshooting](Troubleshooting) | [Next: Streaming events](Streaming-events)
