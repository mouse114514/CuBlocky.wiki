# CuBlocky

> **[中文版](Home-zh)** | [Back to Home](Home)

Scratch-style block editor for creating [Casualties Unknown](https://store.steampowered.com/app/3113590/Casualties_Unknown/) mods. Standalone desktop app (.NET 9 Kestrel + React frontend), drag-and-drop blocks → compile → DLL.

## Features

- **Visual Block Editor** — Blockly v12.5, custom CU blocks, zelos renderer, infinite scroll workspace
- **100+ Block Types** — Events, body/limb, items, recipes, buildings, tiles, liquids, world manipulation, flow control, math, variables, lists
- **Advanced Item System** — Tools, wearables, containers, batteries, lights, bandages, syringes, liquid containers (CCL CustomItemInfo)
- **Custom Liquids** — Register liquids with color, flags (drinkable, injectable, etc.)
- **Event System** — 10 game event hooks (Harmony patches): awake, update, hurt, die, pickup, drop, wear, heal, laststand, enter_world
- **Item Use Handlers** — Custom use/limb-use behavior per item
- **Asset Management** — Upload sprites, project-scoped asset storage, sprite picker in blocks
- **One-Click Build** — Blueprint → C# project → DLL
- **Project Management** — Create, open, save, delete mod projects
- **Bilingual UI** — Chinese/English real-time switching
- **100+ Vanilla Items** — Dropdown with all game items
- **Auto-open Browser** — Server opens default browser on startup

## Quick Start

### Requirements

- Windows 10/11
- [.NET 9 Runtime](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Casualties Unknown](https://store.steampowered.com/app/3113590/Casualties_Unknown/) installed
- [CUCoreLib (CCL)](https://github.com/jimmyking9999999/CUCoreLib) installed

### Run

**Pre-built (GitHub Releases):**
1. Go to [Releases](https://github.com/mouse114514/CuBlocky/releases) and download the latest version
2. Extract to any folder
3. Run `CuBlocky.Server.exe`
4. Browser opens automatically to `http://localhost:5099`

**Source mode:**
1. Clone the repo
2. Run `.\Launch.ps1` (builds frontend + server automatically)
3. Browser opens to `http://localhost:5099`

## Documentation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started-en) | First mod in 7 steps |
| [Block Reference](Blocks-en) | All 100+ blocks, organized by category |
| [API Reference](API-en) | Backend REST endpoints, data models |

## Block Categories

| Category | Color | Description |
|----------|-------|-------------|
| **Events** | Orange | Game event hooks (hat blocks): when mod awakes, on update, when hurt, when die, etc. |
| **Register** | Pink | Item/recipe/building/tile/liquid/locale registration, advanced CCL properties |
| **Body** | Green | Player state: eat, drink, sleep, talk, set pain/stress/heart rate/immunity, etc. |
| **Limb** | Teal | Per-limb health, pain, bleed, infection; break/mend/dislocate/dismember |
| **Item** | Blue | Item actions: use, consume, set condition/weight/value/decay/rotation |
| **Sound** | Purple | Play sound effects |
| **World** | Cyan | Set/destroy/replace tiles, spawn items, give items to player |
| **Building** | Teal | Register buildings with health, placement, properties |
| **Tile** | Brown | Register tiles with health, collider, generation style, properties |
| **Locale** | Indigo | Register translations (item/building/title) for zh/en |
| **Flow** | Deep Orange | if/else, repeat, while, for loop |
| **Values** | Lime Green | Numbers, strings, math operations, random, clamp, string ops |
| **Booleans** | Dark Purple | true/false, comparisons, logical AND/OR/NOT |
| **Variables** | Coral | Set/change variables |
| **Lists** | Purple | Create lists, get items, length, add items |

## Advanced Item Properties (CCL)

| Block | Properties |
|-------|------------|
| **Tool** | damage, structuralDamage, distance, knockBack, cooldown, staminaUse, piercing |
| **Wearable** | wearLimb, slotId, armor, isolation, hitDurabilityLossMultiplier |
| **Container** | capacity, maxWeightPerItem, encumbranceReduction, itemsVisible, tagRestriction |
| **Battery** | preset (Small/Medium/Large), startCharge, spawnWithBattery |
| **Light** | intensity, pointLightOuterRadius, color (R/G/B) |
| **Bandage** | effectiveness, skinHealAmount, bandageSlowAmount, painReduction, boneHealTimerReduction, dislocationTimerReduction |
| **Syringe** | capacity, amountPerFullUse, autoFill, defaultContents |
| **Liquid Container** | capacity, autoFill, defaultLiquidId, defaultAmount |

## Links

- [GitHub Repository](https://github.com/mouse114514/CuBlocky)
- [CCL Documentation](https://cucorelib.jimmyking.dev)
- [CCL Source](https://github.com/jimmyking9999999/CUCoreLib)
- [MIT License](https://github.com/mouse114514/CuBlocky/blob/master/LICENSE)
