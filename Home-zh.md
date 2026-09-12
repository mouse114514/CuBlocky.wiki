# CuBlocky

> **[English](Home-en)** | [返回首页](Home)

CuBlocky 是一个 Scratch 风格的可视化积木编辑器，用于创建 [Casualties Unknown](https://store.steampowered.com/app/3113590/Casualties_Unknown/) 模组。

通过拖拽积木，你可以可视化地设计模组的逻辑和内容，然后一键编译为完整的 [CUCoreLib (CCL)](https://github.com/jimmyking9999999/CUCoreLib) 依赖模组项目（DLL）。

---

## 功能特性

### 核心功能

- **可视化积木编辑器** — 基于 Blockly v12.5，使用 zelos 渲染器，支持无限滚动工作区
- **100+ 积木类型** — 涵盖事件、身体/肢体、物品、配方、建筑、地块、液体、世界操作、流程控制、数学、变量、列表等 14 个分类
- **高级物品系统** — 支持工具、可穿戴、容器、电池、光源、绷带、注射器、液体容器等 CCL CustomItemInfo 属性
- **自定义液体** — 注册自定义液体（支持颜色、可饮用/可注射等标志）
- **事件系统** — 10 个游戏事件钩子（Harmony 补丁）：启动、更新、受伤、死亡、拾取、丢弃、穿戴、治疗、濒死、进入世界
- **物品使用处理器** — 自定义物品使用/肢体使用行为

### 素材与项目管理

- **素材管理** — 上传精灵图，项目级素材存储，积木内精灵图选择器
- **一键构建** — 蓝图 → C# 项目 → DLL，自动处理所有编译步骤
- **项目管理** — 创建、打开、保存、删除模组项目，支持 `.cbp` 蓝图文件
- **自动保存** — 工作区状态自动保存到 localStorage

### 用户体验

- **双语界面** — 中/英文实时切换，无需刷新页面
- **100+ 原版物品** — 下拉菜单包含所有游戏物品，方便选择
- **自动打开浏览器** — 服务器启动时自动打开默认浏览器

---

## 快速开始

### 环境要求

| 要求 | 说明 |
|------|------|
| 操作系统 | Windows 10/11 |
| .NET 9 运行时 | [下载](https://dotnet.microsoft.com/download/dotnet/9.0) |
| Casualties Unknown | [Steam 商店](https://store.steampowered.com/app/3113590/Casualties_Unknown/) |
| CUCoreLib (CCL) | [安装指南](https://cucorelib.jimmyking.dev) |

### 运行方式

#### 方式一：预编译版（推荐新手）

1. 前往 [Releases](https://github.com/mouse114514/CuBlocky/releases) 下载最新版本
2. 解压到任意目录
3. 双击运行 `CuBlocky.Server.exe`
4. 浏览器自动打开 `http://localhost:5099`

#### 方式二：源码模式（推荐开发者）

1. 克隆仓库：
   ```bash
   git clone https://github.com/mouse114514/CuBlocky.git
   cd CuBlocky
   ```
2. 运行启动脚本：
   ```powershell
   .\Launch.ps1
   ```
3. 浏览器打开 `http://localhost:5099`

---

## 文档导航

| 页面 | 说明 | 适合人群 |
|------|------|----------|
| [快速开始](Getting-Started-zh) | 7 步创建你的第一个模组 | 新手用户 |
| [积木参考](Blocks-zh) | 所有 100+ 积木，按分类整理 | 所有用户 |
| [API 参考](API-zh) | 后端 REST 端点，数据模型 | 开发者 |

---

## 积木分类

| 分类 | 颜色 | 积木数量 | 说明 |
|------|------|---------|------|
| **事件** | 橙色 | 10 | 游戏事件钩子（帽子积木）：启动、更新、受伤、死亡等 |
| **注册** | 粉色 | 14 | 物品/配方/建筑/地块/液体/本地化注册，CCL 高级属性 |
| **身体** | 绿色 | 20+ | 玩家状态：吃、喝、睡觉、说话、设置疼痛/压力/心率/免疫力等 |
| **肢体** | 青色 | 15+ | 单肢健康、疼痛、出血、感染；骨折/修复/脱臼/截肢 |
| **物品** | 蓝色 | 12 | 物品操作：使用、消耗、设置耐久/重量/价值/腐烂/旋转 |
| **音效** | 紫色 | 2 | 播放音效 |
| **世界** | 青色 | 7 | 设置/破坏/替换地块、生成物品、给予玩家物品 |
| **建筑** | 青色 | 4 | 注册建筑（血量、放置方式、属性） |
| **地块** | 棕色 | 4 | 注册地块（血量、碰撞体、生成样式、属性） |
| **本地化** | 靛色 | 1 | 注册翻译（物品/建筑/标题）中/英文 |
| **流程** | 深橙色 | 5 | 如果/否则、重复、当循环、从...到循环 |
| **值** | 亮绿色 | 15+ | 数字、字符串、数学运算、随机数、限制、字符串操作 |
| **布尔** | 深紫色 | 10+ | 真/假、比较、逻辑且/或/非 |
| **变量** | 珊瑚色 | 2 | 设置/增加变量 |
| **列表** | 紫色 | 3 | 创建列表、获取项、长度、添加项 |

---

## 高级物品属性（CCL）

| 积木 | 属性 |
|------|------|
| **工具** | 伤害、结构伤害、距离、击退、冷却、体力消耗、穿透 |
| **可穿戴** | 穿戴部位、插槽ID、护甲、隔离、耐久损失倍率 |
| **容器** | 容量、单物品最大重量、减重、物品可见、标签限制 |
| **电池** | 预设(Small/Medium/Large)、初始电量、随机带电池 |
| **光源** | 强度、外半径、颜色(R/G/B) |
| **绷带** | 效力、皮肤治疗、止血、止痛、骨恢复、脱臼恢复 |
| **注射器** | 容量、每次注射、自动填充、默认液体 |
| **液体容器** | 容量、自动填充、默认液体ID、默认液体量 |

---

## 项目结构

```
CuBlocky/
├── server/                 # .NET 9 后端
│   ├── Compiler/
│   │   ├── CodeEmitter.cs      # C# 代码生成
│   │   ├── ProjectEmitter.cs   # 项目文件生成
│   │   └── BlocksCompiler.cs   # 构建编排
│   ├── Models/
│   │   └── Blueprint.cs        # 数据模型
│   └── Program.cs              # Kestrel 服务器 + API
├── web/                    # Vite + React 前端
│   └── src/
│       ├── blocklySetup.ts     # 积木定义 + 代码生成器
│       ├── components/
│       │   ├── BlockEditor.tsx  # Blockly 工作区
│       │   ├── ItemForm.tsx     # 物品编辑器（带标签页）
│       │   └── RecipeForm.tsx   # 配方编辑器
│       └── types.ts            # TypeScript 接口
├── LICENSE                 # MIT 许可证
└── README.md
```

---

## 相关链接

- [GitHub 仓库](https://github.com/mouse114514/CuBlocky) — 源代码和问题追踪
- [CCL 文档](https://cucorelib.jimmyking.dev) — CUCoreLib 官方文档
- [CCL 源码](https://github.com/jimmyking9999999/CUCoreLib) — CUCoreLib GitHub 仓库
- [MIT 许可证](https://github.com/mouse114514/CuBlocky/blob/master/LICENSE) — 开源协议

---

## 许可证

CuBlocky 使用 [MIT 许可证](https://github.com/mouse114514/CuBlocky/blob/master/LICENSE) 开源。你可以自由使用、修改和分发本软件。
