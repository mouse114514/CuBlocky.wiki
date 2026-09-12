# 世界深度

![世界深度](images/blocks/values/cu_world_depth.png)

## 概述

获取玩家当前所处世界深度（以米为单位）。

## 插槽

此积木没有插槽。

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 输出 | 数字 | 当前深度（米） |

## 典型用法

- 在设定的深度阈值触发机关
- 配合 `设置气压`/`设置温度` 做深度渐变的惩罚

## 生成代码

生成 `WorldGeneration.world.PlayerTotalDepthMeters()`。

**Block ID:** `cu_world_depth`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_world_depth-en) | [数值报告积木](../Values-zh) | [积木参考](../Blocks-zh)