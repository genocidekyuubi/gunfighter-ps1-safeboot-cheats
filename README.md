# Gunfighter: The Legend of Jesse James (PS1 - USA) — Safe-Boot DuckStation Cheats

100% safe-boot, hands-free conditional (`D0xxxxxx`) GameShark cheats for **Gunfighter: The Legend of Jesse James (USA)** on DuckStation. All three cheats can stay enabled from boot without corrupting intro FMV colors, freezing cutscenes, or softlocking the post-stage `WANTED` results screen.

## Target Disc Information

| Field | Value |
| :--- | :--- |
| **Game Title** | Gunfighter: The Legend of Jesse James (USA) |
| **Disc Serial** | `SLUS-01398` |
| **Redump Track MD5** | `481774c2122e4a51b65c0a94f472ab4f` |
| **DuckStation User Cheat Hash** | `EE2D819358FA1EEB` |
| **Cheat Filename** | `SLUS-01398_EE2D819358FA1EEB.cht` |

## Why Standard `80xxxxxx` Cheats Break Intro FMVs & Menus

The original PlayStation only has **2 MB of shared main RAM**. Rather than keeping every module resident at once, *Gunfighter: The Legend of Jesse James* dynamically loads its menu/FMV executable (`MENUS.BIN`) and its active lightgun gameplay module (`GAME.BIN`) alternately into the **same base RAM address (`0x80087AE0`)**.

Standard unconditional `80xxxxxx` cheats from typical cheat databases continuously overwrite fixed addresses in that shared region every frame—even during BIOS boot, intro FMV playback, and menu transitions. Because `GAME.BIN` is not loaded yet, those unconditional writes corrupt active `MENUS.BIN` code and FMV video/color buffers, causing severe **green/purple/pink FMV glitches** and cutscene freezes.

## How the `D0088A9C 9FE4` Safe-Boot Guard Works

Every patch in `SLUS-01398_EE2D819358FA1EEB.cht` is guarded by a verified conditional check:

```text
D0088A9C 9FE4
```

- **Verified against the game binary:** `0x9FE4` at `0x80088A9C` is an invariant MIPS halfword belonging to `GAME.BIN` (active gameplay) that is not present during boot, intro FMVs, or `MENUS.BIN`.
- **Clean boot & FMVs:** While the game boots or plays intro FMVs/menus, the condition evaluates to false and **zero bytes are written to RAM**.
- **Automatic gameplay activation:** The instant `GAME.BIN` loads for a stage, the guard evaluates to true and all enabled cheats activate seamlessly.
- **Hands-free `WANTED` screen transition:** When a stage finishes and the game swaps back to `MENUS.BIN` for the `WANTED` results screen, **Infinite Time** automatically disengages so the remaining time bonus counts down cleanly to `00:00` without looping or requiring manual toggling.

## Complete Cheat List (`SLUS-01398_EE2D819358FA1EEB.cht`)

```ini
[Infinite Health (Safe Boot)]
Type = Gameshark
Activation = EndFrame
D0088A9C 9FE4
8009840A 2400

[Never Reload (Safe Boot)]
Type = Gameshark
Activation = EndFrame
D0088A9C 9FE4
800982D6 2400

[Infinite Time (Safe Boot - Off di Layar WANTED)]
Type = Gameshark
Activation = EndFrame
D0088A9C 9FE4
8007D14E 003B
D0088A9C 9FE4
8007D14A 003B
```

## Installation (DuckStation)

1. Close DuckStation if it is currently running.
2. Copy `SLUS-01398_EE2D819358FA1EEB.cht` into your DuckStation user `cheats/` directory (accessible via **Tools → Open Data Directory → `cheats`**).
3. Launch **Gunfighter: The Legend of Jesse James (USA)** (`SLUS-01398`).
4. Open **Tools → Cheat Manager** (or right-click the game → **Properties → Cheats**).
5. Enable the `(Safe Boot)` cheat entries you want:
   - `Infinite Health (Safe Boot)`
   - `Never Reload (Safe Boot)`
   - `Infinite Time (Safe Boot - Off di Layar WANTED)`
6. Make sure any older unconditional (`80xxxxxx`) database versions of Health, Reload, or Time cheats are **unchecked** so they do not conflict during boot or menus.

## License

Released under the [MIT License](LICENSE).
