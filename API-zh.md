# API Reference

> **[English](API-en)**

## 端点列表

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/catalog` | 积木目录（前端调色板） |
| POST | `/api/build` | 构建模组 DLL |
| POST | `/api/compile/project` | 预览生成文件 |
| POST | `/api/compile/register` | 编译注册代码 |
| GET | `/api/projects` | 列出所有项目 |
| POST | `/api/projects` | 创建新项目 |
| GET | `/api/projects/{name}` | 加载项目 |
| PUT | `/api/projects/{name}` | 保存项目 |
| DELETE | `/api/projects/{name}` | 删除项目 |
| GET | `/api/projects/{name}/assets` | 列出项目素材 |
| POST | `/api/projects/{name}/assets/upload` | 上传精灵图 |
| DELETE | `/api/projects/{name}/assets/{file}` | 删除素材 |
| GET | `/api/projects/{name}/assets/raw/{file}` | 获取素材原始文件 |

---

## 详细说明

### GET /api/catalog

返回所有可用积木的目录。

**响应：**
```json
{
  "nodes": [
    { "type": "cu_register_item", "category": "Register" },
    ...
  ]
}
```

### POST /api/build

从蓝图构建模组 DLL。

**请求体：** Blueprint JSON

**响应：**
```json
{
  "success": true,
  "message": "Build succeeded!",
  "dllPath": "D:\\...\\builds\\MyMod\\bin\\Release\\MyMod.dll",
  "buildDir": "D:\\...\\builds\\MyMod"
}
```

**构建流程：**
1. 生成 C# 源文件（Plugin.cs, RegisterContent.cs, EventHandlers.cs）
2. 写入 `builds/{ModName}/` 目录
3. 复制项目素材到 `Sprites/` 子目录
4. 运行 `dotnet build -c Release`
5. 返回构建结果

### POST /api/compile/project

预览将要生成的文件（不实际写入磁盘）。

**请求体：** Blueprint JSON

**响应：**
```json
{
  "files": {
    "MyMod.csproj": "...",
    "Plugin.cs": "...",
    "RegisterContent.cs": "..."
  }
}
```

### POST /api/compile/register

仅编译注册代码。

**请求体：** Blueprint JSON

**响应：**
```json
{
  "registerContent": "..."
}
```

### GET /api/projects

列出服务器 `projects/` 目录下的所有项目。

**响应：**
```json
[
  { "name": "MyMod", "cbpFile": "D:\\...\\projects\\MyMod\\MyMod.cbp" }
]
```

### POST /api/projects

创建新项目。

**请求体：**
```json
{
  "mod": {
    "name": "MyMod",
    "id": "com.example.mymod",
    "version": "1.0.0",
    "description": "My first mod"
  }
}
```

**响应：**
```json
{ "name": "MyMod" }
```

### PUT /api/projects/{name}

保存项目蓝图。

**请求体：** Blueprint JSON

### DELETE /api/projects/{name}

删除项目及其所有文件。

### GET /api/projects/{name}/assets

列出项目的素材文件。

**响应：**
```json
[
  { "name": "sprite.png", "size": 12345, "uploaded": "2026-09-06T00:00:00Z" }
]
```

### POST /api/projects/{name}/assets/upload

上传精灵图文件。

**请求：** `multipart/form-data`，字段名 `file`

**支持格式：** .png, .jpg, .jpeg, .bmp

**响应：**
```json
{ "assetId": "sprite.png", "name": "sprite.png", "originalName": "my sprite.png" }
```

### DELETE /api/projects/{name}/assets/{file}

删除指定素材文件。

### GET /api/projects/{name}/assets/raw/{file}

获取素材原始文件（用于前端预览）。

---

## 数据模型

### Blueprint

```typescript
interface Blueprint {
  mod: {
    name: string;
    id: string;
    version: string;
    description: string;
  };
  items: ItemEntry[];
  recipes: RecipeEntry[];
  eventHandlers: string;        // 事件处理代码
  eventHandlersXml: string;     // Blockly 工作区 XML
  assets: AssetEntry[];
}

interface ItemEntry {
  id: string;
  fullName: string;
  description: string;
  category: string;
  spriteRef?: string;
  isAdvanced?: boolean;
  useAction?: string;
  limbUseAction?: string;
  container?: ContainerProps;
  tool?: ToolProps;
  wearable?: WearableProps;
  liquidContainer?: LiquidContainerProps;
  battery?: BatteryProps;
  light?: LightProps;
  bandage?: BandageProps;
  syringe?: SyringeProps;
}
```

### 构建产物

构建后在 `builds/{ModName}/` 目录生成：

```
MyMod/
├── MyMod.csproj           # .NET 4.7.2 项目文件
├── Plugin.cs              # BepInEx 插件入口
├── RegisterContent.cs     # 物品/配方/建筑/地块/液体注册
├── EventHandlers.cs       # Harmony 补丁（使用事件时）
├── Sprites/               # 精灵图资源
└── README.md              # 自动生成的文档
```
