# 注册状态效果

![注册状态效果](images/blocks/registers/cu_register_status.png)

## 概述

注册一个自定义状态效果（Buff/Debuff），定义其 ID、名称、类型、描述和精灵图。注册后可被 `状态` 取值积木引用，配合 `设置状态` 施加到玩家身上。

通常放在 `当mod启动` 事件下执行。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| ID | 状态插槽 | 状态效果唯一标识。填入 `状态` 取值积木 |
| NAME | 字符串插槽（文本） | 状态显示名称，默认 `My Status` |
| TYPE | 下拉框插槽 | 状态类型：`正面效果(buff)` / `负面效果(debuff)` |
| DESC | 字符串插槽（文本） | 状态描述，默认 `A status effect` |
| SPRITE_REF | 精灵图插槽 | 状态图标。填入 `精灵图` 取值积木 |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 / 底部 | - | 无语句连接（纯声明积木） |

## 下拉框选项

| 选项 | 值 |
|------|-----|
| 正面效果 | `buff` |
| 负面效果 | `debuff` |

## 生成代码

生成状态效果注册代码，加入游戏的状态效果表。

## 示例

```
当mod启动
└── 注册状态效果 id "bleeding" 名称 "流血" 类型 负面效果 描述 "持续失血" 精灵图 "bleed.png"
```

**Block ID:** `cu_register_status`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_register_status-en) | [注册积木](../Registers-zh) | [积木参考](../Blocks-zh)