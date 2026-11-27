---
title: MapGIS桌面端程序二次开发环境配置的踩坑点
typora-root-url: MapGIS桌面端程序二次开发环境配置的踩坑点
date: 2026-11-15 13:07:55
categories:
    - 开发工具
tags:
    - MapGIS
    - .NET Framework
    - Visual Studio
---

使用 MapGIS 做桌面二次开发时，项目能否正常编译和启动，往往取决于目标框架和进程位数这两项基础配置。它们没有配齐，问题可能在编译构建、地图控件初始化或组件加载时才暴露出来。

本文以配图中的 MapGIS 10、C# Windows Forms 项目和 x64 组件为例，整理两个容易踩坑的地方。

| 配置项   | 本文项目的设置          | 操作入口              |
| -------- | ----------------------- | --------------------- |
| 目标框架 | .NET Framework 4.0      | 项目属性与 App.config |
| 目标平台 | x64，与 MapGIS 组件一致 | 配置管理器与项目属性  |

### 一、坑一：目标框架应当设为 .NET Framework 4.0

本文项目需要以 **.NET Framework 4.0** 为目标框架。创建项目时选择 Windows Forms 的 .NET Framework 模板，再进入“项目属性 → 应用程序”设置目标框架。如果当前开发环境中没有 4.0 目标框架选项，可按所使用的 Visual Studio 版本选择下面两种方案之一。

#### 1.方案一：直接安装 Visual Studio 2010

如果环境允许，可以直接安装 **Visual Studio 2010**。安装 Visual Studio 2010 时会一并安装 `.NET Framework 4.0` 多目标包，安装完成后即可在目标框架中直接选择 `.NET Framework 4`，无需额外配置。

#### 2.方案二：高版本 Visual Studio 手动配置 4.0 引用程序集

如果使用的是高于 Visual Studio 2010 的版本，一般电脑已经安装了 `.NET Framework 4.x` 版本，Visual Studio 选择目标框架时并不需要安装 4.0 运行库，只需要补充 **4.0 引用程序集（Reference Assemblies / 目标包）** 即可。引用程序集用于向编译器提供对应版本框架的类型与接口定义。

由于新版 Visual Studio 安装程序已移除 4.0 目标包，最通用的解决方法是通过微软官方的 NuGet 包手动配置引用程序集，具体步骤如下：

1. **下载微软官方 4.0 引用程序集包（约 1 分钟）**：打开浏览器访问 [NuGet 官网](https://www.nuget.org/)，搜索 `Microsoft.NETFramework.ReferenceAssemblies.net40`，进入详情页后点击右侧的 **Download package** 下载 `.nupkg` 文件。
    - **验证**：本地下载文件夹中出现扩展名为 `.nupkg` 的压缩包文件。
2. **解压提取 `v4.0` 文件夹（约 1 分钟）**：将下载的文件后缀名从 `.nupkg` 改为 `.zip` 并解压，依次打开解压后的 `build`、`.NETFramework` 文件夹，找到里面的 `v4.0` 文件夹。
    - **验证**：打开该 `v4.0` 文件夹，可以看到里面包含大量 `.dll` 和 `.xml` 文件（如 `mscorlib.dll`、`System.dll`）。
3. **复制到系统引用程序集目录（需要管理员权限）**：将整个 `v4.0` 文件夹复制到系统目录 `C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\` 下（如果系统提示需要管理员权限，点击“继续”）。
    - **验证**：目标路径下出现 `v4.0` 文件夹，且与同级的 `v4.7.2` 或 `v4.8` 等文件夹并列。
4. **重启 Visual Studio 并切换框架**：完全关闭并重新打开 Visual Studio。右键点击项目选择“属性”，在“应用程序”选项卡的“目标框架”下拉列表中选择 `.NET Framework 4`。
    - **验证**：项目属性中成功选中 `.NET Framework 4`，且重新生成解决方案时不再提示缺少目标包或要求升级框架。

配图展示的是解压后 `build\.NETFramework\v4.0` 目录中的引用程序集文件。

![.NET Framework 4.0 参考程序集目录](../MapGIS桌面端程序二次开发环境配置的踩坑点/net-framework-4.0.png)

_图1：参考程序集包中 `build\.NETFramework\v4.0` 目录下的文件。_

#### 3.项目文件与 App.config 要对应

项目根目录中的 `App.config`，启动配置如下。

```xml
<?xml version="1.0"?>
<configuration>
  <startup useLegacyV2RuntimeActivationPolicy="true">
    <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.0"/>
  </startup>
</configuration>
```

### 二、坑二：VS 项目平台必须与 MapGIS DLL 一致

#### 1.x64 组件对应 x64 进程

MapGIS 桌面组件涉及本机 DLL 加载。使用 x64 版本时，运行程序的进程也需要是 x64；使用 x86 版本时，对应设置为 x86。

以配图中的 x64 环境为例，项目平台应明确设为 **x64**。

#### 2.在配置管理器中修改项目平台

1. 打开 Visual Studio 的“生成 → 配置管理器”。
2. 将“活动解决方案平台”设为 `x64`。
3. 查看下方项目列表，把实际启动项目所在行的“平台”也设为 `x64`。
4. 下拉框中没有 `x64` 时，选择“新建”，创建 x64 平台，并为项目建立对应配置。
5. 分别查看 `Debug` 和 `Release`，确保需要使用的配置均映射到 x64 项目平台。

![在 Visual Studio 配置管理器中设置 x64 项目平台](../MapGIS桌面端程序二次开发环境配置的踩坑点/x64bit-config.png)

_图2：配置管理器中的活动解决方案平台与项目平台均设为 x64。_

#### 3.查询 MapGIS 安装信息

启动 MapGIS 软件安装时所生成快捷方式目录中的 MapGIS 管理器，即可详细查看本机安装的 MapGIS 相关的全部安装信息。

![MapGIS 管理器中的产品版本与安装信息](../MapGIS桌面端程序二次开发环境配置的踩坑点/mapgis-manager.png)

_图3：MapGIS 管理器显示产品版本、64 位安装信息及安装路径。_

### 三、参考资料

- [.NET Framework 开发人员安装指南](https://learn.microsoft.com/en-us/dotnet/framework/install/guide-for-developers)
- [使用参考程序集包构建 .NET Framework 项目](https://learn.microsoft.com/en-us/dotnet/framework/migration-guide/reference-assemblies)
- [.NET Framework 4.0 参考程序集包](https://www.nuget.org/packages/Microsoft.NETFramework.ReferenceAssemblies.net40/1.0.3)
- [supportedRuntime 配置元素](https://learn.microsoft.com/en-us/dotnet/framework/configure-apps/file-schema/startup/supportedruntime-element)
- [配置 Visual Studio 项目的目标平台](https://learn.microsoft.com/en-us/visualstudio/ide/how-to-configure-projects-to-target-platforms?view=vs-2022)
