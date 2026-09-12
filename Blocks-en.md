# Block Reference

> **[中文版](Blocks-zh)** | [Back to Home](Home-en)

CuBlocky provides 80+ blocks organized into 14 categories. Click a category name for detailed documentation.

---

## Block Categories

| Icon | Category | Count | Description |
|------|----------|-------|-------------|
| [![Event](images/categories/event.png)](Events-en) | [Events](Events-en) | 12 | Game event hooks (hat blocks): when mod awakes, on update, when hurt, when die, etc. |
| [![Register](images/categories/register.png)](Registers-en) | [Registers](Registers-en) | 5 | Item/recipe/building/tile/locale registration |
| [![Body](images/categories/body.png)](Bodies-en) | [Body](Bodies-en) | 13 | Player state: eat, drink, sleep, talk, set pain/stress/heart rate/immunity, etc. |
| [![Item](images/categories/item.png)](Items-en) | [Items](Items-en) | 7 | Item actions: use, consume, set condition/weight/value/decay/rotation |
| [![Sound](images/categories/sound.png)](Sounds-en) | [Sounds](Sounds-en) | 2 | Play sound effects |
| [![World](images/categories/world.png)](Worlds-en) | [Worlds](Worlds-en) | 4 | Set/destroy tiles, spawn items, give items to player |
| [![Building](images/categories/building.png)](Buildings-en) | [Buildings](Buildings-en) | 2 | Register buildings with health, placement, properties |
| [![Tile](images/categories/tile.png)](Tiles-en) | [Tiles](Tiles-en) | 2 | Register tiles with health, collider, generation style |
| [![Flow](images/categories/flow.png)](Flows-en) | [Flows](Flows-en) | 5 | if/else, repeat, while, for loop |
| [![Value](images/categories/value.png)](Values-en) | [Values](Values-en) | 21 | Numbers, strings, math operations, random, clamp, string ops |
| [![Boolean](images/categories/boolean.png)](Booleans-en) | [Booleans](Booleans-en) | 8 | true/false, comparisons, logical AND/OR/NOT |
| [![Variable](images/categories/var.png)](Variables-en) | [Variables](Variables-en) | 2 | Set/change variables |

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
