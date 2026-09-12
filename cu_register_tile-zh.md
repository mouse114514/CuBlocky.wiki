# 注册地块

![注册地块](images/blocks/tiles/cu_register_tile.png)

## 概述

注册一个新地块（ID、名称、描述）。地块是构成世界的格状元素，注册后可被 `设置地块` 放置。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| ID | 字符串插槽（文本字段） | 地块唯一标识（默认 `myTile`） |
| NAME | 字符串插槽（文本字段） | 地块显示名称 |
| DESC | 字符串插槽（文本字段） | 地块描述 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 / 底部 | - | 无语句连接（纯声明积木） |

## 生成代码

生成 `//REGISTER_TILE:{"Id":...,"Name":...,"Desc":...}` 注册标记。

**Block ID:** `cu_register_tile`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_register_tile-en) | [地块积木](../Tiles-zh) | [积木参考](../Blocks-zh)