# Events

Generated from [catalog/events.json](https://github.com/LegionTD2-Modding/ProLeak/blob/main/catalog/events.json) by [tools/gen_events_doc.py](https://github.com/LegionTD2-Modding/ProLeak/blob/main/tools/gen_events_doc.py).

Each event lists its phases (before and after the game acts, or after only), whether it can be cancelled and what that needs, and its fields.

- [Game events](Events-Game-events): 55 events. Game events keep their names and fields across game updates.
- [Incoming network messages](Events-Incoming-network-messages): 244 events. One event per message the server sends; names follow the game's message classes.
- [Outgoing network messages](Events-Outgoing-network-messages): 134 events. One event per message the client sends; names follow the game's message classes.

---

[Previous: World](API-World) | [Next: Game events](Events-Game-events)
