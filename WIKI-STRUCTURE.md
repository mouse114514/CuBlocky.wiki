# Wiki 页面结构规划

本文档规划 CuBlocky Wiki 的完整页面结构，每个页面专注于一个特定主题，包含详细的说明和图片。

---

## 页面结构

### 主页
- **Home** - 语言选择入口
- **Home-zh** - 中文主页
- **Home-en** - 英文主页

### 快速开始
- **Getting-Started-zh** - 中文快速开始指南
- **Getting-Started-en** - 英文快速开始指南

### 积木参考（按分类拆分）
- **Blocks-Events-zh** - 事件积木详解
- **Blocks-Register-zh** - 注册积木详解
- **Blocks-Body-zh** - 身体积木详解
- **Blocks-Limb-zh** - 肢体积木详解
- **Blocks-Item-zh** - 物品积木详解
- **Blocks-World-zh** - 世界积木详解
- **Blocks-Flow-zh** - 流程积木详解
- **Blocks-Value-zh** - 值积木详解
- **Blocks-Boolean-zh** - 布尔积木详解
- **Blocks-Variable-zh** - 变量积木详解

### 教程
- **Tutorial-FirstMod-zh** - 第一个模组教程
- **Tutorial-AdvancedItems-zh** - 高级物品教程
- **Tutorial-EventHandlers-zh** - 事件处理教程
- **Tutorial-CraftingRecipes-zh** - 合成配方教程

### API 参考
- **API-zh** - API 概览
- **API-Build-zh** - 构建 API 详解
- **API-Projects-zh** - 项目管理 API 详解
- **API-Assets-zh** - 素材管理 API 详解

### 其他
- **FAQ-zh** - 常见问题解答
- **Troubleshooting-zh** - 故障排除
- **Contributing-zh** - 贡献指南

---

## 页面模板

每个积木分类页面应包含：

1. **分类概述** - 分类颜色、积木数量、主要用途
2. **积木列表** - 所有积木的表格，包含图片、名称、说明
3. **详细说明** - 每个积木的详细参数说明
4. **使用示例** - 实际使用场景的代码示例
5. **常见错误** - 常见错误和解决方法

---

## 图片规范

所有积木图片使用 SVG 格式，存储在 `wiki_temp/images/blocks/` 目录。

### 图片引用格式

```markdown
![积木名称](../../images/blocks/分类/积木ID.svg)
```

### 示例

```markdown
![当受到伤害](../../images/blocks/events/cu_when_hurt.svg)
```
