---
title: 避开MapGIS桌面二次开发的三点坑
typora-root-url: 避开MapGIS桌面二次开发的三点坑
date: 2026-11-15 13:07:55
categories:
    - 开发工具
tags:
    - MapGIS
    - .NET Framework
    - Visual Studio
---

使用 MapGIS 做桌面二次开发时，项目能否启动，往往取决于目标框架、DLL 引用来源和进程位数这三项配置。它们没有配齐，问题可能在地图控件初始化、组件加载或授权检查时才暴露出来。

本文以配图中的 MapGIS 10、C# Windows Forms 项目和 x64 组件为例，整理三个容易踩坑的地方。

| 配置项          | 本文项目的设置                       | 操作入口              |
| --------------- | ------------------------------------ | --------------------- |
| 目标框架        | .NET Framework 4.0                   | 项目属性与 App.config |
| MapGIS 引用来源 | 优先 Object，缺少时再到 program 补充 | 引用管理器            |
| 目标平台        | x64，与 MapGIS 组件一致              | 配置管理器与项目属性  |

### 一、坑一：目标框架应当设为 .NET Framework 4.0

#### 1.先准备对应版本的开发依赖

本文项目需要以 **.NET Framework 4.0** 为目标框架。创建项目时选择 Windows Forms 的 .NET Framework 模板，再进入“项目属性 → 应用程序”，设置目标框架。

开发环境需要有 4.0 对应的参考程序集。参考程序集提供编译时需要的类型和接口定义，可通过配套 SDK、目标包，或微软发布的参考程序集包获得。

缺少对应开发依赖时，可以按下面的顺序处理。

1. 准备支持该目标框架的 Visual Studio，安装“.NET 桌面开发”相关组件。
2. 单独获取 .NET Framework 4.0 的开发依赖，或使用下面的 NuGet 参考程序集包。
3. 将项目的目标框架设为 `.NET Framework 4`，确认使用完整框架。
4. 还原依赖后重新生成，处理仍然缺失的引用。

微软提供的包名为 `Microsoft.NETFramework.ReferenceAssemblies.net40`。在 Visual Studio 的“工具 → NuGet 包管理器 → 程序包管理器控制台”中，选择当前项目后执行。

```powershell
Install-Package Microsoft.NETFramework.ReferenceAssemblies.net40 -Version 1.0.3
```

这里的 `1.0.3` 是参考程序集包的版本号，对应的目标框架仍是 .NET Framework 4.0。

单独下载并解压该包时，可以在 `build\.NETFramework\v4.0` 下看到参考程序集，配图展示的就是这一层目录。

![.NET Framework 4.0 参考程序集目录](../避开MapGIS桌面二次开发的三点坑/net-framework-4.0.png)

_图1：参考程序集包中 `build\.NETFramework\v4.0` 目录下的文件。_

使用 NuGet 安装包后，让包提供的构建配置参与引用解析。仅将下载的目录放到磁盘上，还需要配置项目才能使用它。

#### 2.项目文件与 App.config 要对应

项目根目录中的 `App.config`，启动配置如下。

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <startup>
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.0" />
  </startup>
