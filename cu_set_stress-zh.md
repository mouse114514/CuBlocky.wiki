# 设置压力

![设置压力](images/blocks/bodies/cu_set_stress.png)

## 概述

设置玩家的压力水平。压力影响心态与行为稳定性。

> ⚠️ **当前为占位积木**：底层 `body.stress` 字段并不存在，生成器当前只输出一条注释（`/* body.stress does not exist; use averagePain or another field */`），不会真正改变游戏状态。后续版本会用平均疼痛等可用字段实现。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| VALUE | 数字插槽 | 压力数值（浮点数） |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

当前生成注释 `/* body.stress does not exist; use averagePain or another field */`。

**Block ID:** `cu_set_stress`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_set_stress-en) | [身体积木](../Bodies-zh) | [积木参考](../Blocks-zh)