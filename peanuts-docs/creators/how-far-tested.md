# How far tested

Every game version of a kit says how far it was played on Android. It is the `status` under `[builds."<version>"]` in `kit.toml`. Players see it in the
app and in [Supported games](../players/supported-games.md) before they spend time on a build.

| `status` | Say it when |
|---|---|
| `verified` | the game was built from the `.pnk` of exactly this kit version and played for at least 10 minutes past the first scene on Android, and the log is linked |
| `supported` | it was played past the first scene on Android, but for a shorter time, from an earlier kit, or with the profile built into an app |
| `experimental` | it starts on Android, and only a title screen, a menu, an opening or the first scene was reached |
| `untested` | there is no run on Android that you know of |

- Each game version has its own `status`. A run of 1.4.1 says nothing about 1.3.0.
- In doubt, take the lower one. Someone who plays it can raise it later.
- Runs on a Mac, an iPhone or an emulator do not count.

## The proof of `verified`

`compat.toml` beside `kit.toml` says who with. `kitctl check` refuses `verified` without a report of that game version, with this kit's version and a
link to the log in `notes`:

```toml
format = "pnk-compat/1"

[overall]
status = "playable"
confidence = "device-verified"
tested_versions = ["1.4.1"]

[[device_reports]]
device = "AYN Thor"
gpu = "Adreno 740"
driver = "Turnip 27.0.0-R2"
game_version = "1.4.1"
kit_version = "1.2.0"
status = "playable"
tested_on = "2026-12-24"
notes = "25 minutes, the first two worlds. Log: https://github.com/user-attachments/files/..."
```

`[overall]` and a report's own `status` say how well it plays: `perfect`, `playable`, `ingame`, `menus`, `boots` or `broken`.

## When the kit changes

A new kit version has not been played yet. Set its `verified` back to `supported`, or play the new version and add a report of it.

A change of `status` alone is a new version of a released kit too, with a line in `NOTES.tsv`. Players do not have to build the game again for it.