</configuration>
```

已有配置文件时，将 `startup` 合并到现有的 `configuration` 节点中，保留应用自身的其他配置。

两个属性各有含义。

| 属性                               | 含义                                              |
| ---------------------------------- | ------------------------------------------------- |
| `version="v4.0"`                   | 指定 CLR 4 运行时，CLR 是执行 .NET 程序的运行环境 |
| `sku=".NETFramework,Version=v4.0"` | 声明应用面向 .NET Framework 4.0                   |

项目的编译目标由 `.csproj` 决定，`App.config` 负责启动配置，两处需要配套。仅凭 `version="v4.0"` 无法判断项目是否以 4.0 为目标，因为其他 .NET Framework 4.x 版本也使用 CLR 4。

构建后，`App.config` 通常会以“程序名.exe.config”的名称出现在输出目录中，与可执行文件放在一起。

#### 3.留意 Visual Studio 的支持范围

微软文档明确说明，Visual Studio 2022 起移除了 .NET Framework 4.0～4.5.1 的相关组件。需要在 IDE 中开发此类项目时，应使用 Visual Studio 2019 或更早的适用版本。

参考程序集包可以补充编译依赖，并支持命令行构建旧目标框架项目。Visual Studio IDE 的项目加载和设计器能力还受其版本支持范围约束。相关说明见文末的微软参考资料。

**当前项目采用的是这种方式通过 `Import` 导入“依赖”目录中的配置，使编译器找到 .NET Framework 4.0 的引用程序集。**

### 二、坑二：导入 MapGIS DLL 时优先选择 Object 目录

#### 1.先确定引用来源

添加 MapGIS 动态链接库，也就是 DLL 时，优先进入安装目录下的 **Object** 文件夹。Object 中缺少所需组件时，再到同一安装目录下的 **program** 文件夹补充。

配图中的安装路径为 `D:\Develop\GIS\MapGIS 10`，实际操作时替换为自己的安装目录。

```text
D:\Develop\GIS\MapGIS 10\
├─ Object\
│  ├─ MapGIS.GeoDataBase.dll
│  ├─ MapGIS.GeoMap.dll
│  ├─ MapGIS.GeoObjects.dll
│  └─ MapGIS.GISControl.dll
└─ program\
```

上面列出的是部分组件。具体引用哪些 DLL，应根据项目使用的控件和接口选择。

![MapGIS 安装目录下的 Object 组件目录](../避开MapGIS桌面二次开发的三点坑/mapgis-dll-path.png)

_图2：Object 目录中的 MapGIS DLL 及配套 XML 文档。_

本文涉及的踩坑场景是，**直接从 program 目录集中添加引用后，即使授权认证已经通过，程序仍可能出现“未授权”错误。** 遇到这种情况，应把 DLL 的引用路径纳入排查。

#### 2.按目录顺序添加引用

1. 在“解决方案资源管理器”中右键项目的“引用”，选择“添加引用”。
2. 在引用管理器中选择“浏览”，进入 MapGIS 安装目录下的 `Object`。
3. 添加项目需要的 MapGIS DLL，确认引用已经出现在列表中。
4. 编译时若提示缺少其他组件，先确认 `Object` 中是否存在对应文件。
5. 确认需要的组件在 `Object` 中缺失后，再到同一套安装的 `program` 中补充。

![Visual Studio 中添加的 MapGIS 组件引用](../避开MapGIS桌面二次开发的三点坑/dependencies-import.png)

_图3：Visual Studio 项目中添加的 MapGIS 组件引用。_

#### 3.通过引用属性确认路径

在 Visual Studio 中选中某个 MapGIS 引用，打开“属性”窗口，查看“路径”字段，确认它指向预期的安装目录。

以 `MapGIS.GeoMap.dll` 为例，本文目录下的引用路径应为下面这样。

```text
D:\Develop\GIS\MapGIS 10\Object\MapGIS.GeoMap.dll
```

引用列表主要显示程序集名称，查看“路径”才能确定文件来源。替换引用后，应确认属性中的路径也已更新。

### 三、坑三：VS 项目平台必须与 MapGIS DLL 一致

#### 1.x64 组件对应 x64 进程

MapGIS 桌面组件涉及本机 DLL 加载。使用 x64 版本时，运行程序的进程也需要是 x64；使用 x86 版本时，对应设置为 x86。

以配图中的 x64 环境为例，项目平台应明确设为 **x64**。

#### 2.在配置管理器中修改项目平台

1. 打开 Visual Studio 的“生成 → 配置管理器”。
2. 将“活动解决方案平台”设为 `x64`。
3. 查看下方项目列表，把实际启动项目所在行的“平台”也设为 `x64`。
4. 下拉框中没有 `x64` 时，选择“新建”，创建 x64 平台，并为项目建立对应配置。
5. 分别查看 `Debug` 和 `Release`，确保需要使用的配置均映射到 x64 项目平台。

![在 Visual Studio 配置管理器中设置 x64 项目平台](../避开MapGIS桌面二次开发的三点坑/x64bit-config.png)

_图4：配置管理器中的活动解决方案平台与项目平台均设为 x64。_

配置管理器同时存在解决方案平台和项目平台。解决方案显示为 x64 时，仍需看项目所在行，确认它没有继续映射到 `Any CPU`。

然后进入“项目属性 → 生成”，在对应配置中确认“目标平台”为 `x64`。

传统 C# 项目对应配置的属性组中，应能看到下面的目标平台设置。

```xml
<PlatformTarget>x64</PlatformTarget>
```

#### 3.查询 MapGIS 安装信息

启动 MapGIS 软件安装时所生成快捷方式目录中的 MapGIS 管理器，即可详细查看本机安装的 MapGIS 相关的全部安装信息。

![MapGIS 管理器中的产品版本与安装信息](../避开MapGIS桌面二次开发的三点坑/mapgis-manager.png)

_图5：MapGIS 管理器显示产品版本、64 位安装信息及安装路径。_

### 四、参考资料

- [.NET Framework 开发人员安装指南](https://learn.microsoft.com/en-us/dotnet/framework/install/guide-for-developers)
- [使用参考程序集包构建 .NET Framework 项目](https://learn.microsoft.com/en-us/dotnet/framework/migration-guide/reference-assemblies)
- [.NET Framework 4.0 参考程序集包](https://www.nuget.org/packages/Microsoft.NETFramework.ReferenceAssemblies.net40/1.0.3)
- [supportedRuntime 配置元素](https://learn.microsoft.com/en-us/dotnet/framework/configure-apps/file-schema/startup/supportedruntime-element)
- [配置 Visual Studio 项目的目标平台](https://learn.microsoft.com/en-us/visualstudio/ide/how-to-configure-projects-to-target-platforms?view=vs-2022)
