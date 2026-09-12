# Block Images

This directory contains SVG images of all CuBlocky blocks, organized by category.

## Usage in Wiki

To use these images in your wiki pages:

```markdown
![Block Name](../../images/blocks/category/block_id.svg)
```

## Categories

### 事件积木 (橙色)

| Block | Name | Description |
|-------|------|-------------|
| ![当 mod 启动](blocks/events/cu_when_awake.svg) | 当 mod 启动 | 游戏加载时触发 |
| ![每帧更新](blocks/events/cu_when_update.svg) | 每帧更新 | 每帧调用 |
| ![当受到伤害](blocks/events/cu_when_hurt.svg) | 当受到伤害 | 玩家受伤时 |
| ![当死亡](blocks/events/cu_when_die.svg) | 当死亡 | 玩家死亡时 |
| ![当拾起物品](blocks/events/cu_when_pickup.svg) | 当拾起物品 | 拾起物品时 |
| ![当丢弃物品](blocks/events/cu_when_drop.svg) | 当丢弃物品 | 丢弃物品时 |
| ![当穿戴装备](blocks/events/cu_when_wear.svg) | 当穿戴装备 | 穿戴装备时 |
| ![当被治疗](blocks/events/cu_when_heal.svg) | 当被治疗 | 被治疗时 |
| ![当濒死战起](blocks/events/cu_when_laststand.svg) | 当濒死战起 | 濒死站起时 |
| ![当进入世界](blocks/events/cu_when_enter_world.svg) | 当进入世界 | 进入新世界时 |

### 注册积木 (粉色)

| Block | Name | Description |
|-------|------|-------------|
| ![注册物品](blocks/register/cu_register_item.svg) | 注册物品 | 注册新物品 |
| ![配方注册](blocks/register/cu_register_recipe.svg) | 配方注册 | 注册合成配方 |
| ![注册建筑](blocks/register/cu_register_building.svg) | 注册建筑 | 注册可放置建筑 |
| ![注册地块](blocks/register/cu_register_tile.svg) | 注册地块 | 注册自定义地块 |
| ![注册液体](blocks/register/cu_register_liquid.svg) | 注册液体 | 注册自定义液体 |
| ![本地化注册](blocks/register/cu_register_locale.svg) | 本地化注册 | 注册翻译文本 |

### 身体积木 (绿色)

| Block | Name | Description |
|-------|------|-------------|
| ![吃](blocks/body/cu_eat.svg) | 吃 | 恢复饥饿值，增加体重 |
| ![喝水](blocks/body/cu_drink.svg) | 喝水 | 恢复口渴值 |
| ![设置快乐度](blocks/body/cu_set_happiness.svg) | 设置快乐度 | 设置玩家快乐度 |
| ![设置体温](blocks/body/cu_set_temperature.svg) | 设置体温 | 设置玩家体温 |
| ![说话](blocks/body/cu_talk.svg) | 说话 | 玩家说话 |
| ![设置疼痛](blocks/body/cu_set_pain.svg) | 设置疼痛 | 设置玩家疼痛值 |
| ![设置压力](blocks/body/cu_set_stress.svg) | 设置压力 | 设置玩家压力值 |
| ![设置心率](blocks/body/cu_set_heart_rate.svg) | 设置心率 | 设置玩家心率 |
| ![设置免疫力](blocks/body/cu_set_immunity.svg) | 设置免疫力 | 设置玩家免疫力 |
| ![设置体力值](blocks/body/cu_set_energy.svg) | 设置体力值 | 设置玩家体力值 |

### 肢体积木 (青色)

