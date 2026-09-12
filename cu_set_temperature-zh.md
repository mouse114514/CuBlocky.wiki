# 设置体温

![设置体温](images/blocks/bodies/cu_set_temperature.png)

## 概述

设置玩家的体温。体温影响角色生理状态，过高或过低都会引发负面效果。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| VALUE | 数字插槽 | 体温数值（浮点数） |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

生成 `body.temperature = <值>f;`。

**Block ID:** `cu_set_temperature`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_set_temperature-en) | [身体积木](../Bodies-zh) | [积木参考](../Blocks-zh)