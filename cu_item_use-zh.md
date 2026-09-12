# 使用/丢弃/装备物品

![使用/丢弃/装备物品](images/blocks/items/cu_item_use.png)

## 概述

对指定目标物品执行操作：使用（触发 useAction）、丢弃或装备。

## 插槽

此积木使用下拉框选择目标与动作，没有参数插槽。

## 下拉框选项

| 下拉栏 | 选项 | 值 | 说明 |
|--------|------|-----|------|
| TARGET | 当前物品 | `this` | 操作当前手中物品 |
| TARGET | 左手 | `left` | 操作左手（`limb[0].handItem`）持有的物品 |
| TARGET | 右手 | `right` | 操作右手（`limb[1].handItem`）持有的物品 |
| ACTION | 使用 | `use` | 触发物品的 `useAction` |
| ACTION | 丢弃 | `drop` | 丢弃物品 |
| ACTION | 装备 | `equip` | 穿戴物品 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

- 使用 → `item.Stats.useAction?.Invoke(body, item);`
- 丢弃 → `body.DropItem(item);`
- 装备 → `body.WearWearable(item);`

**Block ID:** `cu_item_use`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_item_use-en) | [物品操作积木](../Items-zh) | [积木参考](../Blocks-zh)