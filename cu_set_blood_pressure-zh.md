# 设置血压

![设置血压](images/blocks/bodies/cu_set_blood_pressure.png)

## 概述

设置玩家的血压。血压异常（过高或过低）会导致头晕、晕厥等症状。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| VALUE | 数字插槽 | 血压数值（浮点数） |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

生成 `body.bloodPressure = <值>f;`。

**Block ID:** `cu_set_blood_pressure`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_set_blood_pressure-en) | [身体积木](../Bodies-zh) | [积木参考](../Blocks-zh)