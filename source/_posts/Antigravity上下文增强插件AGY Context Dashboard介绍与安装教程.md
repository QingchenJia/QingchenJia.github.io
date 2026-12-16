---
title: Antigravity上下文增强插件AGY Context Dashboard介绍与安装教程
typora-root-url: Antigravity上下文增强插件AGY Context Dashboard介绍与安装教程
date: 2026-12-16 15:04:38
categories:
    - AI编程工具
tags:
    - Antigravity
    - AI编程工具
    - 数据可视化
---

在使用 Google Antigravity（简称 `agy`）进行长时间对话或复杂编码任务时，经常会遇到几个不太直观的问题：当前会话的上下文窗口已经占用了多少、哪些内容吃掉了大部分空间、提示词缓存是否命中、不同模型分组还剩多少真实额度，以及多轮对话累计消耗了多少 Token（模型处理文本的基本计费与计数单位）。

**[AGY Context Dashboard](https://github.com/wycocoyu/agy-context-dashboard)**（插件内显示为 **Antigravity Dashboard**）是一款面向 Antigravity 的开源上下文增强与统计仪表盘插件，基于 MIT 协议开源（从 `ATtacK030130/antigrative-dashboard` 分叉并独立演进）。它在输入框旁常驻一条极简胶囊控件，悬停即可展开各类图表详情，同时在侧边栏提供五视图统计面板，帮助用户直观掌握上下文构成、账户额度、Token 用量与生成速度。

![AGY Context Dashboard 总览：输入框旁的胶囊条与悬停展开的详情卡](<../Antigravity上下文增强插件AGY Context Dashboard介绍与安装教程/hero-zh.png>)

### 一、核心功能一览

#### 1.输入框旁常驻胶囊条与悬浮详情卡

插件会在 Antigravity 聊天输入框旁挂载紧凑的统计胶囊条，默认支持 `inline`、`footer`、`topbar` 三种显示位置；窗口变窄时会自动收缩为速度、缓存、额度环和上下文四个图标，避免遮挡宿主原有按钮。将鼠标悬停在对应指标上（或点击）即可展开四类详情卡：

![输入框旁常驻胶囊条与窄窗口四图标收缩布局](<../Antigravity上下文增强插件AGY Context Dashboard介绍与安装教程/responsive-zh.png>)

- **上下文窗口与 8 分类构成图**：展示最近一次请求开始时的上下文占用比例、历史压缩次数与压缩趋势折线图。支持钻取宿主的 8 分类上下文构成，可在 `Bar`（条形分布）、`List`（列表明细）和 `Map`（百格点阵）三种可视化形式间切换，并提供双 `20K` 配置预算监控，方便判断何时执行 `/compact` 压缩会话。

    ![上下文窗口占用比例与 8 分类构成详情卡](<../Antigravity上下文增强插件AGY Context Dashboard介绍与安装教程/context-zh.png>)

- **真实账户额度卡**：直接读取本机账户接口返回的数据（不靠字数估算），按模型组分别展示第一方 `Gemini`、单独 `Argon` 周额度以及共享 `3p`（显示为 `Claude`）的 5 小时/周剩余额度、重置倒计时与周期时间基准线。

    ![Gemini、Argon 与 Claude 分组额度剩余与重置倒计时](<../Antigravity上下文增强插件AGY Context Dashboard介绍与安装教程/quota-zh.png>)

- **Token 用量与缓存命中率卡**：胶囊条上显式展示总 Token 与缓存命中率（命中缓存可显著降低重复输入的延迟与开销），悬停可查看未缓存输入、缓存读取、输出、缓存写入明细及零缓存未命中波动情况。

    ![Token 用量明细与缓存命中率指标卡](<../Antigravity上下文增强插件AGY Context Dashboard介绍与安装教程/widget-zh.png>)

- **生成速度卡**：展示会话解码速率 TPS（Tokens Per Second，每秒生成的 Token 数）、端到端（E2E）速率、首字延迟 TTFT（Time To First Token，发出请求到收到首个字的时间）以及解码峰值。

    ![解码速率 TPS、E2E 速率、首字延迟与解码峰值](<../Antigravity上下文增强插件AGY Context Dashboard介绍与安装教程/speed-zh.png>)

#### 2.侧边栏五视图统计面板

除了输入框旁的轻量控件，插件还在侧边栏提供完整的统计仪表盘，包含五个核心视图：

| 视图名称 | 主要内容与图表形式 |
| --- | --- |
| 活动 | 每日与每周的 Token 用量活动概览、贡献热力图 |
| 按模型 | 按模型分组的用量柱状图、额度池汇总，以及包含缓存命中率列的明细表 |
| 请求日志 | 请求级别的耗时、Token 与缓存明细，便于定位单次异常消耗 |
| 会话 | 当前会话的 Token 消耗、缓存命中率、预估费用与会话审计信息 |
| 全局洞察 | 跨会话总览，集中展示 Credits 额度、累计消耗、预估费用、近 7 天柱状图与活跃热力图 |

![侧边栏会话视图：当前会话 Token 消耗、缓存命中率与预估费用](<../Antigravity上下文增强插件AGY Context Dashboard介绍与安装教程/panel-session-zh.png>)

![侧边栏全局洞察视图：Credits 额度、累计消耗、7 天柱状图与活跃热力图](<../Antigravity上下文增强插件AGY Context Dashboard介绍与安装教程/panel-insights-zh.png>)

侧边栏支持经典标签页切换，也支持在外观设置中切换为可折叠手风琴滚动布局，方便同时展开多个视图进行对照。

#### 3.多代理支持、界面汉化与本地隐私边界

- **子代理与多代理统计**：在使用子代理（Subagent）或 Swarm 协作时，Token 与缓存统计支持按当前代理与下级子代理分别汇总；速度与上下文对应当前选中的代理，账户额度则统一显示账号共享余额。
- **多语言与一键宿主汉化**：插件界面支持简体中文、繁体中文、English 等多语言切换并跨重启保留。侧边栏顶部的 `汉` 按钮提供基于本地调试通道（CDP）的无侵入实时汉化，默认不修改宿主 `resources/app.asar`，关闭即还原。如需连带汉化系统原生右键菜单，仓库另提供可选的手动命令 `host-menu-patch`。
- **纯本地运行**：插件仅通过本机回环地址（`127.0.0.1`）与客户端通信，本地仅保存白名单数值统计摘要，不上传对话正文、邮箱或账号凭据。
- **可选实验性账号切换**：设置页内包含默认关闭的「账号管理（本地手动切换 · 实验功能版）」模块，用于在单机上手动隔离个人与工作账号。该功能需用户主动阅读并确认遵守 Google 服务条款与 Antigravity 附加服务条款后才可开启，日常仅看统计图表保持关闭即可。

### 二、平台支持与安装前准备

插件覆盖 Antigravity 桌面 App、独立 IDE 和 CLI 三种使用形态，不同形态的环境要求如下：

| 运行形态 | 支持平台与版本范围 | 环境依赖 |
| --- | --- | --- |
| Antigravity 桌面 App | Windows / Linux / macOS，兼容 `2.21.1`、`2.22.0` 及 `2.33.0+`–`2.38.0` | Python 3.10+（无需额外 pip 或 npm 依赖） |
| Antigravity 独立 IDE | Windows（`2.5.5` / `2.6.0` 已验证）、macOS（`2.8+` / `2.9+` 支持自动发现） | 通过 VSIX 扩展包安装，暂不支持 VS Code / JetBrains 等其他编辑器 |
| Antigravity CLI 状态栏 | Windows / Linux / macOS（适配官方 `statusLine` 接口） | Node.js 20+、Python 3.10+ |

开始安装前，请先确认系统已安装对应版本的 Python（在终端执行 `python --version` 或 `python3 --version` 检查）。如果准备通过命令行克隆仓库，还需提前安装 Git。

### 三、安装步骤

#### 1.方式一：一句话让Antigravity自动安装（推荐）

如果已经能正常打开 Antigravity，最省事的方法是直接把下面这段提示词发给 Antigravity，由它自动识别当前宿主形态并执行安装：

```text
帮我安装并启用这个 Antigravity 插件（源码或解压目录请放在 ~/.gemini/config/plugins 之外的独立目录）：https://github.com/wycocoyu/agy-context-dashboard
```

如果希望对每一步操作进行人工确认或校验安装包的 SHA-256 哈希，可以参考仓库内的 [docs/AGENT_INSTALL.md](https://github.com/wycocoyu/agy-context-dashboard/blob/dev/docs/AGENT_INSTALL.md) 使用分步提示词。

#### 2.方式二：桌面App命令行手动安装

以 Windows PowerShell 为例，先将仓库克隆到一个**独立目录**（例如 `D:\Tools\` 或 `~/src/`），**切勿直接放入 `~/.gemini/config/plugins/` 目录内**，否则容易触发同名插件冲突。也可以前往仓库的 [Releases 页面](https://github.com/wycocoyu/agy-context-dashboard/releases/latest) 下载最新的 `antigrative-dashboard-<version>.zip` 解压后进入目录。

1. 克隆仓库并进入项目目录：

    ```powershell
    git clone https://github.com/wycocoyu/agy-context-dashboard.git
    cd agy-context-dashboard
    ```

    如果是从 Release ZIP 解压，解压后的文件夹名通常为 `antigrative-dashboard`，进入对应目录即可。

2. 执行安装命令（推荐带上 `--with-launcher` 参数）：

    ```powershell
    python manage.py install --with-launcher
    ```

    - Windows PowerShell 中也可以直接运行 `./install.ps1`。
    - Linux / macOS 请将 `python` 替换为 `python3`，或运行 `sh install.sh`（均无需 `sudo`）。
    - 插件运行时会被部署到 `~/.gemini/config/plugins/antigravity-pulse`，不会覆盖或修改宿主应用归档 `resources/app.asar`。

3. **完全退出并重启 Antigravity 桌面 App**：首次安装或更新后，必须彻底结束主进程再重新打开，插件控件才会正常挂载。

关于 **Antigravity 桌面 App 2.33.0+ 的调试端口说明**：从 2.33.0 起，宿主默认关闭本地渲染调试端口，通过普通快捷方式启动或应用内更新后重启可能会丢失启动参数。安装时加上 `--with-launcher` 会在本机生成调试启动器，并默认开启自动以调试模式重开（`autoRelaunchDebug`，可在侧边栏随时关闭）：

- **Windows**：`%LOCALAPPDATA%\AntigravityPulse\Launch Antigravity (Debug).cmd`
- **macOS**：`~/Applications/Antigravity (Debug).app`（可拖入程序坞方便启动）
- **Linux**：`~/.local/share/applications/antigravity-pulse-debug.desktop`

也可以随时在源码目录执行 `python manage.py launch --relaunch`（Linux/macOS 用 `python3`），或在侧边栏面板中点击「一键以调试模式重开」。

#### 3.方式三：独立IDE与CLI安装

- **独立 IDE**：前往 [最新 Release](https://github.com/wycocoyu/agy-context-dashboard/releases/latest) 下载 `antigrative-dashboard-ide-<version>.vsix`，在 IDE 的扩展页面选择「从 VSIX 安装」。完全退出 IDE 后，附加 `--remote-debugging-port=0 --remote-debugging-address=127.0.0.1` 参数启动即可。
- **Antigravity CLI 状态栏**：确保已安装 Node.js 20+，在源码目录中先预览效果，再执行安装命令（Linux/macOS 将 `python` 换为 `python3`）：

    ```powershell
    node cli/statusline.mjs --preview --language zh-CN
    python manage.py install-cli
    ```

### 四、日常使用与管理命令

安装完成并重启 Antigravity 后，可以通过两种入口打开常驻统计面板：

1. 在 Antigravity 主设置侧边栏中直接点击 **`agy 仪表盘`**。
2. 展开右侧辅助栏，点击 **＋ → Extensions → Antigravity Dashboard**。

首次使用时默认界面语言为英文，可点击输入框旁上下文指标展开卡片底部的语言下拉框，或在侧边栏偏好设置中切换为「简体中文」；点击侧边栏顶部的 `汉` 按钮即可按需开启或关闭宿主界面实时汉化。

后续在源码目录中可以通过 `manage.py` 统一管理插件生命周期（Linux / macOS 将 `python` 替换为 `python3`）：

| 操作 | 命令 | 说明 |
| --- | --- | --- |
| 安装或更新 | `python manage.py install` | 部署或更新插件运行时，保留已有配置与历史统计；附加 `--panel-only` 可仅安装侧边栏 |
| 临时停用 / 启用 | `python manage.py disable` / `enable` | 下次轮询时隐藏或恢复控件，无需重启客户端 |
| 状态与故障诊断 | `python manage.py status` | 查看安装状态、启用状态、`debugPortAvailable` 与冲突提示 |
| 调试模式重启 | `python manage.py launch --relaunch` | 以带调试端口的方式重新启动 Antigravity 桌面 App |
| 卸载插件 | `python manage.py uninstall` | 移除插件及本插件生成的启动器，保留历史统计与备份（Windows 也可运行 `./uninstall.ps1`） |

如果需要检查插件更新，可以直接点击上下文详情卡右下角的「检查更新」，插件会校验官方发布包与 SHA-256 指纹后再执行更新。

### 五、常见问题排查

- **安装后输入框旁没有出现控件怎么办？**
  先确认已经彻底退出 Antigravity 主进程并重新启动，然后在源码目录运行 `python manage.py status` 查看 `debugPortAvailable` 和 `debugPortHint`。如果提示 `missing-debug-port`，请使用前面生成的调试启动器重开，或运行 `python manage.py launch --relaunch`。需要进一步定位时，可查看日志文件 `~/.gemini/antigravity/sidecar_data/antigravity-pulse/panel/logs/sidecar.log`（对外反馈日志前请先脱敏）。
- **升级 Antigravity 后插件会失效吗？**
  插件位于用户插件目录 `~/.gemini/config/plugins/antigravity-pulse`，客户端升级不会将其删除；在 2.33.0+ 版本中保持 `autoRelaunchDebug` 开启即可自动恢复调试挂载。注意不要用旧版本备份直接覆盖新版 App。
- **为什么新建对话时看不到 `tok/s` 速度指标？**
  这是刻意设计的防误导逻辑。新对话尚未产生请求样本时不会显示速率，避免沿用上一段对话的旧数据，完成首次响应后就会正常出现。
- **为什么 Gemini、Argon 和 Claude 显示的剩余额度不同？**
  服务端原本就按模型分组独立计额，分别返回第一方 `Gemini`、单独 `Argon` 周额度以及共享 `3p`（界面显示为 `Claude`），在额度详情卡中可以切换查看各组余额与重置倒计时。

### 六、参考资料

- [AGY Context Dashboard GitHub 仓库](https://github.com/wycocoyu/agy-context-dashboard)
- [AGY Context Dashboard 中文说明文档](https://github.com/wycocoyu/agy-context-dashboard/blob/dev/README.zh-CN.md)
- [最新版本下载（Releases）](https://github.com/wycocoyu/agy-context-dashboard/releases/latest)
- [完整特性与截图说明（FEATURES.md）](https://github.com/wycocoyu/agy-context-dashboard/blob/dev/docs/FEATURES.md)
- [上下文窗口与 8 分类说明（CONTEXT_LIMITS.md）](https://github.com/wycocoyu/agy-context-dashboard/blob/dev/docs/CONTEXT_LIMITS.md)
- [平台兼容性与验证范围（COMPATIBILITY.md）](https://github.com/wycocoyu/agy-context-dashboard/blob/dev/COMPATIBILITY.md)
