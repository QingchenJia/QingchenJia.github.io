---
title: RustDesk自搭建中转服务器教程
typora-root-url: RustDesk自搭建中转服务器教程
date: 2026-12-09 14:04:35
categories:
    - 服务部署
tags:
    - RustDesk
    - 远程控制
    - Linux
---

RustDesk 是一款开源的跨平台远程桌面软件，支持 Windows、macOS、Linux、Android 和 iOS 等系统。默认情况下，客户端会连接官方提供的公共服务器；在跨运营商访问或使用高峰期，公共节点容易出现延迟偏高、画面卡顿或连接不稳定的情况。如果手头有一台带公网 IP 的 Linux 云服务器，可以自行搭建 RustDesk 中转服务，既能独享服务器带宽，也能通过强制密钥校验保障连接安全。

RustDesk 开源服务端（`rustdesk-server`）由两个核心程序组成：

| 组件   | 角色定位            | 主要职责                                                   |
| ------ | ------------------- | ---------------------------------------------------------- |
| `hbbs` | ID / 信令服务器     | 负责设备 ID 注册、在线心跳维护、NAT 穿透打洞与建立握手连接 |
| `hbbr` | 中继 / 中转服务器   | 当两端无法 P2P 直连时，负责加密转发远程桌面画面与控制流量  |

### 一、部署前准备与端口规划

在开始部署之前，建议先准备好以下环境：

- 一台拥有公网 IP 的 Linux 服务器（CentOS、Ubuntu、Debian 等常见发行版均可），建议至少 1 核 1G 内存；
- 服务器已安装并可正常登录宝塔面板；
- 在云厂商控制台的**安全组**以及服务器内部的**系统防火墙**中，按需放行以下端口：

| 端口    | 协议 | 所属服务 | 用途说明                     | 是否必需 |
| ------- | ---- | -------- | ---------------------------- | -------- |
| `21115` | TCP  | `hbbs`   | NAT 类型测试                 | 必需     |
| `21116` | TCP  | `hbbs`   | TCP 打洞与连接服务           | 必需     |
| `21116` | UDP  | `hbbs`   | 设备 ID 注册与心跳保活服务   | 必需     |
| `21117` | TCP  | `hbbr`   | 流量中继（中转）服务         | 必需     |
| `21118` | TCP  | `hbbs`   | 网页客户端（WebSocket）支持  | 可选     |
| `21119` | TCP  | `hbbr`   | 网页客户端（WebSocket）支持  | 可选     |

> 提示：如果不需要使用 RustDesk 网页客户端，仅放行 `21115-21117/TCP` 和 `21116/UDP` 即可；为了减少排查成本，也可以按上表一次性放行 `21115-21119/TCP` 与 `21116/UDP`。

### 二、强制密钥校验参数 `-k _` 说明

自建公网中转服务如果不做鉴权，一旦服务器 IP 和端口被扫描到，任何人都可能把你的服务器填进自己的 RustDesk 客户端里免费“蹭网”，消耗你的服务器带宽和流量。

要开启强制密钥校验，核心启动参数是 **`-k _`**（注意 `-k` 后面有一个**半角空格**和一个**下划线**）。强烈建议 **`hbbs` 和 `hbbr` 两个服务都加上 `-k _`**，而不要只加在其中一个上：

- **`hbbs -k _`（ID / 信令服务器）**：强制客户端在注册 ID 和建立握手时校验密钥，防止陌生人蹭你的信令服务。
- **`hbbr -k _`（中继 / 中转服务器）**：强制客户端走流量中转时校验密钥，防止别人绕过 `hbbs`、直接在客户端把你的服务器填作中继服务器来蹭带宽。

首次启动 `hbbs` 时，程序会在当前工作目录下自动生成一对 Ed25519 密钥文件：

- `id_ed25519`：服务端私钥，仅保留在服务器上，切勿泄露；
- `id_ed25519.pub`：服务端公钥，后续需要复制到所有 RustDesk 客户端的 `Key` 配置项中。

为了让 `hbbr` 能够读取到同一套密钥文件并完成校验，部署时应确保 `hbbs` 和 `hbbr` 的**运行目录完全一致**。

### 三、通过宝塔面板部署服务端

通过宝塔面板的“文件管理 + 进程守护管理器”可以可视化完成部署，操作直观且自带进程崩溃自动重启与开机自启能力。

#### 1.下载并上传服务端文件

