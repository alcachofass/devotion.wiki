
# Devotion Wiki

This file consolidates the documentation found in the `docs/` folder into a single, web-friendly reference.

## Table of Contents

- [Game Types](#game-types)
- [Bot CVARs](#bot-cvars)
- [Bot Enhanced Architecture](#bot-enhanced-ai---overview)
- [Client Commands](#client-commands)
- [Client CVARs](#client-cvars)
- [Client Commands (detailed)](#client-commands-detailed)
- [Custom HUD](#custom-hud)
- [Server](#server)
- [Server CVARs](#server-cvars)
- [Server Commands](#server-commands)
- [Voting](#voting)
- [Keys](#keys)

---
## Game Types

| g_gametype | 0 | free for all                     |
|------------|---|----------------------------------|
|            | 1 | one on one tournament            |
|            | 2 | single player ffa                |
|            | 3 | team deathmatch                  |
|            | 4 | capture the flag                 |
|            | 5 | team elimination (Clan arena)    |
|            | 6 | ctf elimination                  |
|            | 7 | Last man standing                |
|            | 8 | Multi-tournament (to be removed) |


## Bot CVARs

Console variables that control bot AI, navigation, chat, and fill rules. Set them on the **server** (dedicated console, RCON, or `server.cfg`). Most apply as soon as they are changed; AAS-related settings usually matter when a map loads.

**Origin:** *Vanilla:* Quake III Arena; *Devotion:* Devotion-specific behavior.

(Source: BOT-CVARS.md)

| Name | Origin | Default | Valid values | Description |
|------|--------|---------|--------------|-------------|
| `bot_aasoptimize` | Vanilla | `0` | 0 or 1 | When `1`, allows the bot navigation library to optimize the map's AAS data when it is built or loaded. |
| `bot_challenge` | Vanilla | `0` | 0 or 1 | Harder bots on **legacy** aim: steadier tracking and snap-to-target when locked on. No effect when `bot_enhanced` is on (enhanced harness ignores this cvar). |
| `bot_developer` | Vanilla | `0` | 0 or 1 | Extra bot-library debug output. Requires `sv_cheats 1`. |
| `bot_debugAim` | Devotion | `0` | 0 or 1 | Publishes bot aim on `ps.grapplePoint`, `STAT_EXTFLAGS` (`EXTFL_BOT_AIM_DEBUG`), and `ent->s.origin2` for `cg_debugBotAim`. Works with or without enhanced aim. Requires `sv_cheats 1`. |
| `bot_enable` | Vanilla | `0` | 0 or 1 | Master switch: bots only load and play when `1`. Usually set in `server.cfg` (provided by the engine, not the game module). |
| `bot_enhanced` | Devotion | `0` | 0 or 1 | Master switch for all Devotion bot AI upgrades: aim harness, smart weapons, tactics, items, item timing (per gametype), movement (RJ + walkoff), position, opponent (1v1), nav guard, combat intent. When `0`, behavior matches vanilla. Saved to config. |
| ... | ... | ... | ... | ... |

Refer to the original file `BOT-CVARS.md` for the complete table and deprecated cvar notes.

---

## Bot enhanced AI - overview

Devotion’s `bot_enhanced` path layers stronger aim, weapons, combat, items, movement, and 1v1 beliefs on top of vanilla botlib. When `bot_enhanced` is `0`, bots behave like stock Q3A.

(Source: BOT-ENHANCED-ARCHITECTURE.md)

### Highlights

- Think vs Input separation (Think: `bot_thinktime` decisions; Input: per-frame actuation).
- Module list: aim harness, weapon select, tactics, move harness, items, position, opponent, nav guard.
- Cvars: `bot_enhanced`, `bot_enhanced_debug`, `bot_navstuck_debug`, `bot_debugAim`.

See the full architecture doc for diagrams, sequence flow, and implementation file references.

---

## Client Commands

Quick usage notes and example client config snippets.

(Source: CLIENT.md)

```
pro 0                            // Unsets team/enemy model/color cvars
pro 1                            // Sets enemy model to green keel/pm, teamModel to white doom/pm
```

Configuring player models, HUD selection, and quick start instructions appear in the original `CLIENT.md`.

---

## Client CVARs

Client-side variables registered by the `cgame` module (`cg_*`, plus related names). Change from the console or your config. Some require `vid_restart` when latched.

(Source: CLIENT-CVARS.md)

This document lists many client-visible cvars such as `cg_fov`, `cg_hudMode`, `cg_crosshairSize`, `cg_drawFPS`, `cg_hudFiles`, and dozens of Devotion-specific `cg_*` overrides. For the full table consult `CLIENT-CVARS.md`.

---

## Client Commands (detailed)

Exhaustive listing of client console commands for Devotion. Local commands run in cgame on your machine; server commands are forwarded to the game server.

(Source: CLIENT-COMMANDS.md)

Examples:

- `+scores` / `-scores` — hold/release to show scoreboard.
- `hud <0-2>` — switch HUD presets.
- `reloadHUD` — reload SuperHUD / Menu HUD for current `cg_hudMode`.
- `rec [name]` — start demo recording with a sensible filename.

See `CLIENT-COMMANDS.md` for the full table.

---

## Custom HUD

Devotion supports three HUD backends: Legacy (0), SuperHUD (1), and Menu HUD (2). See `HUD.md` for installation and compatibility notes.

Quick commands:

```
seta cg_hudMode "1"   // SuperHUD
reloadHUD
```

Compatibility notes and installation steps for SuperHUD and Quake Live menu HUDs are in `HUD.md`.

---

## Server

Server launch example and minimal `server.cfg` snippets.

(Source: SERVER.md)

Example launch:

```
quake3-server +set dedicated 2 +set fs_game devotion +exec server.cfg
```

Minimal `server.cfg` excerpt includes `sv_hostname`, `sv_maxclients`, `rconpassword`, bot settings, and weapon damage tuning.

Admin system and `admin.dat` overview (permissions, levels, common `!` commands) are documented in the original `SERVER.md`.

---

## Server CVARs

Server game variables registered by the `qagame` module. Many require RCON or `server.cfg` and may need a map restart.

(Source: SERVER-CVARS.md)

Includes hundreds of server cvars such as `timelimit`, `fraglimit`, `g_gametype`, `g_admin`, `g_balance*`, `g_delag*`, `g_vote*`, `g_spawnprotect`, `g_regen`, movement presets (`g_movement`), and many Devotion-specific tuning flags.

Consult `SERVER-CVARS.md` for the complete, alphabetized table and notes.

---

## Server Commands

Commands handled by the Devotion game module. Use from the in-game console while connected, or from the server console on a listen or dedicated host.

(Source: SERVER-COMMANDS.md)

Common examples:

- `addbot` — add a bot.
- `callvote` / `callteamvote` — start a vote.
- `shuffle`, `balance` — team management.
- `status`, `kick`, `ban` related admin commands.

See `SERVER-COMMANDS.md` for the full command table and notes.

---

## Voting

How player voting works, voteable verbs, gametype IDs, and related cvars.

(Source: VOTING.md)

Key points:

- `callvote <verb>` starts a vote; `vote yes` / `vote no` cast ballots.
- Default `g_voteNames` exposes common verbs like `map`, `timelimit`, `fraglimit`, `bots`, and `shuffle`.
- Custom votes defined in `g_votecustomfile` enable operator-defined actions.

---

## Keys

Assets and licensing notes for skeleton key models bundled with the mod.

(Source: keys.md)

Includes file lists for models and textures with licensing information. See `keys.md` for full text.

---

## Notes and next steps

This consolidated file groups content for easy web posting; for the authoritative tables (long cvar and command tables) see the original files in `docs/`.