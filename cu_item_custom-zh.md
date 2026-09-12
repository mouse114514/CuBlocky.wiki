# 自定义物品

![自定义物品](images/blocks/values/cu_item_custom.png)

## 概述

按 ID 引用一个自定义物品的标识。产出物品 ID 字符串，可插入一切需要物品类型的插槽。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| ID | 字符串插槽（文本字段） | 自定义物品 ID（默认 `myItem`），需与 `注册物品` 中注册的 ID 一致 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 输出 | 物品 | 物品 ID 引用 |

## 典型用法

- 作为 `生成物品`/`给予玩家物品` 的物品参数
- 作为 `物品使用时` 事件的 ITEM 插槽

## 生成代码

生成 `"<ID>"`。

**Block ID:** `cu_item_custom`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_item_custom-en) | [数值报告积木](../Values-zh) | [积木参考](../Blocks-zh)