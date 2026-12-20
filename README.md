# 九号TFT流光主题仪表测试固件

## 流光 V34 测试版

**未经实车测试。** 仅针对 025C，刷写存在失败及显示异常风险。

- 新增胎压显示开关，默认开启，支持重启记忆。关闭后隐藏前后轮胎压和温度，保留原厂告警和顶部指示灯。
- 在设备信息 → 仪表设置 → 胎压显示中选择，按下确认。
- 沿用充电动画、功率字体及原厂故障提示。

[下载 V34 BIN](V34/Liuguang_025C_V34_QEMU_ONLY.bin) · [SHA256](V34/SHA256.txt)

### V34 模拟器截图

![胎压开启](V34/images/on.png)

![胎压关闭](V34/images/off.png)

![行驶时隐藏胎压](V34/images/drive.png)

当前公测版本：R1（流光 Liuguang）

R 系列为正式公测版，已完成上车测试；V 系列为内部迭代更新版本，存在极高的不稳定性，不建议刷入。本项目基于官方固件包开发，但仍不能 100% 确保不会变砖，刷机前请自行评估风险。

> [!CAUTION]
> **R 系列为正式公测版，已完成上车测试；V 系列为内部迭代版本，极不稳定，不建议刷入。**
> 本项目基于官方固件包开发，但仍不能 100% 确保不会变砖。刷写失败可能导致仪表无法启动，行驶中不要操作刷写或主题设置。模拟器画面中的车速、功率和故障为模拟输入；开关演示版不会控制车辆 ABS、TCS 或陡坡缓降。

## 公测版（R 系列）

### R1 · 流光 Liuguang

流光是一套基于九号 025C 仪表系统制作的动态界面。R1 整合此前 V30 的功能与视觉效果，作为“流光”命名后的首个发布版本。主界面以车速为中心，将挡位、功率、胎压、温度、电量和续航集中呈现；行驶光轨、换挡颜色、红光与粒子共同反馈车辆状态，二级页面使用磨砂玻璃卡片承接信息。

- 下载：[R1 Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/R1)（`Liuguang_025C_R1_QEMU_ONLY.bin`）
- SHA-256：`6664AE13552746F6056AD60F1FC49044AAD5937E141919CED60C9CE3A1ED303F`
- 完整说明与截图：[public-beta 分支](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/tree/public-beta)
> [!CAUTION]
> **🔴 Mz330 等无背光、四路控制（包含自定义按键）的新款五寸仪表：请确保手上有可恢复的系统包后再尝试刷入；此类仪表作者无法进行实车测试。**


R1 要点：

- 车速与挡位居中显示，R、H 使用实心字母；左侧功率百分比与右侧实时 kW 分开呈现，能量回收绿色提示。
- 急加速红光由功率、速度双阈值驱动（默认 2.65 kW / 20 km/h，可在仪表设置中调整），红光可透过磨砂卡片显示。
- 二级页面：音乐（大字号歌词）、功率曲线、导航、消息与故障，均为磨砂玻璃卡片布局。
- 仪表设置入口：原厂设置「设备信息」页按左键；主题可在流光 R1 与原厂之间切换。
- 60 FPS 为调度目标，实车稳定帧率仍待测量；本包没有接入 ABS、TCS、陡坡缓降的车辆控制开关。

![流光 R1 主界面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/public-beta/images/home.png)

![流光 R1 红光与粒子](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/public-beta/images/boost.png)

![流光 R1 音乐](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/public-beta/images/music.png)

## 测试包（V 系列，不建议刷入）

以下 V 开头版本为测试包，保留下载仅供参考，**不建议刷入**，请使用上方 R 系列公测版。

### 下载（测试包）

- `Ninebot_025C_V22_40FPS_QEMU_ONLY.bin`：V22 测试包。
- `Ninebot_025C_V21_Dashboard_QEMU_ONLY.bin`：V21 测试包（展示版）。
- `Ninebot_025C_V21_DEMO_Dashboard_QEMU_ONLY.bin`：V21 测试包（独立开关演示版，仅用于模拟器；开关只改变本地显示，重启后重置，不控制车辆）。
- `Ninebot_025C_V18_Dashboard_QEMU_ONLY.bin`：V18 测试包。

以上 BIN 均未经实车刷写验证，文件名中的 QEMU_ONLY 表示模拟器用途。SHA-256 见仓库根目录 `SHA256.txt`，也可以直接在 Releases 页面下载。

### V22 更新内容

- 在 V21 版本的基础上大幅增加刷新率。

### V21 更新内容

- 挡位切换时，旧字母虚化下滑，新字母从侧边进入。速度白条短暂跟随挡位颜色变化，修正 F 字号。
- 二级菜单增加展开与收起动画。歌词字号增大，音乐页左右操作用于切歌，音量调整提供界面反馈。
- 显示 R、H 挡及定速巡航提示，原先氮气百分比区域改为功率百分比。
- 视频版保留原厂顶栏显示路径，处理故障提示重复显示和导航投屏退出问题。
- 优化光轨和隧道绘制。此前离线 ARM 基准中，普通和高功率场景渲染耗时分别下降约 18% 和 13%。实车帧率尚未测量。
- V21 提供独立的开关界面演示版。对照 025C 和 MiOS 2.5.15，已找到 ABS、TCS、陡坡缓降状态读取引用；尚未确认车辆控制写入、限制条件和回读流程。MiOS NTM 手册说明主题可绘制设置页面，设置交互由宿主固件处理，不能据此认定 025C 已接入控制接口。
- 后期作者会尽可能尝试加入正确并且有效、经过实测的 ABS 等控制开关。

### V21 模拟器实录

**画面来自模拟器模拟，可能与实际有些不同，请以实际为准。**

GIF 从 V21 展示版模拟器帧缓冲连续采样，保留采样帧顺序和近似显示时长，未绘制补间帧。模拟器运行速度、采样频率和 GIF 调色会影响观看效果，不能据此推断实车帧率。

#### 挡位切换
![挡位切换](demos/01-gear-shift.gif)

#### 功率与光轨
![功率与光轨](demos/02-power-lighttrail.gif)

#### 二级菜单展开
![二级菜单展开](demos/03-submenu.gif)

#### 故障提示与详情
![故障提示与详情](demos/04-fault.gif)

#### 主题切换
![主题切换](demos/05-theme-switch.gif)

### V21 验证范围

QEMU 中检查了挡位切换、功率与光轨、二级菜单、故障提示与详情、主题切换。实车刷写、实际导航视频流、全部故障、性能及车辆控制均未验证。

### V18

- `Ninebot_025C_V18_Dashboard_QEMU_ONLY.bin`（仓库根目录及 [v18 Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v18) 均可下载，SHA-256 `4F74AB790A8FA8EE6B1D60A1400F87C1FC64B69E4ACF1F33135BEB269993F661`）
- V18 的模拟器截图在 `screenshots/` 文件夹。
- V18 刷入 M395C MAX 上，系统正常开机，但有不少的 bug，建议您更新至最新版本。

## 参考与致谢

界面设计参考 [MiOS 米系固件仓库](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware)，仓库作者为 ampm801031-ux。EVA 与 KTM 的设计参考来自该仓库。NTM 工具链由 [shaun071212-cell](https://github.com/shaun071212-cell/MiOS-NTM-Theme-Design) 开源。

本项目的 025C 适配独立开发，未获得原作者对本测试包的验证或背书。


