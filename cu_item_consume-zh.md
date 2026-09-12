# 消耗物品

![消耗物品](images/blocks/items/cu_item_consume.png)

## 概述

减少指定物品的耐久（condition）指定数值，实现物品消耗。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| AMOUNT | 数字插槽 | 消耗的耐久数值（浮点数） |

## 下拉框选项

| 下拉栏 | 选项 | 值 | 说明 |
|--------|------|-----|------|
| TARGET | 当前物品 | `this` | 消耗当前手中物品 |
| TARGET | 左手 | `left` | 消耗左手物品 |
| TARGET | 右手 | `right` | 消耗右手物品 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

生成 `item.condition -= <值>f;`（耐久直接减少）。

**Block ID:** `cu_item_consume`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_item_consume-en) | [物品操作积木](../Items-zh) | [积木参考](../Blocks-zh)