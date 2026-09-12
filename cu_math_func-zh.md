# 数学函数

![数学函数](images/blocks/values/cu_math_func.png)

## 概述

对数值应用数学函数：四舍五入、取绝对值、开方、取反。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| NUM | 数字插槽 | 输入数值 |

## 下拉框选项

| 下拉栏 | 选项 | 值 | 含义 |
|--------|------|-----|------|
| FUNC | 四舍五入 | `ROUND` | 四舍五入取整 |
| FUNC | 绝对值 | `ABS` | 取绝对值 |
| FUNC | 平方根 | `SQRT` | 开平方 |
| FUNC | 取反 | `NEG` | 变号 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 输出 | 数字 | 函数结果 |

## 生成代码

- 四舍五入 → `(int)System.Math.Round(NUM)`
- 绝对值 → `System.Math.Abs(NUM)`
- 平方根 → `System.Math.Sqrt(NUM)`
- 取反 → `(-NUM)`

**Block ID:** `cu_math_func`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_math_func-en) | [数值报告积木](../Values-zh) | [积木参考](../Blocks-zh)