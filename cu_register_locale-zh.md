# 注册本地化

![注册本地化](images/blocks/locales/cu_register_locale.png)

## 概述

为物品、建筑或标题注册中英双语本地化文本。游戏会按玩家语言偏好（`lang.txt`）显示对应的名称。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| TYPE | 下拉框插槽 | 本地化类型：`物品(item)` / `建筑(building)` / `标题(title)` |
| ID | 字符串插槽（文本字段） | 目标 ID（如物品 ID） |
| ZH | 字符串插槽（文本字段） | 中文文本 |
| EN | 字符串插槽（文本字段） | 英文文本 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 / 底部 | - | 无语句连接（纯声明积木） |

## 下拉框选项

| 选项 | 值 | 说明 |
|------|-----|------|
| 物品(item) | `item` | 注册物品名称/描述 |
| 建筑(building) | `building` | 注册建筑名称/描述 |
| 标题(title) | `title` | 注册界面标题文本 |

## 生成代码

生成 `//REGISTER_LOCALE:{"Type":...,"Id":...,"Zh":...,"En":...}` 注册标记。

**Block ID:** `cu_register_locale`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_register_locale-en) | [本地化积木](../Locales-zh) | [积木参考](../Blocks-zh)