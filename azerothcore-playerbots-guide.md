# AzerothCore Playerbot Setup Guide

---

## Part 1: Core Server Configurations

Modify these lines inside your server configuration file (`modules/playerbots.conf`).
This disables the background bot swarm to eliminate lag and prepares your manual team.

```ini
# Stop the background bot swarm to eliminate lag
AiPlayerbot.MinRandomBots = 0
AiPlayerbot.MaxRandomBots = 0
AiPlayerbot.RandomBotAutologin = 0

# Auto-login your alt characters as bots when you log in
AiPlayerbot.BotAutologin = 1

# Bots are automatically summoned to you when they accept a group invitation
AiPlayerbot.SummonWhenGroup = 1

# Ensure bots automatically equip gear upgrades from their inventory
AiPlayerbot.AutoEquipUpgradeLoot = 1

# Enable the autogear command so bots can be geared up on demand
AiPlayerbot.AutoGearCommand = 1

# Restrict init commands to auto-only, scaling bots strictly to your level and gearscore
AiPlayerbot.AutoInitOnly = 1

# Gear bots to exactly your own gear level (1.0 = same, lower = weaker, higher = stronger)
AiPlayerbot.AutoInitEquipLevelLimitRatio = 1.0
```

---

## Part 2: Step-by-Step Team Setup

**Character Creation:** Create 4 characters on your own account (e.g., Protection Warrior, Holy
Priest, Mage, Rogue). Log into each once to spawn them into the database, then switch to your main
character.

**Account Linking:** Log into your main character, then whisper each bot character directly with
the word `init`. This permanently links them to your account as their master.

---

## Part 3: Essential Master Macros

Create these macros in your game client (`/macro`) for seamless group control.

> **Note on chaining commands:** Multiple commands can be sent in a single whisper by separating
> them with `,`. Check `AiPlayerbot.CommandSeparator = ","`.

### Macro 1: "Instant Party" *(Run upon logging in)*

```
.playerbot add TankName
.playerbot add HealerName
.playerbot add DpsName1
.playerbot add DpsName2
/invite TankName
/invite HealerName
/invite DpsName1
/invite DpsName2
```

### Macro 2: "Dungeon Setup" *(Run before entering a dungeon)*

```
/whisper TankName tank,threat,dps,aoe
/whisper HealerName heal,cure,buff
/whisper DpsName1 dps,aoe,loot
/whisper TankName formation front
/whisper HealerName formation far
/whisper DpsName1 formation arrow
/loot master main
/threshold rare
```

### Macro 3: "Boss Pull" *(Target the boss and click)*

```
/targetenemy [noharm][dead]
/whisper TankName pull distance 15
/whisper TankName pull
```

The first whisper configures pull range; the second triggers the actual pull.

### Macro 4: "Level & Gear Sync" *(Run after levelling up)*

```
/whisper TankName init=auto,autogear
/whisper HealerName init=auto,autogear
/whisper DpsName1 init=auto,autogear
/whisper DpsName2 init=auto,autogear
```

`init=auto` scales each bot's level and gear to match yours, then `autogear` immediately equips the
best items in their inventory. No GM privileges required — this works as long as
`AiPlayerbot.AutoInitOnly = 1` and `AiPlayerbot.AutoInitEquipLevelLimitRatio = 1.0` are set in
your config.

> **On talents:** you do not need to re-run `talent auto [spec]` after levelling. Your config has
> `AiPlayerbot.AltMaintenanceTalentTree = 1`, so the maintenance system redistributes talent points
> automatically as bots gain levels and the spec you set persists. If a bot's talents ever look
> wrong after a level-up, whispering `talent auto [spec]` again is a quick fix.

---

## Part 4: Chat Command Directory

Whisper these phrases to your bots to manage them mid-dungeon.

| Category | Command | What it Does |
|---|---|---|
| **Talents & Gear** | `talent auto [holy/restoration/etc]` | Wipes current talents and builds the specified spec. |
| | `autogear` | Forces bot to equip the highest-value gear in their inventory. |
| | `.playerbot [Name] gear level` | GM Command: Instantly spawns a free set of blue gear for their level. |
| | `.playerbot [Name] level [Num]` | GM Command: Instantly sets bot to a matching level and trains spells. |
| **Loot & Bags** | `loot threshold rare` | Forces bots to only pick up Blue/Epic items, ignoring trash. |
| | `sell grey` / `vendor` | Auto-sells trash items to the next vendor they talk to. |
| | `.playerbot [Name] inventory` | Opens a secure interface allowing you to pull items out of their bags. |
| **Combat & Position** | `attackers` | Tells the tank to aggressively pull anything targeting the party. |
| | `stay` / `follow` | Pins a healer/caster to an exact spot on the floor / makes them follow again. |
| | `flee` | Emergency command: all bots stop casting and run directly to your feet. |
| **Quests & Environment** | `quest accept` / `quest turnin` | Forces bots to accept or turn in quests from your current target NPC. |
| | `use` / `loot` | Tells bots to use the nearest portal/door, or loot a targeted chest. |
| | `gossip` | Prints numbered NPC chat lines into your chat log. |
| | `gossip select [0/1/2]` | Forces the bot to click a specific dialogue option to start an event. |
| | `teleport` | The ultimate fail-safe: teleports a stuck bot directly to your exact coordinates. |

---

## Part 5: Recommended Client Addon

**[wow-addon-playerbots](https://github.com/whipowill/wow-addon-playerbots)** by whipowill is the
most stable addon available for managing your bots in-game. It replaces most of the whisper macros
in Part 3 with a point-and-click UI.

### Installation

1. Download the repository as a zip from GitHub.
2. Extract the folder into your `WoW/Interface/AddOns/` directory so the path reads:
   `Interface/AddOns/PlayerBots/`
3. Restart your WoW client and enable the addon on the character select screen.

### Usage

Type `/bot` in chat to open the roster window. Click any bot in the list to make them your target
and bring up their individual control panel, where you can issue orders without typing whisper
commands manually.

### What it covers

The addon provides UI equivalents for most of the commands in Part 4 — role assignment, formation,
follow/stay, and loot settings — making it particularly useful mid-dungeon when you need to react
quickly without typing.
