# 逻辑比较

![逻辑比较](images/blocks/booleans/cu_logic_compare.png)

## 概述

对两个布尔值执行逻辑运算：且（AND）或（OR）。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| A | 布尔插槽 | 左操作数 |
| B | 布尔插槽 | 右操作数 |

## 下拉框选项

| 下拉栏 | 选项 | 值 | 含义 |
|--------|------|-----|------|
| OP | 且 | `AND` | A 与 B 都为真才为真 |
| OP | 或 | `OR` | A 或 B 任一为真即为真 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 输出 | 布尔 | 逻辑运算结果 |

## 生成代码

- 且 → `A && B`
- 或 → `A || B`

**Block ID:** `cu_logic_compare`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_logic_compare-en) | [布尔积木](../Booleans-zh) | [积木参考](../Blocks-zh)