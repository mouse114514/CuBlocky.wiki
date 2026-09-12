# 精灵图

![精灵图](images/blocks/registers/cu_sprite_ref.png)

## 概述

引用一张精灵图资源（图片文件名）。这是**值积木**，只能插入到别的积木的插槽中，用于给物品、状态效果等提供图标。

不会单独出现在脚本里，而是被填进 `注册物品`、`注册状态效果` 的 SPRITE_REF 插槽。

## 插槽

| 插槽 | 类型 | 说明 |
|------|------|------|
| ASSET | 字符串插槽（文本） | 精灵图文件名，默认 `sprite.png` |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 输出 | 精灵图 | 可插入一切需要精灵图类型的插槽 |

## 典型用法

- 在 `注册物品` 的 SPRITE_REF 插槽中指定物品图标
- 在 `注册状态效果` 的 SPRITE_REF 插槽中指定状态图标

## 生成代码

产出精灵图资源字符串，如 `"sprite.png"`，注入到父积木的注册代码中。

## 示例

```
注册物品 id "customSword" 名称 "示例剑" 描述 "测试剑" 精灵图 [精灵图 "sword.png"]
```

**Block ID:** `cu_sprite_ref`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_sprite_ref-en) | [注册积木](../Registers-zh) | [积木参考](../Blocks-zh)