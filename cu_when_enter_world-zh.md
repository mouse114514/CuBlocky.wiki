# 当进入世界

![当进入世界](images/blocks/events/cu_when_enter_world.png)

## 概述

玩家进入新世界/载入存档时触发一次。适合做世界级初始化、欢迎信息或世界专属设置。

属于**帽子积木**，只能放在脚本最顶端。

## 插槽

此积木没有参数插槽。

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | - | 帽子积木，不能连接 |
| 底部 | 语句 | 玩家进入世界时执行下方积木 |

## 典型用法

- 世界进入时设置世界级标记/变量
- 播放进入世界的欢迎演出
- 读取世界深度、世界时间等世界属性做初始化

## 示例

```
当进入世界
├── 将 worldLoaded 设为 1
├── 说话 "欢迎进入新世界"
└── 播放音效 "enter"
```

## 生成代码

该积木生成补丁标记 `//PATCH:Start`，注入插件类的 `Start()` 方法。

**Block ID:** `cu_when_enter_world`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_when_enter_world-en) | [事件积木](../Events-zh) | [积木参考](../Blocks-zh)