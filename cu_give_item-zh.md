# 给予玩家物品

![给予玩家物品](images/blocks/worlds/cu_world_give_item.png)

## 概述

给玩家物品栏添加指定物品。物品在玩家位置生成并自动拾入背包。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| ITEM | 物品插槽 | 要给的物品，填入 `物品`/`自定义物品` 取值积木（默认 `bandage`） |
| COUNT | 数字插槽 | 数量（当前实现实际插入一个物品实例） |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

生成实例化物品 + `body.PickUpItem(item, 0, true)` 的代码块。

**Block ID:** `cu_give_item`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_give_item-en) | [世界操作积木](../Worlds-zh) | [积木参考](../Blocks-zh)