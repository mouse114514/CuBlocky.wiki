# 方块

![方块](images/blocks/values/cu_world_block_at.png)

## 概述

获取指定世界坐标的方块类型 ID（数值）。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| X | 数字插槽 | 世界 X 坐标 |
| Y | 数字插槽 | 世界 Y 坐标 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 输出 | 数字 | 该格的方块类型 ID |

## 典型用法

- 探测脚下/头顶方块类型做环境判断
- 配合 `如果` 判断特定地形

## 生成代码

生成 `WorldGeneration.world.GetBlock(new Vector2Int(X, Y))`。

**Block ID:** `cu_world_block_at`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_world_block_at-en) | [数值报告积木](../Values-zh) | [积木参考](../Blocks-zh)