# 改变变量

![改变变量](images/blocks/variables/cu_var_change.png)

## 概述

将指定变量增加一个数值（负数即减少）。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| NAME | 字符串插槽（文本字段） | 变量名（默认 `myVar`），需与 `获取变量` 中的名字一致 |
| VALUE | 数字插槽 | 要增加的值 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

生成 `_<变量名> += <值>;`。

**Block ID:** `cu_var_change`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_var_change-en) | [变量积木](../Variables-zh) | [积木参考](../Blocks-zh)