| Block | Name | Description |
|-------|------|-------------|
| ![肢体索引](blocks/limb/cu_limb_index.svg) | 肢体索引 | 选择肢体部位 |
| ![获取皮肤健康](blocks/limb/cu_limb_skin_health.svg) | 获取皮肤健康 | 获取肢体皮肤健康值 |
| ![设置皮肤健康](blocks/limb/cu_set_limb_skin_health.svg) | 设置皮肤健康 | 设置肢体皮肤健康值 |
| ![是否骨折](blocks/limb/cu_limb_broken.svg) | 是否骨折 | 检查肢体是否骨折 |
| ![骨折肢体](blocks/limb/cu_limb_break.svg) | 骨折肢体 | 让肢体骨折 |
| ![修复肢体](blocks/limb/cu_limb_mend.svg) | 修复肢体 | 修复骨折的肢体 |

### 物品积木 (蓝色)

| Block | Name | Description |
|-------|------|-------------|
| ![使用物品](blocks/item/cu_item_use.svg) | 使用物品 | 使用当前物品 |
| ![消耗物品](blocks/item/cu_item_consume.svg) | 消耗物品 | 消耗物品 |
| ![设置物品耐久](blocks/item/cu_item_set_condition.svg) | 设置物品耐久 | 设置物品耐久度 |
| ![设置物品重量](blocks/item/cu_item_set_weight.svg) | 设置物品重量 | 设置物品重量 |
| ![设置物品价值](blocks/item/cu_item_set_value.svg) | 设置物品价值 | 设置物品价值 |
| ![获取物品耐久](blocks/item/cu_item_condition.svg) | 获取物品耐久 | 获取当前物品耐久 |
| ![获取物品重量](blocks/item/cu_item_weight.svg) | 获取物品重量 | 获取当前物品重量 |
| ![物品是否装备中](blocks/item/cu_item_is_equipped.svg) | 物品是否装备中 | 检查物品是否已装备 |

### 流程积木 (深橙色)

| Block | Name | Description |
|-------|------|-------------|
| ![如果...那么](blocks/flow/cu_if.svg) | 如果...那么 | 条件分支 |
| ![如果...那么...否则](blocks/flow/cu_if_else.svg) | 如果...那么...否则 | 条件分支 |
| ![重复 N 次](blocks/flow/cu_repeat.svg) | 重复 N 次 | 固定次数循环 |
| ![当...循环](blocks/flow/cu_while.svg) | 当...循环 | 条件循环 |
| ![从 i = N 到 M 循环](blocks/flow/cu_for_loop.svg) | 从 i = N 到 M 循环 | for 循环 |

### 值积木 (黄绿色)

| Block | Name | Description |
|-------|------|-------------|
| ![数字](blocks/value/cu_number.svg) | 数字 | 直接输入数字 |
| ![字符串](blocks/value/cu_text.svg) | 字符串 | 直接输入文本 |
| ![数学运算](blocks/value/cu_math_op.svg) | 数学运算 | 数学运算 |
| ![数学函数](blocks/value/cu_math_func.svg) | 数学函数 | 数学函数 |
| ![随机整数](blocks/value/cu_math_random.svg) | 随机整数 | 范围随机 |
| ![限制](blocks/value/cu_math_clamp.svg) | 限制 | 限制范围 |
| ![字符串操作](blocks/value/cu_string_op.svg) | 字符串操作 | 字符串操作 |

### 布尔积木 (深紫色)

| Block | Name | Description |
|-------|------|-------------|
| ![真](blocks/boolean/cu_true.svg) | 真 | 常量 true |
| ![假](blocks/boolean/cu_false.svg) | 假 | 常量 false |
| ![数字比较](blocks/boolean/cu_number_compare.svg) | 数字比较 | 数字比较 |
| ![逻辑比较](blocks/boolean/cu_logic_compare.svg) | 逻辑比较 | 逻辑比较 |
| ![非](blocks/boolean/cu_not.svg) | 非 | 逻辑非 |

### 变量积木 (珊瑚色)

| Block | Name | Description |
|-------|------|-------------|
| ![将...设为](blocks/variable/cu_var_set.svg) | 将...设为 | 设置变量值 |
| ![将...增加](blocks/variable/cu_var_change.svg) | 将...增加 | 增加变量值 |
| ![获取变量](blocks/variable/cu_var_get.svg) | 获取变量 | 读取变量值 |

