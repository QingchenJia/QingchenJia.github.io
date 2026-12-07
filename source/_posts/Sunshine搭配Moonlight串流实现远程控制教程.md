---
title: Sunshine搭配Moonlight串流实现远程控制教程
typora-root-url: Sunshine搭配Moonlight串流实现远程控制教程
date: 2026-12-07 09:00:37
categories:
    - 效率工具
tags:
    - 远程控制
    - 内网穿透
    - Sunshine
---

Sunshine 是一款开源的自托管串流服务端，Moonlight 则是对应的开源客户端。将两者搭配使用，可以把 Windows 电脑的桌面画面低延迟地串流到 Android 手机或平板上，既能日常远程办公，也适合远程操作高性能主机。

| 组件      | 所属角色       | 运行平台 | 主要作用                                   |
| --------- | -------------- | -------- | ------------------------------------------ |
| Sunshine  | 被控端（服务端） | Windows  | 采集桌面音视频画面、编码推流并接收远程输入 |
| Moonlight | 主控端（客户端） | Android  | 接收并解码串流画面，将触控与键鼠操作传回 PC |
| 皎月连    | 虚拟组网工具   | 双端安装 | 提供固定虚拟局域网 IP，解决重启变 IP 与跨网问题 |

### 一、Windows 端安装与配置 Sunshine

