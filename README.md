<a id="top"></a>

<div align="center">

<h1>QingchenJia Blog</h1>

<p><strong>探索有所得，落笔有所用</strong></p>

<p>基于 Hexo 与 Redefine 构建的个人技术博客，记录开发实践、工具使用与服务部署经验。</p>

<p>
  <a href="https://github.com/QingchenJia/QingchenJia.github.io/actions/workflows/pages.yml"><img alt="Pages Deploy" src="https://img.shields.io/github/actions/workflow/status/QingchenJia/QingchenJia.github.io/pages.yml?branch=master&style=flat-square&label=Pages&labelColor=24292F&logo=githubactions&logoColor=white"></a>
  <a href="https://hexo.io/"><img alt="Hexo 8.1.2" src="https://img.shields.io/badge/Hexo-8.1.2-0E83CD?style=flat-square&labelColor=24292F&logo=hexo&logoColor=white"></a>
  <a href="https://github.com/EvanNotFound/hexo-theme-redefine"><img alt="Redefine 2.9.0" src="https://img.shields.io/badge/Redefine-2.9.0-A31F34?style=flat-square&labelColor=24292F"></a>
  <a href="https://nodejs.org/"><img alt="Node.js 20" src="https://img.shields.io/badge/Node.js-20.x-339933?style=flat-square&labelColor=24292F&logo=nodedotjs&logoColor=white"></a>
  <a href="https://qingchenjia.github.io/"><img alt="GitHub Pages" src="https://img.shields.io/badge/Hosted-GitHub_Pages-4C566A?style=flat-square&labelColor=24292F&logo=github&logoColor=white"></a>
</p>

<p>
  <a href="https://qingchenjia.github.io/"><strong>在线访问 ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="#项目特性">项目特性</a>
  &nbsp;·&nbsp;
  <a href="#技术栈">技术栈</a>
  &nbsp;·&nbsp;
  <a href="#目录结构">目录结构</a>
  &nbsp;·&nbsp;
  <a href="#快速开始">快速开始</a>
  &nbsp;·&nbsp;
  <a href="#写作指南">写作指南</a>
  &nbsp;·&nbsp;
  <a href="#配置说明">配置说明</a>
  &nbsp;·&nbsp;
  <a href="#部署说明">部署说明</a>
</p>

</div>

---

## 项目简介

