# 注册建筑

![注册建筑](images/blocks/buildings/cu_register_building.png)

## 概述

注册一个新建筑（ID、名称、描述）。注册后可通过 `设置建筑属性` 微调属性，并在世界中放置。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| ID | 字符串插槽（文本字段） | 建筑唯一标识（默认 `myBuilding`） |
| NAME | 字符串插槽（文本字段） | 建筑显示名称 |
| DESC | 字符串插槽（文本字段） | 建筑描述 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 / 底部 | - | 无语句连接（纯声明积木） |

## 生成代码

生成 `//REGISTER_BUILDING:{"Id":...,"Name":...,"Desc":...}` 注册标记。

**Block ID:** `cu_register_building`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_register_building-en) | [建筑积木](../Buildings-zh) | [积木参考](../Blocks-zh)