# 是否存活

![是否存活](images/blocks/booleans/cu_is_alive.png)

## 概述

检查玩家当前是否存活（未处于濒死死亡状态）。

## 插槽

此积木没有插槽。

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 输出 | 布尔 | 存活返回 `true`，濒死死亡返回 `false` |

## 典型用法

- 作为 `如果` 积木的条件，存活时执行恢复逻辑
- 组合 `非` 积木写死亡分支

## 生成代码

生成 `!body.isDying`。

**Block ID:** `cu_is_alive`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_is_alive-en) | [布尔积木](../Booleans-zh) | [积木参考](../Blocks-zh)