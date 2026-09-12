# 积木参考

> **[English](Blocks-en)** | [返回首页](Home-zh)

CuBlocky 提供 80+ 积木，分为 14 个类别。点击类别名称查看详细文档。

---

## 积木分类

| 图标 | 分类 | 积木数量 | 说明 |
|------|------|---------|------|
| [![事件](images/categories/event.png)](Events-zh) | [事件](Events-zh) | 12 | 游戏事件钩子（启动、更新、受伤、死亡等） |
| [![注册](images/categories/register.png)](Registers-zh) | [注册](Registers-zh) | 5 | 物品/配方/建筑/地块/本地化注册 |
| [![玩家](images/categories/body.png)](Bodies-zh) | [身体](Bodies-zh) | 13 | 玩家状态：吃、喝、说话、设置属性 |
| [![物品](images/categories/item.png)](Items-zh) | [物品](Items-zh) | 7 | 物品操作：使用、消耗、设置属性 |
| [![音效](images/categories/sound.png)](Sounds-zh) | [音效](Sounds-zh) | 2 | 播放音效 |
| [![世界](images/categories/world.png)](Worlds-zh) | [世界](Worlds-zh) | 4 | 设置/破坏地块、生成物品 |
| [![建筑](images/categories/building.png)](Buildings-zh) | [建筑](Buildings-zh) | 2 | 注册可放置建筑 |
| [![方块](images/categories/tile.png)](Tiles-zh) | [地块](Tiles-zh) | 2 | 注册自定义地块 |
| [![流程](images/categories/flow.png)](Flows-zh) | [流程](Flows-zh) | 5 | 如果/否则、循环 |
| [![取值](images/categories/value.png)](Values-zh) | [值](Values-zh) | 21 | 数字、字符串、数学运算 |
| [![布尔](images/categories/boolean.png)](Booleans-zh) | [布尔](Booleans-zh) | 8 | 真/假、比较、逻辑运算 |
| [![变量](images/categories/var.png)](Variables-zh) | [变量](Variables-zh) | 2 | 设置/读取变量 |

---

## 积木命名规则

| 前缀 | 类型 | 示例 |
|------|------|------|
| `cu_when_*` | 事件积木 | `cu_when_awake` |
| `cu_register_*` | 注册积木 | `cu_register_item` |
| `cu_set_*` | 设置积木 | `cu_set_happiness` |
| `cu_item_*` | 物品积木 | `cu_item_use` |
| `cu_play_*` | 音效积木 | `cu_play_sound` |
| `cu_world_*` | 世界积木 | `cu_world_set_block` |
| `cu_math_*` | 数学积木 | `cu_math_op` |
| `cu_var_*` | 变量积木 | `cu_var_set` |
| `cu_list_*` | 列表积木 | `cu_list_get` |
