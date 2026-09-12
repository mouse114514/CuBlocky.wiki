# 事件积木

> **[English](Blocks-Events-en)** | [返回积木参考](Blocks-zh)

事件积木是"帽子积木"，只能放在脚本顶部，作为事件处理程序的入口点。当特定游戏事件发生时，对应的事件处理程序会被触发。

---

## 分类概览

| 属性 | 值 |
|------|-----|
| 颜色 | 橙色 (#ff8c1a) |
| 积木数量 | 10 |
| 主要用途 | 响应游戏事件 |
| 是否可嵌套 | 否（只能放在脚本顶部） |

---

## 积木列表

| 积木 | 名称 | 说明 |
|------|------|------|
| ![当 mod 启动](../../images/blocks/events/cu_when_awake.svg) | 当 mod 启动 | 游戏加载时触发 |
| ![每帧更新](../../images/blocks/events/cu_when_update.svg) | 每帧更新 | 每帧调用 |
| ![当受到伤害](../../images/blocks/events/cu_when_hurt.svg) | 当受到伤害 | 玩家受伤时 |
| ![当死亡](../../images/blocks/events/cu_when_die.svg) | 当死亡 | 玩家死亡时 |
| ![当拾起物品](../../images/blocks/events/cu_when_pickup.svg) | 当拾起物品 | 拾起物品时 |
| ![当丢弃物品](../../images/blocks/events/cu_when_drop.svg) | 当丢弃物品 | 丢弃物品时 |
| ![当穿戴装备](../../images/blocks/events/cu_when_wear.svg) | 当穿戴装备 | 穿戴装备时 |
| ![当被治疗](../../images/blocks/events/cu_when_heal.svg) | 当被治疗 | 被治疗时 |
| ![当濒死战起](../../images/blocks/events/cu_when_laststand.svg) | 当濒死战起 | 濒死站起时 |
| ![当进入世界](../../images/blocks/events/cu_when_enter_world.svg) | 当进入世界 | 进入新世界时 |

---

## 详细说明

### 当 mod 启动

![当 mod 启动](../../images/blocks/events/cu_when_awake.svg)

游戏加载时触发，通常用于初始化变量和设置。

**参数：** 无

**生成的 C# 代码：**
```csharp
public override void Awake()
{
    // 你的代码
}
```

**使用示例：**
```
当 mod 启动
  将 [计数器] 设为 [0]
  cu_talk ("模组已加载！")
```

---

### 每帧更新

![每帧更新](../../images/blocks/events/cu_when_update.svg)

每帧调用，用于持续更新的逻辑。

**参数：** 无

**生成的 C# 代码：**
```csharp
public override void Update()
{
    // 你的代码
}
```

**使用示例：**
```
每帧更新
  设置快乐度 ([快乐度] + [0.01])
  如果 <[快乐度] > [100]> 那么
    设置快乐度 [100]
```

---

### 当受到伤害

![当受到伤害](../../images/blocks/events/cu_when_hurt.svg)

玩家受伤时触发。

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| AMOUNT | Number | 受到的伤害值 |

**生成的 C# 代码：**
```csharp
public override void OnHurt(float amount)
{
    // 你的代码
}
```

**使用示例：**
```
当受到伤害 [amount]
  设置疼痛 ([疼痛] + [amount])
  如果 <[amount] > [10]> 那么
    cu_talk ("好痛！受到了 [amount] 点伤害")
```

---

### 当死亡

![当死亡](../../images/blocks/events/cu_when_die.svg)

玩家死亡时触发。

**参数：** 无

**生成的 C# 代码：**
```csharp
public override void OnDie()
{
    // 你的代码
}
```

**使用示例：**
```
当死亡
  cu_talk ("我死了...")
  设置血量 [100]
```

---

### 当拾起物品

![当拾起物品](../../images/blocks/events/cu_when_pickup.svg)

拾起物品时触发。

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| ITEM | Item | 拾起的物品 |

**生成的 C# 代码：**
```csharp
public override void OnPickup(Item item)
{
    // 你的代码
}
```

**使用示例：**
```
当拾起物品 [item]
  cu_talk ("拾起了 [item]")
```

---

### 当丢弃物品

![当丢弃物品](../../images/blocks/events/cu_when_drop.svg)

丢弃物品时触发。

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| ITEM | Item | 丢弃的物品 |

**生成的 C# 代码：**
```csharp
public override void OnDrop(Item item)
{
    // 你的代码
}
```

---

### 当穿戴装备

![当穿戴装备](../../images/blocks/events/cu_when_wear.svg)

穿戴装备时触发。

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| ITEM | Item | 穿戴的装备 |

**生成的 C# 代码：**
```csharp
public override void OnWear(Item item)
{
    // 你的代码
}
```

---

### 当被治疗

![当被治疗](../../images/blocks/events/cu_when_heal.svg)

被治疗时触发。

**参数：**

| 参数 | 类型 | 说明 |
|------|------|------|
| AMOUNT | Number | 治疗量 |

**生成的 C# 代码：**
```csharp
public override void OnHeal(float amount)
{
    // 你的代码
}
```

**使用示例：**
```
当被治疗 [amount]
  cu_talk ("恢复了 [amount] 点生命值")
```

---

### 当濒死战起

![当濒死战起](../../images/blocks/events/cu_when_laststand.svg)

濒死站起时触发。

**参数：** 无

**生成的 C# 代码：**
```csharp
public override void OnLastStand()
{
    // 你的代码
}
```

**使用示例：**
```
当濒死战起
  cu_talk ("我又站起来了！")
  设置体力 [50]
```

---

### 当进入世界

![当进入世界](../../images/blocks/events/cu_when_enter_world.svg)

进入新世界时触发。

**参数：** 无

**生成的 C# 代码：**
```csharp
public override void OnEnterWorld()
{
    // 你的代码
}
```

**使用示例：**
```
当进入世界
  cu_talk ("欢迎来到新世界！")
```

---

## 常见错误

### 错误 1：事件积木嵌套

**错误示例：**
```
当受到伤害 [amount]
  当死亡
    cu_talk ("死了")
```

**正确示例：**
```
当受到伤害 [amount]
  cu_talk ("受伤了")

当死亡
  cu_talk ("死了")
```

**说明：** 事件积木不能嵌套，每个事件处理程序必须独立放置。

---

### 错误 2：在事件积木中使用返回值

**错误示例：**
```
当死亡
  如果 <(当死亡) = [真]> 那么
    cu_talk ("死了")
```

**正确示例：**
```
当死亡
  cu_talk ("死了")
```

**说明：** 事件积木不返回值，不能在条件判断中使用。

---

## 下一步

- [注册积木](Blocks-Register-zh) - 了解如何注册物品、配方等
- [身体积木](Blocks-Body-zh) - 了解如何操作玩家状态
- [流程积木](Blocks-Flow-zh) - 了解如何使用条件和循环
