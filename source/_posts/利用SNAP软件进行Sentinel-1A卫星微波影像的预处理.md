---
title: 利用SNAP软件进行Sentinel-1A卫星微波影像的预处理
typora-root-url: 利用SNAP软件进行Sentinel-1A卫星微波影像的预处理
date: 2026-12-10 15:00:03
categories:
    - GIS开发
tags:
    - Sentinel-1
    - SNAP
    - 遥感影像
---

与易受云雨和光照条件制约的光学遥感不同，**Sentinel-1A（哨兵一号 A 星）**搭载 C 波段合成孔径雷达（SAR），具备全天时、全天候的对地观测能力，广泛应用于地表形变监测、水体提取、农作物长势评估和灾害应急等领域。日常分析中最常获取的是**干涉宽幅模式（Interferometric Wide swath，IW）**下的 **GRD（Ground Range Detected，地距多视）**产品。

不过，刚下载的 GRD 影像仍存在传感器背景热噪声、轨道定位误差、相干斑颗粒噪声以及地形引起的几何畸变，且像元值仅为无量纲数字量，不能直接用于跨时相定量对比或与矢量底图叠加。借助欧空局（ESA）官方开源软件 **SNAP（Sentinel Application Platform）**，可以按标准流程依次完成**热噪声去除、轨道文件校正、相干斑滤波、辐射定标与距离-多普勒地形校正**，最终输出具备真实物理意义的后向散射系数与入射角等地理参考产品。

![Sentinel-1 影像标准预处理流程示意图](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/01-workflow-overview.png)

_图 1：Sentinel-1A 微波影像的五步预处理流程概览（来源：参考博客）。_

各环节的核心作用与产物命名规律汇总如下：

| 步骤 | 英文算子名称 | 核心作用 | 默认产物后缀示例 |
| --- | --- | --- | --- |
| 1. 热噪声去除 | `S-1 Thermal Noise Removal` | 消除雷达接收系统背景热噪声与子条带亮度不均 | `TNR` |
| 2. 轨道文件校正 | `Apply Orbit File` | 引入精密轨道星历，提升卫星位置与速度几何精度 | `TNR_Orb` |
| 3. 相干斑滤波 | `Single Product Speckle Filter` | 抑制 SAR 影像固有的“椒盐”状相干斑噪声 | `TNR_Orb_Spk` |
| 4. 辐射定标 | `Calibration` | 将原始数字量转换为具有物理意义的后向散射系数（如 `Sigma0`） | `TNR_Orb_Spk_Cal` |
| 5. 多普勒地形校正 | `Range-Doppler Terrain Correction` | 结合 DEM 消除地形几何畸变并重投影到标准地理坐标系 | `TNR_Orb_Spk_Cal_TC` |

### 一、数据准备与 SNAP 软件安装

#### 1.获取 Sentinel-1A 影像与 SNAP 软件

