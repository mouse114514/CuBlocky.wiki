# 设置腐烂时间

![设置腐烂时间](images/blocks/items/cu_item_set_decay.png)

## 概述

设置指定物品的腐烂时间。

> ⚠️ **当前为占位积木**：物品腐烂时间属于注册期数据（`ItemInfo.decayMinutes`），**运行期无法修改**。生成器当前只输出一条注释（`/* item.decayMinutes is registration-time only (ItemInfo.decayMinutes), cannot be set at runtime */`），不会真正改变游戏状态。若要修改请在 `注册物品` 时决定，或等待后续版本支持运行期设置。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| VALUE | 数字插槽 | 腐烂时间数值（浮点数） |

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

当前生成注释 `/* item.decayMinutes is registration-time only (ItemInfo.decayMinutes), cannot be set at runtime */`。

**Block ID:** `cu_item_set_decay`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_item_set_decay-en) | [物品操作积木](../Items-zh) | [积木参考](../Blocks-zh)