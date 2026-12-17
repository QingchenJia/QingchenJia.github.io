---
title: Antigravity协同Codex编排插件codex-bridge安装与使用教程
typora-root-url: Antigravity协同Codex编排插件codex-bridge安装与使用教程
date: 2026-12-17 22:58:08
categories:
    - AI编程工具
tags:
    - Antigravity
    - Codex
    - AI编程工具
---

在日常的 AI 辅助编程与文档处理工作中，不同底层模型往往各有长板：Google Antigravity 搭载的 Gemini 模型在自然语言沟通、上下文统筹、多模态视觉理解与任务拆解上表现自然顺畅；而 OpenAI 的 Codex CLI（背后由 GPT 系列模型驱动）则在复杂代码实现、跨文件审查、深度排障以及内置图像生成等执行环节具备很强优势。

如果让 Antigravity 担任“总控大脑与交互前台”，负责理解用户意图、拆分阶段目标、把控验收标准，同时把硬核实现、深度审查或专项模型能力交由本机的 Codex 执行，就能把两类模型的优势结合起来。开源项目 **[Codex App Bridge（codex-bridge）](https://github.com/JLA97/codex-bridge)** 正是用来打通这一编排链路的核心桥梁。

### 一、codex-bridge 项目简介与核心架构

`codex-bridge`（项目全称 **Codex App Bridge**）是一个面向 Google Antigravity 与 OpenAI Codex App Server 的开源桥接插件（MIT 协议开源，无任何外部 npm 依赖）。它的核心作用是让 Antigravity 能够有状态地调用本机已登录的 Codex，实现跨模型协同、独立代码审查、二次故障诊断与多轮长任务编排。

#### 1. 基本通信架构

插件底层通过标准的 **MCP（Model Context Protocol，模型上下文协议）** 与 **JSON-RPC 2.0** 协议串联两端，整体链路如下：

```text
Antigravity ←─ MCP ─→ Codex App Bridge ←─ JSON-RPC 2.0 ─→ codex app-server --stdio
```

- **Antigravity 侧**：以普通 MCP 工具的形式调用 `codex-bridge_app-server` 暴露的各类操作（查询会话、发起回合、轮询进度、响应审批等）。
- **桥接服务侧**：使用 Node.js 在本地运行长驻进程，通过标准输入输出（stdio）与 `codex app-server --stdio` 交换 JSON-RPC 2.0 消息，并在内存中维护活跃回合与交互式审批状态机。
- **Codex 侧**：复用本机 Codex CLI 的认证凭据、工作区沙箱策略以及历史会话存储，真正负责具体指令或工具的执行。

#### 2. 插件内置的四类核心组件

安装启用 `codex-bridge` 后，插件不仅提供底层的 MCP 接口，还自带了一整套开箱即用的协作规则与编排能力：

| 组件目录 / 文件 | 名称与类型 | 核心作用 |
| --- | --- | --- |
| `mcp_config.json` 与 `server/` | `codex-bridge_app-server`（MCP 服务） | 提供 10 个 `codex_*` 工具，负责进程通信、会话读写与状态维护 |
| `skills/codex-collab/SKILL.md` | `codex-collab`（Skill 技能） | 定义多 Agent 协同规范，包括无锁读会话、防锚定原则、增量复查与降噪回传 |
| `agents/codex-delegate.md` | `codex-delegate`（子代理） | 在独立子会话上下文中代跑多轮审批或并发长任务，避免主对话上下文膨胀 |
| `rules/AGENTS.md` | 协作触发规则 | 当主对话出现非平凡代码改动审查、顽固 Bug 卡壳或重大架构决策时，主动提示引入 Codex |

#### 3. 关键设计特性

- **无锁读取与分叉桌面端会话**：读取 `Codex.app` 历史会话时直接读取持久化数据库与滚动日志，不会抢占或锁死桌面端窗口；需要基于已有上下文继续尝试新方案时，通过 `fork` 模式分叉新线程即可。
- **防超时后台轮询机制**：Antigravity 的单次 MCP 工具调用通常有 180 秒超时上限。桥接层默认每次阻塞等待最多 120 秒（可通过环境变量 `CODEX_BRIDGE_DEFAULT_WAIT_TIMEOUT_MS` 调低），未完成时先返回精简的 `running_in_background` 进度摘要，避免一次性输出过多日志撑爆上下文，待任务结束或遇到审批再回传完整结果。
- **细粒度沙箱与审批隔离**：支持将 Codex 限制在只读检查（`read-only`）或工作区可写（`workspace-write`）沙箱中运行，还可单独控制网络开关（`networkAccess`）与额外可写目录（`writableRoots`），并把敏感命令执行、文件写入或人工确认弹窗转发给用户审批。
- **配套反向桥梁**：如果平时主战场在 Codex，想反过来在 Codex 中调用本机 Antigravity，作者还提供了反向姐妹项目 **[Antigravity Bridge](https://github.com/JLA97/antigravity-bridge)**，两者可按需单装或同时配置实现双向协同。

### 二、环境准备与安装配置

#### 1. 安装前置条件

开始安装前，请先确保本机已准备好以下环境：

| 依赖项 | 版本 / 状态要求 | 检查命令 |
| --- | --- | --- |
| Node.js | `20+`（桥接服务运行时） | `node -v` |
| Codex CLI | `0.170+`（提供 `codex app-server` 接口） | `codex --version` |
| Codex 账号登录 | 已完成 ChatGPT 账号或 API Key 登录 | `codex login status` |
| Antigravity | 已安装 Antigravity 桌面版或 `agy` CLI | `agy plugin list` |

> 关于操作系统兼容性的说明：项目参考文档中提供的 POSIX 启动包装脚本（`scripts/codex-bridge-mcp`）以及 macOS Computer Use（`cua_repl`）面向 macOS / Unix 环境；不过 Antigravity 插件清单 `mcp_config.json` 直接通过 `node ${PLUGIN_ROOT}/server/index.mjs --mcp` 启动服务，且 `server/app-server-client.mjs` 已内置 Windows（`win32`）路径解析与 `codex.exe` / `codex.cmd` 适配。因此 **Windows 下的 Antigravity 同样可以直接安装并运行核心编排能力**（仅 macOS 专属的桌面 GUI Computer Use 不可用）。

若尚未登录 Codex，先在终端运行以下命令完成认证：

```powershell
codex login
```

#### 2. 安装 `codex-bridge` 插件

##### 方式一：通过 `agy` CLI 直接安装（推荐）

在终端中执行以下命令从 GitHub 拉取安装，并检查插件列表确认处于启用状态：

```bash
agy plugin install https://github.com/JLA97/codex-bridge
agy plugin list
```

如果你已经打开了 Antigravity，也可以直接把下面这段官方安装提示词发给它，让 Agent 自动检查环境并完成安装：

```text
请在 Antigravity 里安装 Codex App Bridge，让 Antigravity 能调用本机的 Codex。
先检查 Node.js 20+、Antigravity CLI（agy）和 Codex CLI 0.170+。
用下面的命令安装并确认 codex-bridge 已启用。已安装时跳过第一条。

agy plugin install https://github.com/JLA97/codex-bridge
agy plugin list
```

##### 方式二：克隆源码到本地目录安装

如果网络访问 GitHub 仓库不稳定，或希望先审阅、修改插件源码后再加载，可以先将仓库克隆到本地，再指定本地路径安装：

```powershell
git clone https://github.com/JLA97/codex-bridge.git
agy plugin install .\codex-bridge
agy plugin list
```

仓库根目录也提供了离线单元测试和插件校验命令，可在提交或改动后运行核验：

```bash
node --test scripts/self-test.mjs
agy plugin validate --strict .
```

##### 方式三：接入其他 MCP 客户端（可选）

除了 Antigravity，其他支持 stdio 协议的 MCP 宿主（如 Claude Code、Cursor 等）也可复用该桥接服务。在对应客户端的 MCP 配置中指向仓库内的启动器，并根据宿主超时上限调整 `CODEX_BRIDGE_DEFAULT_WAIT_TIMEOUT_MS`（例如宿主限制 60 秒超时时设为 `45000` 毫秒）：

```json
{
  "mcpServers": {
    "codex-bridge": {
      "command": "/bin/sh",
      "args": ["/absolute/path/to/codex-bridge/scripts/codex-bridge-mcp", "--mcp"],
      "env": {
        "CODEX_BRIDGE_DEFAULT_WAIT_TIMEOUT_MS": "45000"
      }
    }
  }
}
```

#### 3. 安装后验证

安装并确认 `codex-bridge` 已启用后，**新开一个 Antigravity 对话**，发送一条测试指令验证链路是否打通：

```text
检查本机 Codex App Server 就绪状态，并读取当前项目最近一次 Codex 会话做到哪一步了，先不要修改任何文件。
```

如果 Antigravity 顺利调用 `codex_capabilities` 或 `codex_thread_list` 并返回了本机 Codex 状态与历史线程摘要，说明桥接配置已经生效。

### 三、核心工具与日常使用方式

#### 1. 常用 MCP 工具速查

`codex-bridge_app-server` 共向 Antigravity 暴露了 10 个核心工具，平时在对话中无需手动记忆参数，了解各自职责即可：

| 工具名称 | 核心用途 |
| --- | --- |
| `codex_capabilities` | 检查 `codex app-server` 版本、登录状态、已加载 Skill、MCP 连接器与桌面端分区 |
| `codex_thread_list` | 按项目目录、关键词或分区浏览 `Codex.app` 历史会话（无会话锁） |
| `codex_thread_read` | 无锁读取指定会话的对话轮次、命令记录、文件改动和上下文压缩标记 |
| `codex_turn_send` | 发起新会话（`new`）、分叉桌面端会话（`fork`）或继续空闲会话（`resume`） |
| `codex_turn_status` | 轮询处于 `running_in_background` 状态的后台长任务直到完成或等待审批 |
| `codex_pending_approvals` | 查看当前挂起的命令执行、文件修改、用户输入或 MCP 授权请求 |
| `codex_approval_respond` | 返回明确的审批决策（`accept`、`acceptForSession`、`decline`、`cancel`） |
| `codex_turn_interrupt` | 主动中断正在运行的 Codex 回合并释放线程订阅（仅取消 MCP 等待不会停止 Codex） |
| `codex_review_start` | 调用 Codex 原生代码审查器（`review/start`）审查未提交改动、分支差异或指定提交 |
| `codex_thread_organize` | 重命名会话、调整 `Codex.app` 侧边栏分组或归档已完成的旧会话 |

#### 2. 日常编排的三种常见用法

1. **自然触发或显式唤醒 `codex-collab`**：在对话中提及“让 Codex 审查一下改动”“用 `codex-collab` 帮我分析这个报错”，或者直接输入 `/codex-collab` 显式激活协作技能；当满足内置规则中的审查、疑难排障或架构权衡条件时，Antigravity 也会主动询问是否需要调用 Codex。
2. **用 `codex-delegate` 隔离长任务与审批流**：遇到需要多轮交互、频繁授权或主会话需要同时推进其他独立工作时，Antigravity 会派发 `codex-delegate` 子代理在后台对接 Codex，主窗口只接收精炼的结果汇报，保持主对话上下文干净。
3. **合理选择会话模式与沙箱权限**：
   - **代码审查 / 只读排查**：使用 `codex_review_start` 或 `sandbox: "read-only"`、`approvalHandling: "decline"`，确保 Codex 只看代码不动文件；若诊断脚本需要访问远端接口，再额外开启 `networkAccess: true`。
   - **承接桌面端进行到一半的任务**：使用 `mode: "fork"` 从 `Codex.app` 原会话分叉，既继承原有项目上下文，又不会影响原窗口。
   - **授权落地编码**：明确授权后切换为 `sandbox: "workspace-write"`，需要人工兜底危险命令时保持 `approvalHandling: "defer"`。

### 四、实战案例：Antigravity 指挥 Codex 重构 Word 文档配图

理论之外，我们来看一个非常贴近科研与日常办公的真实编排案例：**借助 Antigravity 协调 Codex 内置的 GPT 生图能力，对 Word 学术综述文档中的配图进行重构**。

#### 1. 场景痛点与模型分工设计

一份学术综述 Word 文档（`双时相SAR影像变化检测技术综述.docx`）里已经包含完整正文、原生 OMML 数学公式、三线表和几十条参考文献，但其中内嵌的 2 张流程与分类配图视觉效果粗糙，希望重绘为 **Nature / IEEE 风格的 2D 扁平化矢量插图**。

这个任务单靠某一个模型很容易顾此失彼，因此采用“Antigravity（Gemini 模型）统筹 + Codex（GPT 生图与执行）生成”的分工方案：

- **Antigravity（总控与质检）**：直接解析用户的 Word 文档需求，将复杂流程拆解为“Codex 生图 → 图像质检 → 更新 Word 文档并验证”三步清单；负责向 Codex 传递结构化的风格与文字约束、跟踪后台运行时间、对生成图像做逐框视觉验收与后处理（提纯白底、写入 300 DPI 元数据），并用原位替换的方式更新 `.docx`，确保公式、表格和文献编号完整无损。
- **Codex（专项执行）**：接收 Antigravity 编排好的具体提示词与布局约束，调用内置 GPT 生图模型完成高质量重绘。

#### 2. 实际编排执行过程

1. **引用文档与 `codex-collab` 下达结构化要求**

   在 Antigravity 对话中直接 `@` 目标 Word 文档，并显式调用 `codex-collab`，向模型提出保留原图核心逻辑、架构布局和文字信息的要求，细化图形线条（极简 2D 扁平化、统一圆角矩形、利落正交实线/虚线箭头、纯白背景）等规范。Antigravity 随即拆解出 3 步任务清单，开始通过 `codex-bridge` 向 Codex 派发生成任务。

2. **后台进度监控与人工介入“止损”**

   由于涉及多张包含大量中英文专业术语的复杂学术插图，Codex 内置生图模型单次生成耗时约 6–7 分钟，且在完成目标配图后又继续陷入了额外的细节复查轮次，导致任务持续运行超过半小时仍未主动返回。

   此时用户在对话中追问进度：

   > 检查一下任务进行的进度，已经半小时没有新反馈了

   Antigravity 核查状态后，发现两张目标配图其实已经高质量生成完毕，卡住的只是冗余复查轮次。于是 Antigravity **主动中止了多余的等待轮次**，直接接手后续阶段——这正是双模型编排的核心价值之一：即便执行端陷入过度自检或局部死循环，作为总控层的 Antigravity 也能结合用户反馈及时 `interrupt` 并接管收尾。

3. **视觉质检、后处理与 Word 原位替换**

   接管结果后，Antigravity（Gemini 模型）发挥多模态视觉理解与脚本处理优势，完成了三项收尾动作：
   - **逐框视觉质检**：核对两张重绘图的整体版式与专业术语（如 `PCANet / CWNN / DDNet / WBANet`、`SwinSUNet / CAMixer / DAM-Net / ChangeMamba`、`SAM-CD / Segment Any Change / SSLChange` 等中英文标签与章节编号），确认无乱码、错字、截断重叠或多余 3D 阴影。
   - **印刷级图像后处理**：对图像执行纯白底色提纯（`#FFFFFF`），统一收敛语义配色（蓝灰 `#4A6B82`、青绿 `#5B9A8B`、暖橙高亮 `#E07A5F`、深灰文字线条 `#333333`），并写入 `300 DPI` 分辨率元数据，输出 `fig1_pipeline_gpt.png`（1496 × 1001 px，嵌入尺寸 15.60 × 10.44 cm）与 `fig2_taxonomy_gpt.png`（1536 × 923 px，嵌入尺寸 15.80 × 9.49 cm）。
   - **安全原位替换 `.docx`**：不重新导出整篇文档，而是采用原位替换方式仅更新内嵌的 2 张配图及对应宽高比，完整保留正文排版、8 处原生 OMML 公式、3 张三线表和 44 条参考文献。

![在 Antigravity 中通过 codex-collab 指挥 Codex 完成 Word 配图重构的完整协作记录](../Antigravity协同Codex编排插件codex-bridge安装与使用教程/word-figure-refactor-demo.png)

_图 1：在 Antigravity 中调用 `codex-collab` 指挥 Codex 完成 Word 综述配图重构、进度止损与原位替换的完整协作过程。_

### 五、使用建议与注意事项

1. **按特长划分边界，避免“事无巨细全抛给 Codex”**：沟通对齐、需求拆解、文件清单检查、视觉验收与轻量局部修改由 Antigravity 直接完成效率更高；把真正需要强编码推理、独立 Review 或 Codex 专属能力的子任务交给 Codex，才能避免桥接通信带来的额外等待与上下文开销。
2. **明确写清约束，防止二次传递失真**：调用 Codex 时尽量给出工作区绝对路径、清晰目标、硬性约束和期望输出格式；如无必要改动文件，默认要求其处于 `read-only` 沙箱，把改动决定权留在自己与主 Agent 手中。
3. **长任务善用状态查询与主动中断**：遇到生图、大型测试或深层分析等耗时较长的任务时，如果发现进度长时间停滞，随时在对话中让 Antigravity 检查状态或调用 `codex_turn_interrupt` 中断冗余轮次，避免白白消耗时间与额度。
4. **定期归档清理历史会话**：多轮编排会产生较多临时 Codex 线程，任务收尾后可以让 Antigravity 顺手调用 `codex_thread_organize` 归档，保持 `Codex.app` 侧边栏整洁。

### 六、参考资料

- [GitHub 仓库：JLA97/codex-bridge（Codex App Bridge）](https://github.com/JLA97/codex-bridge)
- [codex-bridge 中文说明文档（README.zh-CN.md）](https://github.com/JLA97/codex-bridge/blob/main/README.zh-CN.md)
- [codex-bridge 配置与 MCP 工具参考（docs/reference.md）](https://github.com/JLA97/codex-bridge/blob/main/docs/reference.md)
- [姐妹项目：JLA97/antigravity-bridge（Codex 反向调用 Antigravity）](https://github.com/JLA97/antigravity-bridge)
- [Google Antigravity 官方文档：Plugins](https://antigravity.google/docs/plugins)