- **影像数据获取**：Sentinel-1A 的 IW 模式 GRD 产品可在欧空局官方数据平台 [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu/) 免费注册检索并下载。GRD 产品已经过基础多视处理与斜距转地距投影，常见极化组合为 `VV + VH` 双极化。
- **软件下载**：前往欧空局官方下载页面 [ESA STEP SNAP Download](https://step.esa.int/main/download/snap-download/)，根据操作系统下载 **Sentinel Toolboxes**（或 **All Toolboxes**）安装包，确保其中包含处理雷达数据所需的 **Sentinel-1 Toolbox** 模块。

#### 2.安装注意事项

1. 运行安装程序，按向导提示完成安装。建议将安装路径设为纯英文、无空格的目录，避免后续调用外部工具或脚本时出现路径解析异常。
2. 安装过程中如果弹出 Python 环境配置（用于旧版 `snappy` 接口），仅使用图形界面做预处理时可直接跳过；若确需启用 `snappy` 桥接，请提前确认所安装 SNAP 版本支持的 Python 版本范围。
3. 安装完成后启动 SNAP，主界面左上角为产品浏览器（`Product Explorer`），左下角为导航与配色窗口，右侧为主视图区，顶部菜单栏的 `Radar` 菜单即集中了所有 SAR 影像处理工具。

![SNAP 软件主界面](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/02-snap-main-interface.png)

_图 2：安装完成后首次启动 SNAP 的默认工作界面（来源：参考博客）。_

### 二、导入待处理的 Sentinel-1A 数据

1. 点击顶部菜单栏的 `File → Open Product`（或直接点击工具栏最左侧的文件夹图标）。
2. 在弹出的文件选择对话框中定位到数据目录：
   - 如果待处理的是预先裁剪好或以 SNAP 专用格式（BEAM-DIMAP）存储的数据，选中对应的 `.dim` 文件并点击 `Open`（注意同级目录下必须保留同名的 `.data` 文件夹）。
   - 如果直接导入从欧空局下载的原始归档数据，可直接选择 `.zip` 压缩包，或解压后打开其中的 `manifest.safe` 文件。

![在 SNAP 中选择并打开 .dim 影像产品](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/03-open-product.png)

_图 3：通过 `Open Product` 选择并加载 `.dim` 格式的 Sentinel-1A 影像产品（来源：参考博客）。_

3. 加载成功后，左侧 `Product Explorer` 会列出该产品节点。逐级展开可以看到 `Metadata`（传感器与成像元数据）、`Vector Data`、`Tie-Point Grids`（控制点格网）以及 `Bands`（影像波段），其中波段列表包含 `VV` 和 `VH` 两种极化对应的振幅（`Amplitude`）与强度（`Intensity`）数据，双击任一波段即可在右侧视图区预览。

### 三、热噪声去除（Thermal Noise Removal）

合成孔径雷达在成像时会叠加来自接收机硬件的热噪声，这类背景噪声在低回波区域（例如平静水面或低粗糙度地表）干扰尤为明显，也会在 IW 模式多个子条带交界处造成明暗跳变。因此预处理的第一步通常是对影像执行热噪声去除。

1. 在顶部菜单栏依次点击 `Radar → Radiometric → S-1 Thermal Noise Removal`，打开参数设置窗口。
2. 在 `I/O Parameters` 选项卡中：
   - `Source product`：确认已选中刚导入的原始 Sentinel-1A 产品。
   - `Name`：自定义输出文件名（示例中简写为 `TNR`，即 Thermal Noise Removal 的缩写）。
   - `Save as` 与 `Directory`：保持默认的 `BEAM-DIMAP` 格式，点击右侧浏览按钮指定用于存放中间产物的输出目录，并勾选 `Open in SNAP` 以便运行结束后自动加载结果。
3. 切换到 `Processing Parameters` 选项卡：
   - `Polarisations`：列出当前影像包含的 `VH` 和 `VV` 极化。如果希望同时处理全部极化，保持不选中状态即可；只需处理单一极化时再手动点选。
   - 保持默认勾选 `Remove Thermal Noise`，确认无误后点击底部 `Run` 开始执行。

![S-1 Thermal Noise Removal 参数设置界面](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/04-thermal-noise-removal-config.png)

_图 4：`S-1 Thermal Noise Removal` 的输入输出路径与极化参数配置（来源：参考博客）。_

4. 运行完成后，左侧 `Product Explorer` 会新增 `[2] TNR` 节点，展开 `Bands` 即可双击查看去噪后的 `Intensity_VH` 与 `Intensity_VV` 波段影像。

![热噪声去除后的影像预览结果](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/05-thermal-noise-removal-result.png)

_图 5：热噪声去除完成后的 `TNR` 产品与波段预览效果（来源：参考博客）。_

### 四、轨道文件校正（Apply Orbit File）

随 Sentinel-1 原始影像一同下发的轨道参数通常属于实时预测或快速定轨数据，卫星空间位置存在一定偏差。通过加载欧空局事后发布的**精密轨道星历文件（Precise Orbit Ephemerides）**，可以大幅修正成像瞬间的卫星轨道位置与速度矢量，显著提升后续地理编码和地形校正的定位精度。

1. 点击顶部菜单栏的 `Radar → Apply Orbit File`。
2. 在 `I/O Parameters` 选项卡中，将 `source` 切换为上一步生成的 `[2] TNR`，输出名称会自动附加 `_Orb` 后缀（即 `TNR_Orb`），确认输出目录无误。
3. 切换到 `Processing Parameters` 选项卡：
   - `Orbit State Vectors`：保持默认的 `Sentinel Precise (Auto Download)`，SNAP 会在联网状态下自动检索并下载匹配该景影像采集时间的精密轨道文件。
   - `Polynomial Degree`：保持默认值 `3`。
   - 如果处理的是刚采集不久、精密轨道尚未发布的最新影像，可勾选 `Do not fail if new orbit file is not found`，或改用 `Sentinel Restituted (Auto Download)`。
4. 点击 `Run` 执行轨道校正。

![Apply Orbit File 参数配置界面](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/06-apply-orbit-file-config.png)

_图 6：`Apply Orbit File` 的输入输出与精密轨道自动下载设置（来源：参考博客）。_

5. 校正完成后，在 `Product Explorer` 中会生成 `[3] TNR_Orb` 产品。该步骤主要更新产品内部的轨道元数据，影像灰度外观与上一步基本一致。

![轨道文件校正后的产品列表与视图](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/07-apply-orbit-file-result.png)

_图 7：轨道文件校正完成后生成的 `TNR_Orb` 产品视图（来源：参考博客）。_

### 五、相干斑噪声滤波（Speckle Filtering）

由于 SAR 采用相干电磁波成像，同一分辨单元内多个散射体的回波相位随机叠加，会在影像上形成密集的明暗斑点，即**相干斑（Speckle）噪声**。相干斑会降低图像信噪比，不利于目视判读和地物分类，需要通过自适应空间滤波器加以抑制。

1. 在菜单栏选择 `Radar → Speckle Filtering → Single Product Speckle Filter`。
2. 在 `I/O Parameters` 选项卡中，将输入 `source` 设为 `[3] TNR_Orb`，输出名称默认追加 `_Spk` 后缀（`TNR_Orb_Spk`），保持输出目录一致。
3. 切换到 `Processing Parameters` 选项卡：
   - `Source Bands`：选择待滤波的强度波段（示例仅演示 `Intensity_VV`；若后续需要双极化分析，可按住 `Ctrl` 键同时选中 `Intensity_VH` 和 `Intensity_VV`）。
   - `Filter`：在下拉菜单中选择 `Refined Lee`。相较于简单均值滤波，改进型 Lee 滤波在平滑均质区域相干斑的同时，能够较好地保留道路、河岸、建筑轮廓等边缘细节。
4. 点击 `Run` 执行滤波，结束后在 `Product Explorer` 中可看到 `[4] TNR_Orb_Spk` 节点。

![Single Product Speckle Filter 参数配置界面](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/08-speckle-filter-config.png)

_图 8：选择 `Intensity_VV` 波段并采用 `Refined Lee` 滤波器执行相干斑去噪（来源：参考博客）。_

### 六、辐射定标与分贝转换（Calibration）

到此为止，影像像元存储的仍是传感器记录的相对数字量，受入射角、天线增益及处理参数影响，不同景影像之间无法直接比较。**辐射定标**能够将像元值转化为具备明确物理意义的雷达后向散射系数，SNAP 中提供三种常见输出系数：

| 输出系数 | 物理含义 | 常见适用场景 |
| --- | --- | --- |
| `Sigma0` | 地距后向散射系数（单位地面面积的雷达散射截面） | 绝大多数地表分类、水体提取与变化检测（最常用） |
| `Beta0` | 雷达亮度系数（斜距平面上的反射强度） | 地形辐射扁平化（Terrain Flattening）的中间输入 |
| `Gamma0` | 经入射角余弦归一化后的后向散射系数 | 起伏较大区域或需要削弱入射角影响的专题分析 |

#### 1.执行辐射定标

1. 在菜单栏依次点击 `Radar → Radiometric → Calibrate`。
2. 在 `I/O Parameters` 选项卡中，选择 `[4] TNR_Orb_Spk` 作为输入产品，输出名称默认为 `TNR_Orb_Spk_Cal`。
3. 在 `Processing Parameters` 选项卡中：
   - `Polarisations`：选中与上一步一致的极化（示例中为 `VV`）。
   - 勾选 `Output sigma0 band`，点击 `Run` 运行定标。

![Calibration 参数配置界面](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/09-calibration-config.png)

_图 9：辐射定标参数配置，选择 `VV` 极化并输出 `Sigma0` 后向散射系数（来源：参考博客）。_

#### 2.将线性后向散射系数转换为分贝（dB）

辐射定标默认生成的 `Sigma0_VV` 处于线性尺度，极值跨度很大，直接显示往往整体偏暗、地物纹理难以分辨。通常需要将其转换为对数尺度——即**分贝（dB）单位**，换算关系为 `Sigma0_dB = 10 × log10(Sigma0)`：

- 在 `Product Explorer` 中展开 `[5] TNR_Orb_Spk_Cal → Bands`，右键点击 `Sigma0_VV`，选择 `Linear to/from dB`（也可通过顶部菜单 `Raster → Data Conversion → Linear to/from dB` 执行）。
- 转换后会生成带 `V` 标识的虚拟波段 `Sigma0_VV_db`，双击打开即可看到明暗层次清晰、水体与地表特征分明的灰度影像。

![辐射定标并转为 dB 单位后的影像效果](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/10-calibration-result.png)

_图 10：生成 `Sigma0_VV` 并通过 `Linear to/from dB` 转换为 `Sigma0_VV_db` 后的显示效果（来源：参考博客）。_

### 七、距离-多普勒地形校正（Range-Doppler Terrain Correction）

侧视雷达成像对地形起伏高度敏感，山区或坡地容易出现透视收缩、叠掩与雷达阴影等几何畸变；同时当前影像仍位于雷达自身的行列坐标系下，方向可能与实际地图倒置或倾斜。**距离-多普勒地形校正**会结合精密轨道参数与外部数字高程模型（DEM），完成几何畸变纠正与标准地理坐标投影。

1. 在顶部菜单栏依次展开 `Radar → Geometric → Terrain Correction → Range-Doppler Terrain Correction`。

![打开 Range-Doppler Terrain Correction 菜单路径](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/11-terrain-correction-config.png)

_图 11：在 `Radar → Geometric → Terrain Correction` 菜单下打开距离-多普勒地形校正工具（来源：参考博客）。_

2. 在 `I/O Parameters` 选项卡中：
   - `source` 选择 `[5] TNR_Orb_Spk_Cal`，目标名称自动变为 `TNR_Orb_Spk_Cal_TC`。
   - `Save as` 默认为 `BEAM-DIMAP`；如果后续需要把结果直接导入 ENVI、ArcGIS 或 QGIS 进行专题制图与空间分析，可在此处将保存格式切换为 `ENVI` 或 `GeoTIFF`。
3. 切换到 `Processing Parameters` 选项卡，核对关键参数：
   - `Source Bands`：选择需要校正的定标波段（如 `Sigma0_VV`，若希望直接输出分贝图也可勾选 `Sigma0_VV_db`）。
   - `Digital Elevation Model`：默认采用 `SRTM 3Sec (Auto Download)`，软件会自动按影像范围下载对应的高程数据；若研究区位于高纬度地区（超过南北纬 60°），需更换为 `Copernicus 30m Global DEM` 或 `ASTER` 等覆盖范围更广的 DEM。
   - `DEM Resampling Method` 与 `Image Resampling Method`：均保持默认的双线性内插 `BILINEAR_INTERPOLATION`。
   - `Pixel Spacing (m)`：IW GRD 数据默认输出空间分辨率为 `10.0` 米。
   - `Map Projection`：默认为 `WGS84 (DD)` 地理坐标系，如需计算面积或距离也可改为对应分带的 UTM 投影。
   - `Output bands for`：默认勾选 `Selected source band`；若后续研究需要提取地形或几何观测角度参数，可按需一并勾选 `DEM`、`Latitude & Longitude`（经纬度），以及 `Incidence angle from ellipsoid`（椭球面入射角）、`Local incidence angle`（基于 DEM 的局部入射角）和 `Projected local incidence angle`（投影局部入射角）。

![Range Doppler Terrain Correction 详细参数界面](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/12-terrain-correction-bands.png)

_图 12：距离-多普勒地形校正的输入输出、DEM 重采样、投影及附加输出波段配置（来源：参考博客）。_

4. 点击 `Run` 启动校正。首次处理某区域时，SNAP 会自动联网拉取对应的 DEM 数据块，这一步耗时相对较长；一旦 DEM 缓存在本地，后续处理同一区域时会明显提速。
5. 运行完毕后，在 `Product Explorer` 中打开 `[6] TNR_Orb_Spk_Cal_TC → Bands → Sigma0_VV`，可以看到影像已完成旋转并校正至标准正北地理方位，具备完整的地理坐标与后向散射信息，可直接用于后续的遥感反演或 GIS 叠加分析。

![地形校正完成后的最终影像结果](../利用SNAP软件进行Sentinel-1A卫星微波影像的预处理/13-final-result.png)

_图 13：完成距离-多普勒地形校正后得到的最终地理参考影像（来源：参考博客）。_

### 八、实用建议与常见问题排查

- **处理顺序说明**：本文按照流程图顺序采用“热噪声去除 → 轨道校正 → 相干斑滤波 → 辐射定标 → 地形校正”，与各步截图中产物命名保持严格一致。在实际科研项目中，也常见将**辐射定标置于相干斑滤波之前**的做法，两者均能完成基础预处理，可根据具体论文规范或实验要求灵活调整。
- **磁盘空间与路径规范**：上述每一步都会以 `BEAM-DIMAP` 格式保存独立的 `.dim` 文件和 `.data` 文件夹，完整走完一景原始 IW GRD 数据会占用数 GB 空间。建议提前预留充足磁盘容量，且输出目录尽量避免过长路径或特殊字符。
- **自动下载失败处理**：`Apply Orbit File` 和 `Range-Doppler Terrain Correction` 默认需要联网自动下载精密轨道文件与 SRTM DEM。若因网络环境受限导致超时，可在 `Tools → Options → WWW` 中检查代理配置，或手动下载对应辅助数据放置到用户目录下的 `.snap/auxdata/` 缓存路径中。
- **多景影像批处理**：若需要对几十景 Sentinel-1A 影像执行相同的预处理流水线，不必手动重复点击菜单。可在 SNAP 中打开 `Tools → GraphBuilder` 将上述五个算子串联并保存为 XML 流程图，随后借助 `Tools → Batch Processing` 或 SNAP 自带的命令行工具 `gpt` 实现无人值守批量处理。

### 九、参考资料

- [ESA STEP SNAP 官方下载页](https://step.esa.int/main/download/snap-download/)
- [Copernicus Data Space Ecosystem（Sentinel 卫星数据官方平台）](https://dataspace.copernicus.eu/)
- [参考博客：利用SNAP软件进行Sentinel-1A卫星微波影像的预处理](https://www.cnblogs.com/icydengyw/p/14176922.html)
