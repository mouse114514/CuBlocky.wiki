# 物品是否装备中

![物品是否装备中](images/blocks/booleans/cu_item_is_equipped.png)

## 概述

检查当前物品是否已被玩家穿戴（装备中）。此积木基于"当前物品"上下文判断，需在物品相关事件（如 `物品使用时`）中使用才能有意义。

## 插槽

此积木没有插槽。

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 输出 | 布尔 | 已装备返回 `true` |

## 生成代码

生成 `PlayerCamera.main.body.HasWearable(item.id)`。

**Block ID:** `cu_item_is_equipped`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_item_is_equipped-en) | [布尔积木](../Booleans-zh) | [积木参考](../Blocks-zh)