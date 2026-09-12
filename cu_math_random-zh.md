# 随机整数

![随机整数](images/blocks/values/cu_math_random.png)

## 概述

生成一个随机整数，范围从 FROM 到 TO（含两端）。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| FROM | 数字插槽 | 随机范围最小值 |
| TO | 数字插槽 | 随机范围最大值 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 输出 | 数字 | 随机整数 |

## 生成代码

生成 `UnityEngine.Random.Range(FROM, TO + 1)`。

**Block ID:** `cu_math_random`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_math_random-en) | [数值报告积木](../Values-zh) | [积木参考](../Blocks-zh)