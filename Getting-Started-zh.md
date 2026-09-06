# Getting Started

> **[English](Getting-Started-en)**

## 环境要求

1. **Casualties Unknown** �?Steam 安装
2. **CUCoreLib (CCL)** �?[安装指南](https://cucorelib.jimmyking.dev)
3. **.NET 9 运行�?* �?[下载](https://dotnet.microsoft.com/download/dotnet/9.0)
4. **CuBlocky** �?[下载 v0.1.3](https://github.com/mouse114514/CuBlocky/releases/download/v0.1.3/CuBlocky-v0.1.3.zip)

## 第一步：启动 CuBlocky

解压 zip，运�?`CuBlocky.Server.exe`。浏览器会自动打开 `http://localhost:5099`�?

## 第二步：创建新项�?

1. 点击欢迎页面�?**"新建项目"**
2. 输入项目名称（如 `MyFirstMod`�?
3. 填写模组元数据：
   - **模组名称�?* 显示名称
   - **模组 ID�?* 唯一标识符（�?`com.yourname.myfirstmod`�?
   - **版本号：** �?`1.0.0`
   - **描述�?* 模组说明
4. 点击 **"创建"**

## 第三步：添加物品

1. 在积木编辑器中，找到 **注册** 分类
2. 拖拽 **"注册物品"** 积木到工作区
3. 配置物品�?
   - **ID�?* 物品标识（如 `my_sword`�?
   - **名称�?* 显示名称
   - **分类�?* weapon、tool、medical �?
   - **重量�?* 物品重量
   - **价值：** 物品价�?

## 第四步：添加属�?

添加属性积木自定义物品�?

```
注册物品:
  ID: "my_sword"
  名称: "我的�?
  分类: weapon

设置工具属�?
  伤害: 25
  距离: 1.5
  冷却: 0.8
```

## 第五步：添加配方（可选）

```
配方:
  材料: 铁锭 ×3, 木头 ×1
  产出: my_sword ×1
  耐久: 1.0
  修理: false
```

## 第六步：构建

1. 点击工具栏的 **"构建"** 按钮（绿色播放图标）
2. 等待编译完成
3. 模组 DLL 生成�?`builds/MyFirstMod/` 目录

## 第七步：安装模组

1. 将生成的 DLL 复制到游戏的 BepInEx 插件目录�?
   ```
   Steam\steamapps\common\Casualties Unknown Demo\BepInEx\plugins\
   ```
2. 重启游戏
3. 模组生效�?

## 下一�?

- [积木参考](Blocks-zh) �?所有可用积�?
- [API 参考](API-zh) �?后端 API 端点