1. 打开 [rustdesk-server GitHub Releases](https://github.com/rustdesk/rustdesk-server/releases)，根据服务器 CPU 架构下载对应的 Linux 压缩包（常见 x86_64 服务器选择 `rustdesk-server-linux-amd64.zip`，ARM 服务器选择 `rustdesk-server-linux-arm64v8.zip`）。

![RustDesk Server Releases 下载页面](../RustDesk自搭建中转服务器教程/rustdesk-server-releases.png)

_图 1：在 `rustdesk/rustdesk-server` 的 Releases 页面下载 Linux 对应架构的压缩包（来源：参考教程）。_

2. 在本地解压压缩包，得到 `hbbs` 和 `hbbr` 两个二进制可执行文件。
3. 登录宝塔面板，进入左侧“文件”管理，新建一个用于存放服务端的目录（例如 `/www/wwwroot/RustDesk/`，也可以沿用其他自定义路径），将 `hbbs` 和 `hbbr` 上传到该目录中，并确认两个文件的权限为 `755`（具备可执行权限）。

![宝塔面板上传 hbbs 和 hbbr 文件](../RustDesk自搭建中转服务器教程/bt-upload-hbbs-hbbr.png)

_图 2：将解压后的 `hbbs` 与 `hbbr` 上传至宝塔指定目录，并确认权限为 `755`（来源：参考教程；截图示例目录名为 `RuseDesk`，实际建目录建议规范命名为 `RustDesk`）。_

#### 2.安装进程守护管理器

1. 在宝塔面板左侧进入“软件商店”，在顶部搜索栏输入 `进程守护管理器`。
2. 找到官方提供的免费插件“进程守护管理器”（基于 Supervisor 开发），点击右侧“安装”。

![宝塔软件商店安装进程守护管理器](../RustDesk自搭建中转服务器教程/bt-supervisor-install.png)

_图 3：在宝塔软件商店搜索并安装免费的“进程守护管理器”（来源：参考教程）。_

#### 3.添加 `hbbs` 与 `hbbr` 守护进程

打开已安装的“进程守护管理器”，点击“添加守护进程”，分别创建 `hbbs` 和 `hbbr` 两个守护任务。

以下配置以运行目录 `/www/wwwroot/RustDesk/` 为例（如果你的上传路径不同，请将命令中的路径替换为你的实际绝对路径）：

| 配置项   | `hbbs` 守护进程配置                  | `hbbr` 守护进程配置                  |
| -------- | ------------------------------------ | ------------------------------------ |
| 名称     | `RustDesk_hbbs`（仅支持英文）        | `RustDesk_hbbr`（仅支持英文）        |
| 启动用户 | `root`                               | `root`                               |
| 运行目录 | `/www/wwwroot/RustDesk/`             | `/www/wwwroot/RustDesk/`             |
| 启动命令 | `/www/wwwroot/RustDesk/hbbs -k _`    | `/www/wwwroot/RustDesk/hbbr -k _`    |
| 进程数量 | `1`                                  | `1`                                  |

> 注意：下方参考截图中启动命令未附加 `-k _`，实际填写时请务必在 `hbbs` 和 `hbbr` 的启动命令末尾都加上 `-k _`，确保信令服务与中转服务同时强制校验密钥。

1. 先添加 `hbbs` 守护进程，填好上述信息后点击“确定”：

![添加 hbbs 守护进程配置界面](../RustDesk自搭建中转服务器教程/bt-supervisor-add-hbbs.png)

_图 4：在进程守护管理器中添加 `hbbs` 任务（来源：参考教程；实际配置请在启动命令末尾加上 `-k _`，即 `/www/wwwroot/RustDesk/hbbs -k _`）。_

2. 再点击“添加守护进程”，按同样方式添加 `hbbr` 任务并点击“确定”：

![添加 hbbr 守护进程配置界面](../RustDesk自搭建中转服务器教程/bt-supervisor-add-hbbr.png)

_图 5：在进程守护管理器中添加 `hbbr` 任务（来源：参考教程；实际配置同样请在启动命令末尾加上 `-k _`，即 `/www/wwwroot/RustDesk/hbbr -k _`）。_

3. 返回守护进程列表，确认两个任务的状态均显示为 `已启动` / `RUNNING`。此时回到服务端运行目录刷新文件列表，即可看到自动生成的 `id_ed25519` 和 `id_ed25519.pub` 等文件。

![进程守护管理器中 hbbs 和 hbbr 均为运行中状态](../RustDesk自搭建中转服务器教程/bt-supervisor-running.png)

_图 6：两个守护进程均处于 `RUNNING` 状态，说明服务端已成功在后台运行（来源：参考教程）。_

### 四、开放防火墙与安全组端口

服务端运行起来后，必须放行相关端口，客户端才能正常连接。

#### 1.系统防火墙放行

- **CentOS / Rocky Linux / AlmaLinux（`firewalld`）**：

```bash
firewall-cmd --zone=public --add-port=21115/tcp --permanent
firewall-cmd --zone=public --add-port=21116/tcp --permanent
firewall-cmd --zone=public --add-port=21117/tcp --permanent
firewall-cmd --zone=public --add-port=21118/tcp --permanent
firewall-cmd --zone=public --add-port=21119/tcp --permanent
firewall-cmd --zone=public --add-port=21116/udp --permanent
firewall-cmd --reload
```

也可以用端口区间简写为：

```bash
firewall-cmd --zone=public --add-port=21115-21119/tcp --permanent
firewall-cmd --zone=public --add-port=21116/udp --permanent
firewall-cmd --reload
```

放行后，使用 `--query-port` 验证各端口是否均返回 `yes`：

```bash
firewall-cmd --query-port=21115/tcp
firewall-cmd --query-port=21116/tcp
firewall-cmd --query-port=21117/tcp
firewall-cmd --query-port=21118/tcp
firewall-cmd --query-port=21119/tcp
firewall-cmd --query-port=21116/udp
```

![使用 firewall-cmd 放行并验证 RustDesk 端口](../RustDesk自搭建中转服务器教程/firewall-open-ports.png)

_图 7：使用 `firewall-cmd` 放行 `21115-21119/TCP` 与 `21116/UDP` 端口，重载后查询均返回 `yes`（来源：参考教程）。_

- **Ubuntu / Debian（`ufw`）**：

```bash
sudo ufw allow 21115:21119/tcp
sudo ufw allow 21116/udp
sudo ufw reload
sudo ufw status
```

#### 2.云厂商安全组放行

阿里云、腾讯云、华为云等云服务器默认还带有一层云端安全组（或轻量应用服务器防火墙）。请登录云厂商控制台，在对应实例的安全组入方向规则中同样放行：

- `TCP`：`21115-21119`（不使用网页端可仅放行 `21115-21117`）
- `UDP`：`21116`

### 五、获取公钥并配置 RustDesk 客户端

服务端与端口均配置妥当后，需要把公钥填写到**主控端**和**被控端**的 RustDesk 客户端中。

#### 1.获取服务端公钥

在宝塔面板的“文件”管理中进入 `hbbs` 的运行目录（例如 `/www/wwwroot/RustDesk/`），直接打开 `id_ed25519.pub` 文件，复制其中的整段公钥字符串；也可以在服务器终端执行以下命令查看：

```bash
cat /www/wwwroot/RustDesk/id_ed25519.pub
```

#### 2.配置客户端网络参数

1. 从 [RustDesk 官网](https://rustdesk.com/) 或 [GitHub Releases](https://github.com/rustdesk/rustdesk/releases) 下载并安装对应平台的客户端。
2. 打开 RustDesk 客户端，点击右上角菜单进入**设置 → 网络**，点击**解锁网络设置**。
3. 在 **ID / 中继服务器** 区域填入以下信息并保存：

| 字段       | 填写内容                                           |
| ---------- | -------------------------------------------------- |
| ID 服务器  | `<你的服务器公网IP或域名>`                         |
| 中继服务器 | `<你的服务器公网IP或域名>`（与 ID 服务器同机时可留空） |
| API 服务器 | 留空（开源版无需填写）                             |
| Key        | 粘贴 `id_ed25519.pub` 中的完整公钥字符串           |

4. 返回客户端主界面，观察底部状态栏显示**“就绪”**（绿色圆点），即表示已成功接入自建服务器。在主控端与被控端都完成相同配置后，即可输入对方设备 ID 和访问密码进行远程控制。

### 六、常见问题与注意事项

- **客户端提示“Key 不匹配”或无法建立中继连接**：检查主控端与被控端是否都正确填写了 `id_ed25519.pub` 的完整内容（注意不要多复制首尾空格或换行符），并确认 `hbbs` 和 `hbbr` 的运行目录一致、读取的是同一套密钥文件。
- **底部一直提示“正在连接 RustDesk 网络”**：通常是端口未完全放行导致，重点排查云厂商安全组与服务器系统防火墙是否同时放行了 `21115-21117/TCP` 以及容易遗漏的 **`21116/UDP`**。
- **妥善保管私钥文件**：运行目录下的 `id_ed25519` 是服务端私钥，切勿公开分享或误删；如果不慎泄露，可删除 `id_ed25519` 和 `id_ed25519.pub` 后重启 `hbbs` 与 `hbbr`，系统会自动重新生成新的密钥对，随后更新客户端 `Key` 即可。
- **确认实际走的是自建中转**：因为 `hbbs` 和 `hbbr` 都启用了 `-k _`，只要客户端填错公钥或清空公钥，就无法注册也无法中转流量，这本身就能验证防蹭网配置已经生效。

### 七、参考资料

- [RustDesk 官网](https://rustdesk.com/)与[自建服务器官方文档](https://rustdesk.com/docs/zh-cn/self-host/)
- [rustdesk-server GitHub 仓库与 Releases](https://github.com/rustdesk/rustdesk-server/releases)
- [RustDesk 远程中继服务器搭建（参考教程与部署截图来源）](https://www.zhangtaidong.cn/archives/161/)
