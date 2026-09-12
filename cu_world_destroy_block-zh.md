# 破坏方块

![破坏方块](images/blocks/worlds/cu_world_destroy_block.png)

## 概述

破坏指定世界坐标的方块（将该格设置为空，tile=0）。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| X | 数字插槽 | 世界 X 坐标 |
| Y | 数字插槽 | 世界 Y 坐标 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

生成 `WorldGeneration.world.SetBlock(new Vector2Int(X, Y), 0);`。

**Block ID:** `cu_world_destroy_block`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_world_destroy_block-en) | [世界操作积木](../Worlds-zh) | [积木参考](../Blocks-zh)