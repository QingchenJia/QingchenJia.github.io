---
title: 如何高效利用Skill提升Agent能力
typora-root-url: 如何高效利用Skill提升Agent能力
date: 2026-11-28 14:23:02
categories:
    - AI编程工具
tags:
    - Skill
    - Antigravity
    - AI编程工具
---

### 一、Skill是什么，以及它的工作原理

使用 AI Agent 处理复杂任务时，单靠临时对话往往需要反复交代背景、规范和步骤。**Skill**（技能）是一种遵循 [Agent Skills 开放标准](https://agentskills.io/home) 的模块化能力包，可以理解为给 Agent 准备的“岗位操作手册”。安装合适的 Skill 后，通用 Agent 就能按既定流程稳定完成特定领域任务，如文献分析、代码审查或文档生成。

一个标准的 Skill 是一个独立文件夹，核心入口是 `SKILL.md`，还可以按需附带 `scripts/`（可执行脚本）、`references/`（参考文档）和 `resources/`（模板或素材）等子目录。其中 `SKILL.md` 由顶部的 YAML 元数据（`name` 和 `description`）与下方的 Markdown 操作说明组成：

![SKILL.md 文件结构示意](../如何高效利用Skill提升Agent能力/skill-md-anatomy.jpg)

_图 1：`SKILL.md` 的基本构成，顶部声明名称与触发描述，正文给出具体执行指南（图片来源：Anthropic Engineering）。_

Skill 之所以比把所有提示词塞进系统指令更高效，核心在于**渐进式披露（Progressive Disclosure）**机制——即按需分层加载上下文，避免无用信息挤占大模型的上下文窗口：

| 加载阶段 | 读取内容 | 上下文开销 | 核心作用 |
| -------- | -------- | ---------- | -------- |
| 1. 发现（Discovery） | 所有可用 Skill 的 `name` 与 `description` | 极低（每个约数十至百余 Token） | 让 Agent 知道“有哪些技能、何时该调用” |
| 2. 激活（Activation） | 目标 Skill 的完整 `SKILL.md` 正文 | 中等（仅在匹配任务时读取） | 获取分步流程、检查清单与约束规范 |
| 3. 执行（Execution） | `scripts/` 脚本、`references/` 参考文档等附件 | 按需动态加载 | 执行确定性脚本或查阅细则，无需提前全量读入 |

当用户提出需求时，Agent 会先对照元数据列表判断是否命中某个 Skill；确认相关后才读取该 Skill 的 `SKILL.md`，并在执行到具体步骤时进一步读取关联文件或运行脚本。

![Skills 在上下文窗口中的按需触发流程](../如何高效利用Skill提升Agent能力/context-trigger.jpg)

_图 2：Skill 在上下文窗口中的渐进加载过程，仅在任务匹配时逐步读入 `SKILL.md` 与关联文档（图片来源：Anthropic Engineering）。_

### 二、全局Skill与项目级Skill的辨析

在日常使用中，Skill 按作用范围通常分为**全局 Skill（Global）**和**项目级 Skill（Workspace / Project）**两类。两者的核心差异如下：

| 对比维度 | 全局 Skill（Global） | 项目级 Skill（Workspace） |
| -------- | -------------------- | ------------------------- |
| 作用范围 | 对本机所有工作区与对话生效 | 仅对当前项目（及子目录）生效 |
| 配置与复用 | 一次安装，跨项目随时调用 | 随项目独立配置，换项目不自动携带 |
| 团队协作 | 存放在个人用户目录，不便同步给协作者 | 可提交至 Git 仓库，团队成员拉取即用 |
| 上下文干扰 | 数量过多时元数据累积，易增加误触发风险 | 仅在当前项目加载，隔离性强、上下文干净 |
| 覆盖优先级 | 较低（同名时被项目级覆盖） | 较高（同名时优先于全局 Skill） |

#### 1.全局 Skill 的优缺点与适用场景

- **优点**：配置一次即可在任意项目中复用，无需在每个文件夹重复拷贝，维护个人通用工作流非常省心。
- **缺点**：所有项目都会加载其元数据；如果把低频、强绑定特定业务的 Skill 全塞进全局，不仅消耗基础 Token，还容易出现相似描述互相抢触发的问题。
- **适用场景**：个人高频使用的通用能力，如日常写作润色、代码审查、会话交接、文献检索与笔记整理等。

#### 2.项目级 Skill 的优缺点与适用场景

- **优点**：边界清晰、互不干扰；能随代码仓库一起做版本控制，便于团队统一规范，也适合用同名 Skill 覆盖全局默认行为。
- **缺点**：跨项目使用时需要单独复制或配置，不适合作为个人通用工具箱。
- **适用场景**：强依赖当前项目结构的流程，如特定框架部署脚本、内部接口规范、专属报告或演示文稿模板等。

### 三、Windows端Antigravity桌面版安装Skill指南

Google Antigravity 桌面版（Antigravity App）原生支持 Agent Skills 标准，同样采用“全局 + 项目级”双层目录发现机制，并支持自然语言自动触发与 `/<skill-name>` 斜杠命令手动调用。

![Google Antigravity Skills 架构与目录概览](../如何高效利用Skill提升Agent能力/antigravity-skills-overview.png)

_图 3：Google Antigravity 的 Skill 目录结构、渐进加载流程与全局/项目级路径概览（图片来源：Google Antigravity 官方文档）。_

#### 1.区分两类 Skill 的存放目录

在 Windows 系统中，安装全局 Skill 还是项目级 Skill，关键在于把 Skill 文件夹放到对应的根目录（请将 `<用户名>` 替换为当前 Windows 用户名，`<项目根目录>` 替换为实际工作区路径）：

| 安装类型 | Windows 完整存放路径 | 对应文档简写 | 说明 |
| -------- | -------------------- | ------------ | ---- |
| 全局 Skill | `C:\Users\<用户名>\.gemini\config\skills\<skill-name>\` | `~/.gemini/config/skills/` | 对本机所有工作区生效 |
| 项目级 Skill | `<项目根目录>\.agents\skills\<skill-name>\` | `.agents/skills/` | 仅对当前项目生效，兼容旧别名 `.agent\skills\` |

> 注：如果同时使用独立版或较早版本的 Antigravity IDE，部分环境也会兼容读取 `C:\Users\<用户名>\.gemini\antigravity\skills\`；在 Antigravity 桌面版中优先统一使用 `~/.gemini/config/skills/`。此外，项目级目录支持从当前工作目录向上遍历至 Git 仓库根目录。

#### 2.安装全局 Skill

假设已从 GitHub 下载好一个名为 `paper-review` 的 Skill 文件夹（其内部直接包含 `SKILL.md`），在 PowerShell 中执行以下命令将其安装为全局 Skill：

```powershell
# 1. 创建全局 Skill 根目录（若已存在则跳过）
$globalSkills = "$env:USERPROFILE\.gemini\config\skills"
New-Item -ItemType Directory -Force -Path $globalSkills | Out-Null

# 2. 将下载好的完整 Skill 文件夹复制到全局目录（请替换为实际源路径）
Copy-Item -Recurse -Force "D:\Downloads\paper-review" "$globalSkills\paper-review"
```

安装完成后，应确保入口文件路径为 `C:\Users\<用户名>\.gemini\config\skills\paper-review\SKILL.md`，不要在中间多套一层同名目录。

#### 3.安装项目级 Skill

假设当前项目位于 `D:\Projects\ReportDeck`，希望仅在该项目中启用 `ppt-master` 技能，在 PowerShell 中执行：

```powershell
# 1. 在项目根目录创建 .agents\skills 目录
$projectSkills = "D:\Projects\ReportDeck\.agents\skills"
New-Item -ItemType Directory -Force -Path $projectSkills | Out-Null

# 2. 复制目标 Skill 文件夹到项目级目录（请替换为实际源路径）
Copy-Item -Recurse -Force "D:\Downloads\ppt-master" "$projectSkills\ppt-master"
```

完成后，入口文件应位于 `D:\Projects\ReportDeck\.agents\skills\ppt-master\SKILL.md`。如果该项目使用 Git 协作，可直接将 `.agents/skills/` 纳入版本控制，团队成员无需再次手动配置。

#### 4.验证 Skill 是否生效

1. 打开 Antigravity 桌面版，在左侧边栏进入 **Skills & Customizations**，确认新安装的 Skill 已出现在可用列表中。
2. 新建或切回对应工作区的对话，直接用自然语言描述任务测试自动触发，或在输入框键入 `/<skill-name>`（例如 `/ppt-master`）显式调用。
3. 若未识别到新技能，重点排查三点：文件名是否严格为 `SKILL.md`、顶部的 YAML Front Matter 是否包含有效的 `description`、目录是否多套了一层。

### 四、高效使用Skill的实践建议

1. **按“核心主业放全局，专项任务放项目”分层管理**：以科研工作者为例，文献检索与精读、实验数据绘图规范、学术英语润色、LaTeX 排版检查这类每天都会跨课题用到的科研 Skill，适合直接安装到**全局目录**；而制作组会或答辩幻灯片的 PPT Skill（如 `ppt-master`）、某个特定期刊的投稿格式模板，则更适合放在对应的汇报或投稿文件夹作为**项目级 Skill**，用完即走，不污染日常科研对话的上下文。
2. **控制全局 Skill 数量，定期清理低频技能**：全局目录建议只保留高频刚需的核心 Skill。功能重叠的两个 Skill 同时留在全局时，容易导致 Agent 选错流程；遇到同类技能，优先保留更贴合个人习惯的一个，或将特化版本下沉到项目级。
3. **善用项目级覆盖机制**：当全局 Skill 的通用流程无法满足某个特殊项目要求时，不必修改全局版本，只需在当前项目的 `.agents/skills/` 下放置同名 Skill，利用“项目级优先于全局”的规则实现局部定制。
4. **把复杂逻辑沉淀为脚本和独立参考文档**：自建或改造 Skill 时，保持 `SKILL.md` 简洁清晰，把大段模板、规范细则放进 `references/`，把重复执行的命令封装进 `scripts/`，充分发挥渐进式披露的优势，既省 Token 又提升执行稳定性。
5. **搭配项目级 `AGENTS.md` 明确仓库级约束**：除了安装和使用各类通用 Skill，还可以在项目根目录自定义编写 `AGENTS.md`（规则文件），专门指导 Agent 如何在当前项目工作——例如项目目录结构、写作或编码规范、构建验证命令和 Git 提交习惯。两者配合使用时，`AGENTS.md` 负责常驻的底层协作准则，Skill 负责按需触发的专项操作流程，分工清晰且更易维护。

### 五、参考资料

- [Agent Skills 开放标准官网](https://agentskills.io/home)
- [Anthropic Engineering：Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [Google Antigravity 官方文档：Agent Skills](https://antigravity.google/docs/skills)
