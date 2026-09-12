# 设置疼痛

![设置疼痛](images/blocks/bodies/cu_set_pain.png)

## 概述

设置玩家疼痛程度。疼痛会降低操作精确度、影响心态，是身体状态的核心指标之一。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| VALUE | 数字插槽 | 疼痛数值（浮点数） |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

生成 `body.limbs[0].pain = <值>f;`。

**Block ID:** `cu_set_pain`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_set_pain-en) | [身体积木](../Bodies-zh) | [积木参考](../Blocks-zh)