本仓库维护 [QingchenJia Blog](https://qingchenjia.github.io/) 的文章源码、站点资源、Hexo 配置以及自动化发布流程。内容以实践教程为主，持续沉淀开发经验、工具配置与环境搭建方案。

> **文章分类**
>
> `开发工具` · `前端开发` · `后端开发` · `数据服务` · `服务部署` · `网络应用` · `系统维护` · `机器学习` · `学术写作` · `效率工具` · `博客建设`

## 项目特性

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>静态站点生成</strong><br />
      由 Hexo 8 驱动，构建产物为纯静态文件，加载迅速且易于托管。
    </td>
    <td width="50%" valign="top">
      <strong>响应式主题体验</strong><br />
      采用 Redefine 2，支持亮色 / 暗色切换、移动端适配与单页无刷新跳转。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>沉浸式阅读细节</strong><br />
      内置文章目录、代码块行号与一键复制、图片懒加载、阅读时长及版权声明。
    </td>
    <td width="50%" valign="top">
      <strong>清晰的内容导航</strong><br />
      提供首页分页、分类聚合页与标签聚合页，文章按日期生成永久链接。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>站点增强组件</strong><br />
      集成访问量统计、运行时间展示、社交入口以及固定 APlayer 音乐播放器。
    </td>
    <td width="50%" valign="top">
      <strong>文章与资源共置</strong><br />
      开启 <code>post_asset_folder</code>，文章配图与对应 Markdown 同名目录就近管理。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>自动化构建发布</strong><br />
      推送至 <code>master</code> 后，由 GitHub Actions 自动构建并发布至 GitHub Pages。
    </td>
    <td width="50%" valign="top">
      <strong>持续依赖维护</strong><br />
      配置 Dependabot 每日检查 npm 依赖更新，保持构建链路稳定。
    </td>
  </tr>
</table>

## 技术栈

| 类别 | 方案 | 说明 |
| :--- | :--- | :--- |
| 静态站点生成器 | [Hexo 8.1.2](https://hexo.io/) | 解析 Markdown 文章并生成静态页面 |
| 博客主题 | [hexo-theme-redefine 2.9.0](https://github.com/EvanNotFound/hexo-theme-redefine) | 页面视觉样式、布局与交互体验 |
| 内容格式 | Markdown / YAML Front Matter | 编写正文及文章元数据 |
| 代码高亮 | highlight.js | 服务端生成带行号的代码块 |
| 数学公式 | `hexo-filter-mathjax` | 构建时渲染 LaTeX 公式块 |
| 自动化部署 | GitHub Actions / GitHub Pages | 自动安装依赖、构建并托管线上站点 |
| 依赖管理 | npm / Dependabot | 锁文件复现环境并每日检查依赖更新 |

## 目录结构

```text
QingchenJia.github.io/
├─ .github/
│  ├─ workflows/
│  │  └─ pages.yml              # Pages 工作流：Node.js 20 构建并部署 public/
│  └─ dependabot.yml            # npm 依赖的每日更新检查
├─ scaffolds/                   # `hexo new` 使用的内容脚手架
│  ├─ draft.md                  # 草稿模板
│  ├─ page.md                   # 独立页面模板
│  └─ post.md                   # 文章模板（预置分类、标签与 Typora 资源根路径）
├─ scripts/                     # Hexo 启动时自动载入的站点级扩展脚本
│  └─ vue-codeblock-alias.js    # 将 Markdown 的 vue 代码块映射为 html 以正确高亮
├─ source/                      # Hexo 内容源目录
│  ├─ _posts/                   # 文章 Markdown 文件与同名资源目录
│  │  ├─ <文章标题>.md           # 文章正文与 Front Matter
│  │  └─ <文章标题>/             # 可选的文章专属图片与附件目录
│  ├─ assets/                   # 跨文章复用的站点公共资源
│  │  ├─ images/                # 头像、亮色与暗色首页背景图
│  │  └─ music/                 # APlayer 使用的音频及 LRC 歌词
│  ├─ categories/index.md       # 分类聚合页入口
│  └─ tags/index.md             # 标签聚合页入口
├─ themes/
│  └─ .gitkeep                  # 目录占位（Redefine 通过 npm 安装至 node_modules）
├─ _config.yml                  # Hexo 核心配置：URL、文章规则、渲染、主题与部署目标
├─ _config.redefine.yml         # Redefine 配置：外观、导航、文章、页脚、播放器等
├─ deploy.ps1                   # Windows 快捷脚本：清理、构建并启动本地预览
├─ package.json                 # npm 命令、Hexo 版本及插件依赖
├─ package-lock.json            # 依赖锁文件，保证安装结果可复现
├─ .gitignore                   # 忽略依赖、缓存、日志和静态构建产物
└─ README.md                    # 项目说明文档
```

<details>
<summary>查看运行期自动生成目录（不纳入版本控制）</summary>

<br />

| 路径 | 说明 | 维护方式 |
| :--- | :--- | :--- |
| `node_modules/` | npm 安装的 Hexo、主题和插件 | 通过 `npm install` 或 `npm ci` 重建 |
| `public/` | Hexo 生成的静态站点，也是 Pages 上传目录 | 通过 `npm run build` 重建 |
| `db.json` | Hexo 内容数据库缓存 | 通过 `npm run clean` 清理后重建 |
| `.deploy_git/` | `hexo deploy` 使用的临时部署仓库 | 由部署插件自动维护 |

</details>

## 快速开始

### 环境要求

- [Node.js](https://nodejs.org/) `20.x`（与线上构建环境保持一致）
- `npm`（随 Node.js 一同安装）
- `Git`

### 本地运行

```bash
# 1. 克隆仓库
git clone https://github.com/QingchenJia/QingchenJia.github.io.git
cd QingchenJia.github.io

# 2. 按锁文件安装依赖
npm ci

# 3. 启动本地预览
npm run server
```

启动后在浏览器打开 <http://localhost:4000/> 即可预览。修改文章或配置时，Hexo Server 会自动重新生成页面；若缓存导致页面异常，先执行 `npm run clean` 再重新运行。

### 常用命令

| 命令 | 作用 |
| :--- | :--- |
| `npm run server` | 启动本地开发服务器，默认监听 `4000` 端口 |
| `npm run build` | 生成静态站点到 `public/` |
| `npm run clean` | 清理 `public/` 和 `db.json` 等生成缓存 |
| `npm run deploy` | 使用 `hexo-deployer-git` 发布到 `_config.yml` 指定的仓库 |
| `npx hexo new "文章标题"` | 按 `scaffolds/post.md` 模板创建新文章 |
| `npx hexo new page "页面名称"` | 创建独立页面 |

> [!TIP]
> Windows 环境下可直接运行 `./deploy.ps1`，脚本会依次执行清理缓存、构建站点并启动本地预览服务器（仅用于本地预览，不会触发远程部署）。

## 写作指南

### 1. 新建文章

```bash
npx hexo new "文章标题"
```

新文章会生成在 `source/_posts/文章标题.md`。请补全标题、当前时间、单一分类与 1–3 个相关标签：

```yaml
---
title: 文章标题
typora-root-url: 文章标题
date: 2026-07-18 12:00:00
categories:
    - 开发工具
tags:
    - Hexo
    - GitHub Pages
---
```

### 2. 管理文章资源

站点已开启 `post_asset_folder`，文章专属图片与附件请放在同名资源目录中：

```text
source/_posts/文章标题.md
source/_posts/文章标题/
└─ example.png
```

在 Markdown 正文中使用相对路径引用：

```markdown
![示例图片](文章标题/example.png)
```

跨页面复用的头像与首页背景存放在 `source/assets/images/`，APlayer 音频与歌词存放在 `source/assets/music/`。

> [!IMPORTANT]
> 请勿直接修改 `public/` 目录中的文件，该目录在每次构建时都会被完整覆盖重新生成。

### 3. 提交前检查

```bash
npm run clean && npm run build
```

确认无 Hexo 渲染报错后，建议配合 `npm run server` 抽查排版、图片路径、代码高亮以及分类/标签聚合页效果。

## 配置说明

| 配置文件 | 职责范围 | 核心配置项 |
| :--- | :--- | :--- |
| [`_config.yml`](./_config.yml) | Hexo 站点核心规则 | 站点地址 `https://qingchenjia.github.io/`、时区 `Asia/Shanghai`、永久链接 `:year/:month/:day/:title/`、首页每页 10 篇倒序展示、开启资源目录与 highlight.js 行号高亮、`redefine` 主题与 Git 部署目标 |
| [`_config.redefine.yml`](./_config.redefine.yml) | Redefine 主题外观与交互 | 站点名称/作者/头像与社交链接、亮色与暗色首页背景及动态副标题、导航栏与侧边栏、文章目录与代码块样式、图片懒加载与 CC BY-NC-SA 版权声明、访问与运行时间统计、固定 APlayer 播放器 |

> [!NOTE]
> - **数学公式**：由 `hexo-filter-mathjax` 在构建阶段渲染，无需浏览器加载额外脚本。需要公式的文章请在 Front Matter 中添加 `mathjax: true`，正文使用独占行的 `$$` 包围公式块；单美元符号 `$` 识别默认关闭。
> - **可选能力**：搜索、评论、RSS、Mermaid 与 CDN 当前处于关闭状态；如需启用，请先按配置文件注释安装对应依赖，再修改开关。

## 部署说明

### GitHub Pages 自动部署（推荐）

推送至 `master` 分支后，[`.github/workflows/pages.yml`](./.github/workflows/pages.yml) 会自动触发构建与发布流水线：

```mermaid
flowchart LR
    A["推送 master"] --> B["检出源码"]
    B --> C["Node.js 20 & npm ci"]
    C --> D["Hexo 构建 public/"]
    D --> E["上传 Pages 制品"]
    E --> F["发布 GitHub Pages"]
```

> [!IMPORTANT]
> 首次启用或迁移仓库时，请在 GitHub 仓库的 **Settings → Pages → Build and deployment** 中将 Source 设为 **GitHub Actions**；部署进度与日志可在仓库的 **Actions** 页面查看。

<details>
<summary>展开查看 Hexo Git 手动部署方式</summary>

<br />

项目同时保留了 `hexo-deployer-git` 配置，可将静态产物直接推送到 `_config.yml` 中指定的目标仓库：

```bash
npm run clean
npm run build
npm run deploy
```

该方式要求本机 Git 凭据具备目标仓库写入权限。日常维护建议只固定使用一种发布链路，避免自动部署与手动部署相互覆盖。

</details>

## 参与维护

如发现文章勘误、失效链接或构建异常，欢迎通过 Issue 反馈。提交代码或文章改动时请遵循以下约定：

1. 直接在 `master` 主分支上编辑、提交和推送，操作前先检查工作区并同步远程变更；除非明确要求，不另建分支或拉取请求。
2. 单次提交聚焦于一个主题，提交说明采用 `type(scope): 简明中文描述` 格式（例如 `docs(zotero): 添加Zotero PDF翻译插件安装与配置教程`）。
3. 提交前执行 `npm run build`，确保无 Hexo 渲染错误。
4. 不提交 `public/`、`db.json`、`node_modules/` 等构建产物与缓存文件。

> [!NOTE]
> 本项目的协作与写作细则统一维护在根目录的 [`AGENTS.md`](./AGENTS.md) 中，包含写作前查阅已有文章、读取本机当前时间、单一分类、1–3 个标签及主分支操作规范。

## 致谢与版权

- **开源致谢**：感谢 [Hexo](https://hexo.io/)、[Redefine](https://github.com/EvanNotFound/hexo-theme-redefine)、[GitHub Pages](https://pages.github.com/)、[GitHub Actions](https://github.com/features/actions) 以及所有相关插件的维护者与贡献者。
- **版权说明**：主题与第三方依赖遵循各自的开源许可证；博客文章页面默认展示 **CC BY-NC-SA** 版权声明。本仓库当前未单独提供源码级 `LICENSE` 文件，未经许可请勿将仓库内容整体用于商业用途。

---

<div align="center">
  <sub><a href="#top">返回顶部 ↑</a></sub>
</div>
