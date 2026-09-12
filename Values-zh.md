# 数值报告积木

> [Value Reporter Blocks](Values-en) | 返回积木参考 [Blocks](Blocks-en)

数值报告积木用于获取和计算各种数值，可以嵌入到其他积木的输入中。

---

## 分类概览

| 属性 | 值 |
|------|-----|
| 积木数量 | 21 |

---

## 积木列表

| 积木 | 名称 | 说明 |
|------|------|------|
| ![数字](images/blocks/values/cu_number.png) | [数字](cu_number-zh) | 直接输入数字常量。 |
| ![文本](images/blocks/values/cu_text.png) | [文本](cu_text-zh) | 直接输入文本常量。 |
| ![获取变量](images/blocks/values/cu_var_get.png) | [获取变量](cu_var_get-zh) | 获取变量的值。 |
| ![自定义物品](images/blocks/values/cu_item_custom.png) | [自定义物品](cu_item_custom-zh) | 引用一个自定义物品。 |
| ![心情值](images/blocks/values/cu_happiness.png) | [心情值](cu_happiness-zh) | 获取玩家当前心情值。 |
| ![体温](images/blocks/values/cu_temperature.png) | [体温](cu_temperature-zh) | 获取玩家当前体温。 |
| ![饥饿值](images/blocks/values/cu_hunger.png) | [饥饿值](cu_hunger-zh) | 获取玩家当前饥饿值。 |
| ![体重](images/blocks/values/cu_weight.png) | [体重](cu_weight-zh) | 获取玩家当前体重。 |
| ![X坐标](images/blocks/values/cu_position_x.png) | [X坐标](cu_position_x-zh) | 获取玩家当前 X 坐标。 |
| ![Y坐标](images/blocks/values/cu_position_y.png) | [Y坐标](cu_position_y-zh) | 获取玩家当前 Y 坐标。 |
| ![物品耐久](images/blocks/values/cu_item_condition.png) | [物品耐久](cu_item_condition-zh) | 获取当前物品的耐久度。 |
| ![物品名称](images/blocks/values/cu_item_name.png) | [物品名称](cu_item_name-zh) | 获取当前物品的名称。 |
| ![世界时间](images/blocks/values/cu_world_time.png) | [世界时间](cu_world_time-zh) | 获取当前世界时间。 |
| ![方块](images/blocks/values/cu_world_block_at.png) | [方块](cu_world_block_at-zh) | 获取指定坐标的方块类型。 |
| ![限制范围](images/blocks/values/cu_math_clamp.png) | [限制范围](cu_math_clamp-zh) | 将数值限制在最小和最大值之间。 |
| ![数学运算](images/blocks/values/cu_math_op.png) | [数学运算](cu_math_op-zh) | 执行数学运算（加减乘除等）。 |
| ![数学函数](images/blocks/values/cu_math_func.png) | [数学函数](cu_math_func-zh) | 使用数学函数（四舍五入、绝对值等）。 |
| ![随机整数](images/blocks/values/cu_math_random.png) | [随机整数](cu_math_random-zh) | 生成指定范围内的随机整数。 |
| ![字符串操作](images/blocks/values/cu_string_op.png) | [字符串操作](cu_string_op-zh) | 执行字符串操作（长度、拼接等）。 |
| ![字符串包含](images/blocks/values/cu_string_contains.png) | [字符串包含](cu_string_contains-zh) | 检查字符串是否包含子字符串。 |
| ![玩家深度](images/blocks/values/cu_world_depth.png) | [玩家深度](cu_world_depth-zh) | 获取玩家当前深度（米）。 |

---

## 详细说明

### 数字

![数字](images/blocks/values/cu_number.png)

直接输入数字常量。

**Block ID:** `cu_number`

---

### 文本

![文本](images/blocks/values/cu_text.png)

直接输入文本常量。

**Block ID:** `cu_text`

---

### 获取变量

![获取变量](images/blocks/values/cu_var_get.png)

获取变量的值。

**Block ID:** `cu_var_get`

---

### 自定义物品

![自定义物品](images/blocks/values/cu_item_custom.png)

引用一个自定义物品。

**Block ID:** `cu_item_custom`

---

### 心情值

![心情值](images/blocks/values/cu_happiness.png)

获取玩家当前心情值。

**Block ID:** `cu_happiness`

---

### 体温

![体温](images/blocks/values/cu_temperature.png)

获取玩家当前体温。

**Block ID:** `cu_temperature`

---

### 饥饿值

![饥饿值](images/blocks/values/cu_hunger.png)

获取玩家当前饥饿值。

**Block ID:** `cu_hunger`

---

### 体重

![体重](images/blocks/values/cu_weight.png)

获取玩家当前体重。

**Block ID:** `cu_weight`

---

### X坐标

![X坐标](images/blocks/values/cu_position_x.png)

获取玩家当前 X 坐标。

**Block ID:** `cu_position_x`

---

### Y坐标

![Y坐标](images/blocks/values/cu_position_y.png)

获取玩家当前 Y 坐标。

**Block ID:** `cu_position_y`

---

### 物品耐久

![物品耐久](images/blocks/values/cu_item_condition.png)

获取当前物品的耐久度。

**Block ID:** `cu_item_condition`

---

### 物品名称

![物品名称](images/blocks/values/cu_item_name.png)

获取当前物品的名称。

**Block ID:** `cu_item_name`

---

### 世界时间

![世界时间](images/blocks/values/cu_world_time.png)

获取当前世界时间。

**Block ID:** `cu_world_time`

---

### 方块

![方块](images/blocks/values/cu_world_block_at.png)

获取指定坐标的方块类型。

**Block ID:** `cu_world_block_at`

---

### 限制范围

![限制范围](images/blocks/values/cu_math_clamp.png)

将数值限制在最小和最大值之间。

**Block ID:** `cu_math_clamp`

---

### 数学运算

![数学运算](images/blocks/values/cu_math_op.png)

执行数学运算（加减乘除等）。

**Block ID:** `cu_math_op`

---

### 数学函数

![数学函数](images/blocks/values/cu_math_func.png)

使用数学函数（四舍五入、绝对值等）。

**Block ID:** `cu_math_func`

---

### 随机整数

![随机整数](images/blocks/values/cu_math_random.png)

生成指定范围内的随机整数。

**Block ID:** `cu_math_random`

---

### 字符串操作

![字符串操作](images/blocks/values/cu_string_op.png)

执行字符串操作（长度、拼接等）。

**Block ID:** `cu_string_op`

---

### 字符串包含

![字符串包含](images/blocks/values/cu_string_contains.png)

检查字符串是否包含子字符串。

**Block ID:** `cu_string_contains`

---

### 玩家深度

![玩家深度](images/blocks/values/cu_world_depth.png)

获取玩家当前深度（米）。

**Block ID:** `cu_world_depth`

---