1. 前往 [Sunshine GitHub Releases](https://github.com/LizardByte/Sunshine/releases) 下载 Windows 安装包（如 `sunshine-windows-installer.exe`），按默认选项完成安装。安装程序会自动注册系统服务，开机后无需手动启动。
2. 安装完成后，可在任务栏右下角系统托盘看到 Sunshine 图标，右键点击 `Open Sunshine` 或直接在浏览器打开本地管理界面：

```text
https://localhost:47990
```

3. 首次访问时浏览器会提示自签名证书风险，选择“高级 → 继续访问 localhost”即可进入初始化页面，设置管理员用户名和密码并妥善保存。
4. 登录后可在顶部导航栏看到 `PIN`（用于与 Moonlight 配对）、`Applications`（默认已内置 `Desktop` 桌面入口，可直接远程控制整个系统）以及 `Configuration`（可按需调整编码器与语言设置）。

![Sunshine Web UI 的 Applications 管理界面](../Sunshine搭配Moonlight串流实现远程控制教程/sunshine-webui.png)

_图 1：Sunshine Web UI 界面（来源：Sunshine 官方文档），可管理 `Desktop` 等串流应用并进入 `PIN` 页面完成配对。_

### 二、Android 端安装 Moonlight

1. 在 Android 设备上通过 [Moonlight Android Releases](https://github.com/moonlight-stream/moonlight-android/releases) 下载最新 APK 安装，或直接在 Google Play、F-Droid 中搜索安装 `Moonlight`。
2. 打开 Moonlight 后进入主机列表界面，左上角齿轮图标用于配置串流参数，右上角 `+` 按钮用于手动输入电脑 IP 添加设备。
3. 远程办公或桌面操作时，建议先进入左上角设置中按屏幕与网络情况调整**视频分辨率**、**帧率**与**码率**，并将触控模式设为触控板模式，拖动光标与点击右键会更顺手。

![Moonlight Android 主界面与右上角手动添加入口](../Sunshine搭配Moonlight串流实现远程控制教程/moonlight-android-pc-list.png)

_图 2：Moonlight Android 主界面（来源：Moonlight 官方仓库），点击右上角 `+` 可按 IP 手动添加主机。_

### 三、局域网内查询 Windows 设备 IP

在局域网直连前，请确保 Windows 电脑与 Android 设备连接在同一个路由器下。在 Windows 中按 `Win + R` 输入 `cmd` 打开命令提示符，执行以下命令查询本机局域网地址：

```cmd
ipconfig
```

在输出中找到当前正在使用的物理网络适配器（有线看“以太网适配器”，无线看“无线局域网适配器 WLAN”），记录对应的 `IPv4 地址`，例如：

```text
无线局域网适配器 WLAN:
   IPv4 地址 . . . . . . . . . . . . : 192.168.1.105
```

如果电脑安装了 WSL、VMware、VirtualBox 或其他虚拟网卡，命令输出中会出现多个网段地址，注意避开虚拟适配器，只取路由器分配给当前上网网卡的 `192.168.x.x` 或 `10.x.x.x` 地址。

如果不习惯使用命令行，也可以在 Windows 中打开“设置 → 网络和 Internet”，进入当前已连接的 Wi-Fi 或以太网属性页，在底部直接查看 `IPv4 地址`。

### 四、Moonlight 通过 IP 进行连接

1. 打开 Android 端 Moonlight，点击右上角 `+`，输入上一步查到的 Windows 局域网 IP（例如 `192.168.1.105`）并确认。
2. 主机列表中出现对应电脑图标（带锁标志表示尚未配对），点击该图标后屏幕会弹出 4 位数字 PIN 码。
3. 回到 Windows 浏览器打开 `https://localhost:47990`，切换到顶部 `PIN` 页面，输入手机端显示的 PIN 码并填写自定义设备名称（如 `MyAndroid`）后点击发送。
4. 配对成功后，锁标志消失。再次点击该主机并选择 `Desktop`，即可在 Android 设备上远程控制 Windows 桌面。

进入桌面后，在 Android 端通常可用三指轻触呼出虚拟键盘，或按系统返回键退出当前串流会话（退出会话不会关闭电脑上正在运行的程序）。

### 五、解决 PC 重启后 IP 变动问题：使用皎月连组网

家用与办公路由器默认使用 DHCP 动态分配内网地址。Windows 电脑重启或租期到期后，局域网 IP 可能发生变化（例如从 `192.168.1.105` 变为 `192.168.1.112`），导致 Moonlight 原先保存的主机地址无法重连；此外，离开同一局域网后也无法直接访问内网 IP。

使用**皎月连（NatPierce）**的虚拟组网功能可以一并解决这两个问题：相比在路由器后台手动配置 DHCP 静态地址绑定，虚拟组网无需登录路由器管理页，也不依赖公网 IP，会为设备提供相对固定的虚拟局域网 IP（通常为 `10.6.22.1`），既不受物理局域网 DHCP 变动影响，也支持外网 P2P 直连。

整体连接链路如下：

```text
Android (Moonlight) -> 皎月连虚拟组网 (10.6.22.1) -> Windows (Sunshine)
```

#### 1.Windows 端开启组网

1. 前往 [皎月连官网下载页](https://www.natpierce.cn/pc/downloads/index_new.html) 下载并安装 Windows 端，注册登录账号。
2. 在左侧切换至“服务端”，打开右上角**“组网模式”**开关，此时端口映射列表会出现虚拟网段记录（如 `10.6.22.1`）。
3. 在下方设置 6–20 位“页面访问密码”，按需勾选“自动开启”以便开机自启，点击左下角**“开启服务”**，按钮变为黄色即表示服务启动成功。

![皎月连 Windows 服务端开启组网模式界面](../Sunshine搭配Moonlight串流实现远程控制教程/natpierce-win-server.jpg)

_图 3：皎月连服务端组网配置界面（来源：皎月连官方使用说明），依次开启组网模式、填写访问密码并开启服务。_

#### 2.Android 端连接组网

1. 在 Android 设备上从皎月连官网下载安装 APK，登录与 Windows 端相同的账号。
2. 在“在线主机”列表中选中已上线的 Windows 主机，点击底部**“连接”**按钮（首次使用会弹出系统 VPN 权限请求，选择允许）。
3. 连接成功后按钮变为黄色，记下映射列表中的局域网 IP（如 `10.6.22.1`），按返回桌面键让皎月连保持后台运行。

![皎月连 Android 客户端选择在线主机并连接组网](../Sunshine搭配Moonlight串流实现远程控制教程/natpierce-android-client.jpg)

_图 4：皎月连 Android 端连接界面（来源：皎月连官方使用说明），选中在线主机并点击连接后即可看到组网内虚拟 IP。_

#### 3.通过组网内 IP 连接 Moonlight

1. 保持皎月连在后台运行，打开 Android 端 Moonlight，点击右上角 `+` 选择手动添加电脑。
2. 输入皎月连分配的组网内 IP（例如 `10.6.22.1`）并点击确定。
3. 首次通过该虚拟 IP 连接时，按第四节步骤在 Sunshine 的 `PIN` 页面完成配对，之后即使 Windows 重启或切换网络环境，也能直接通过该组网 IP 重连。

![Moonlight 手动添加皎月连组网内 IP 界面](../Sunshine搭配Moonlight串流实现远程控制教程/natpierce-moonlight-ip.jpg)

_图 5：在 Moonlight 中输入组网虚拟 IP `10.6.22.1` 添加主机（来源：皎月连官方使用说明）。_

### 六、连接方式对比与注意事项

| 对比项         | 局域网 IP 直连            | 皎月连组网 IP 连接              |
| -------------- | ------------------------- | ------------------------------- |
| 适用场景       | 设备同处一个局域网        | 同局域网防断连或跨外网远程控制  |
| IP 稳定性      | PC 重启后可能因 DHCP 变动 | 组网虚拟 IP 固定，重启无需重查  |
| 是否需要公网 IP | 不需要                    | 不需要，支持 P2P 内网穿透       |
| 延迟与带宽     | 局域网直连延迟最低        | 依赖双方上行带宽与 P2P 穿透状态 |
| 额外依赖       | 仅需 Sunshine + Moonlight | 双端需额外安装并运行皎月连      |

使用过程中建议留意以下几点：

- **防火墙放行**：确认 Windows 防火墙允许 Sunshine 通过专用/公用网络通信，避免 Moonlight 添加 IP 后提示连接超时。
- **后台保活**：Android 端需在系统电池优化中允许皎月连后台运行，防止切回 Moonlight 时虚拟组网通道被系统清理。
- **开机自启**：长期远程使用时，建议将 Sunshine（系统服务）与皎月连（勾选“自动开启”）均设为开机自启，以便电脑重启后自动恢复串流入口。
- **无显示器场景**：若 Windows 主机未连接物理显示器或显示器已断电，串流时可能出现黑屏，可通过接入显卡欺骗器或配置虚拟显示器驱动解决。
- **宽带与画质匹配**：外网通过组网串流受限于家中宽带的上行带宽，若画面卡顿可适当在 Moonlight 设置中降低码率或分辨率。

### 七、参考资料

- [Sunshine GitHub 仓库](https://github.com/LizardByte/Sunshine)与[官方文档](https://docs.lizardbyte.dev/projects/sunshine/)
- [Moonlight Android GitHub 仓库](https://github.com/moonlight-stream/moonlight-android)与[项目主页](https://moonlight-stream.org/)
- [皎月连官网](https://www.natpierce.cn/)与[官方使用说明](https://www.natpierce.cn/pc/infolist/index.html?id=4)
