# 设置物品耐久

![设置物品耐久](images/blocks/items/cu_item_set_condition.png)

## 概述

对指定物品的耐久（condition）执行操作：设为指定值、增加或减少。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| VALUE | 数字插槽 | 耐久操作数值（浮点数） |

## 下拉框选项

| 下拉栏 | 选项 | 值 | 说明 |
|--------|------|-----|------|
| TARGET | 当前物品 | `this` | 操作当前手中物品 |
| TARGET | 左手 | `left` | 操作左手物品 |
| TARGET | 右手 | `right` | 操作右手物品 |
| OP | 设为 | `=` | `condition = <值>` |
| OP | 增加 | `+` | `condition += <值>` |
| OP | 减少 | `-` | `condition -= <值>` |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

- 设为 → `item.condition = <值>f;`
- 增加 → `item.condition += <值>f;`
- 减少 → `item.condition -= <值>f;`

**Block ID:** `cu_item_set_condition`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_item_set_condition-en) | [物品操作积木](../Items-zh) | [积木参考](../Blocks-zh)