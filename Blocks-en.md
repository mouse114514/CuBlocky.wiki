# Block Reference

> **[中文版](Blocks-zh)** | [Back to Home](Home-en)

CuBlocky provides 80+ blocks organized into 14 categories. Click a category name for detailed documentation.

---

## Block Categories

| Color | Category | Count | Description |
|-------|----------|-------|-------------|
| 🟠 | [Events](Events-en) | 12 | Game event hooks (hat blocks): when mod awakes, on update, when hurt, when die, etc. |
| 🩷 | [Registers](Registers-en) | 5 | Item/recipe/building/tile/locale registration |
| 🟢 | [Body](Bodies-en) | 13 | Player state: eat, drink, sleep, talk, set pain/stress/heart rate/immunity, etc. |
| 🔵 | [Items](Items-en) | 7 | Item actions: use, consume, set condition/weight/value/decay/rotation |
| 🟣 | [Sounds](Sounds-en) | 2 | Play sound effects |
| 🩵 | [Worlds](Worlds-en) | 4 | Set/destroy tiles, spawn items, give items to player |
| 🔶 | [Buildings](Buildings-en) | 2 | Register buildings with health, placement, properties |
| 🟤 | [Tiles](Tiles-en) | 2 | Register tiles with health, collider, generation style |
| 🔶 | [Flows](Flows-en) | 5 | if/else, repeat, while, for loop |
| 🟩 | [Values](Values-en) | 21 | Numbers, strings, math operations, random, clamp, string ops |
| 💜 | [Booleans](Booleans-en) | 8 | true/false, comparisons, logical AND/OR/NOT |
| 🧡 | [Variables](Variables-en) | 2 | Set/change variables |
| 💜 | [Lists](Lists-en) | 3 | List operations |
| 🩵 | [Locales](Locales-en) | 1 | Multi-language support |

---

## Block Naming Conventions

| Prefix | Type | Example |
|--------|------|---------|
| `cu_when_*` | Event blocks | `cu_when_awake` |
| `cu_register_*` | Register blocks | `cu_register_item` |
| `cu_set_*` | Setter blocks | `cu_set_happiness` |
| `cu_item_*` | Item blocks | `cu_item_use` |
| `cu_play_*` | Sound blocks | `cu_play_sound` |
| `cu_world_*` | World blocks | `cu_world_set_block` |
| `cu_math_*` | Math blocks | `cu_math_op` |
| `cu_var_*` | Variable blocks | `cu_var_set` |
| `cu_list_*` | List blocks | `cu_list_get` |

---

## Color Constants

| Color | Purpose | HEX |
|-------|---------|-----|
| 🟠 Orange | Events | `#ff8c1a` |
| 🩷 Pink | Register | `#e91e63` |
| 🟢 Green | Body | `#4caf50` |
| 🔵 Blue | Item | `#2196f3` |
| 🟣 Purple | Sound | `#9c27b0` |
| 🩵 Cyan | World | `#00bcd4` |
| 🔶 Deep Orange | Flow | `#ff5722` |
| 🟩 Lime Green | Value | `#59c059` |
| 💜 Dark Purple | Boolean | `#7b1fa2` |
| 🧡 Coral | Variable | `#ff7043` |
| 💜 Light Purple | List | `#b39ddb` |
| 🟤 Brown | Tile | `#8d6e63` |
| 🩵 Teal | Building | `#00897b` |
| 💙 Indigo | Locale | `#5c6bc0` |
