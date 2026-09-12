# 重复...次

![重复...次](images/blocks/flows/cu_repeat.png)

## 概述

将内部语句重复执行指定次数。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| TIMES | 数字插槽 | 重复次数 |
| SUBSTACK | 语句插槽 | 要重复执行的语句序列 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

生成 `for (int _i = 0; _i < <次数>; _i++) { ... }`。

## 示例

```
重复 3 次
└── 播放音效 "hit"
```

**Block ID:** `cu_repeat`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_repeat-en) | [流程控制积木](../Flows-zh) | [积木参考](../Blocks-zh)