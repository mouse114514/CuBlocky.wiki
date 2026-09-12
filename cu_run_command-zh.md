# 执行命令

![执行命令](images/blocks/bodies/cu_run_command.png)

## 概述

执行一条游戏控制台命令（字符串）。功能等同于在游戏内按 `~` 输入指令。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| COMMAND | 字符串插槽 | 要执行的控制台命令文本 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

生成 `ConsoleScript.ExecuteCommand(<命令>);`。

**Block ID:** `cu_run_command`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_run_command-en) | [身体积木](../Bodies-zh) | [积木参考](../Blocks-zh)