# 设置物品价值

![设置物品价值](images/blocks/items/cu_item_set_value.png)

## 概述

设置指定物品的价值。

> ⚠️ **当前为占位积木**：物品价值属于注册期数据（`ItemInfo.value`），**运行期无法修改**。生成器当前只输出一条注释（`/* item.value is registration-time only (ItemInfo.value), cannot be set at runtime */`），不会真正改变游戏状态。若要修改请在 `注册物品` 时决定，或等待后续版本实现面向物品实例的价值字段。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| VALUE | 数字插槽 | 价值数值（浮点数） |

## 下拉框选项

| 下拉栏 | 选项 | 值 | 说明 |
|--------|------|-----|------|
| TARGET | 当前物品 | `this` | 操作当前手中物品 |
| TARGET | 左手 | `left` | 操作左手物品 |
| TARGET | 右手 | `right` | 操作右手物品 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

当前生成注释 `/* item.value is registration-time only (ItemInfo.value), cannot be set at runtime */`。

**Block ID:** `cu_item_set_value`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_item_set_value-en) | [物品操作积木](../Items-zh) | [积木参考](../Blocks-zh)