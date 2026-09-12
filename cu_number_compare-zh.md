# 数字比较

![数字比较](images/blocks/booleans/cu_number_compare.png)

## 概述

比较两个数字的大小关系，返回布尔值。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| A | 数字插槽 | 左操作数 |
| B | 数字插槽 | 右操作数 |

## 下拉框选项

| 下拉栏 | 选项 | 值 | 含义 |
|--------|------|-----|------|
| OP | 大于 | `>` | A > B |
| OP | 小于 | `<` | A < B |
| OP | 等于 | `=` | A == B |
| OP | 大于等于 | `≥` | A >= B |
| OP | 小于等于 | `≤` | A <= B |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 输出 | 布尔 | 比较结果 |

## 生成代码

生成 `A OP比较符 B`（`=` 生成 `==`）。

**Block ID:** `cu_number_compare`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_number_compare-en) | [布尔积木](../Booleans-zh) | [积木参考](../Blocks-zh)