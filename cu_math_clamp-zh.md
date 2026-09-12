# 限制范围

![限制范围](images/blocks/values/cu_math_clamp.png)

## 概述

将数值限制在最小值和最大值之间（小于最小值取最小值，大于最大值取最大值）。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| VALUE | 数字插槽 | 要限制的数值 |
| MIN | 数字插槽 | 最小值 |
| MAX | 数字插槽 | 最大值 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 输出 | 数字 | 限制后的结果 |

## 生成代码

生成 `Mathf.Clamp(VALUE, MIN, MAX)`。

**Block ID:** `cu_math_clamp`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_math_clamp-en) | [数值报告积木](../Values-zh) | [积木参考](../Blocks-zh)