# 播放音效

![播放音效](images/blocks/sounds/cu_play_sound.png)

## 概述

在玩家当前位置播放一个游戏音效（不指定坐标）。

## 插槽

此积木使用下拉框选择音效，没有参数插槽。

## 下拉框选项

| 下拉栏 | 选项 | 值 |
|--------|------|-----|
| SOUND | 使用物品 | `useItem` |
| SOUND | 吃脆响 | `eatCrunch` |
| SOUND | 吃生肉 | `eatFlesh` |
| SOUND | 喝水 | `drink` |
| SOUND | 合成 | `combine` |
| SOUND | 打击 | `hit` |

## 连接

| 连接 | 类型 | 说明 |
|------|------|------|
| 顶部 | 语句 | 可接在上一个语句后 |
| 底部 | 语句 | 可继续连接下一个语句 |

## 生成代码

生成 `Sound.Play("<音效>", body.transform.position);`。

**Block ID:** `cu_play_sound`

---

> [English](https://github.com/mouse114514/CuBlocky/wiki/cu_play_sound-en) | [音效积木](../Sounds-zh) | [积木参考](../Blocks-zh)