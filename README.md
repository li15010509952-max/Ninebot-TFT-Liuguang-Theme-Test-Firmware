# 九号 TFT 流光主题仪表测试固件

> **流光 Liuguang · V 系列测试固件**
>
> 本分支用于 025C 仪表界面的内部迭代，当前版本为 **V34 预发行**。

> [!CAUTION]
> **V34 未经实车测试，不建议直接用于日常骑行。** 截图来自运行对应固件的 QEMU 模拟器，输入数据为模拟值。刷写可能失败或出现显示异常，基于原厂固件也无法保证不会变砖。
> Mz330 等无背光、四路控制的新款五寸仪表尚未完成适配验证，请先确认有可恢复的原厂系统包。

---

## 一、固件下载

V34 固件放在 GitHub Releases 的 **Assets** 中。

| 版本 | 状态 | 文件与说明 |
| :-- | :-- | :-- |
| **V34** | **Pre-release · 未经实车测试** | [发行说明](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v34) · [下载 BIN](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/download/v34/Liuguang_025C_V34_QEMU_ONLY.bin) · [SHA256](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/download/v34/SHA256.txt) |
| V22 | 历史测试包 | [v22 Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v22) |
| V21 | 历史测试包 | [v21 Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v21) |
| V18 | 历史测试包 | [v18 Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v18) |

V34 文件名为 `Liuguang_025C_V34_QEMU_ONLY.bin`，大小为 4,165,382 字节。

```text
SHA256
96745D7E52592131271E78D61EAA6C39F46CFD36F3BC4BA584C112AA0D0C95EC
```

## 二、V34 更新内容

- 新增「胎压显示」开关，默认开启。关闭后隐藏流光表盘底部的前后轮胎压与温度。
- 保留原厂胎压异常报警和顶部指示灯。原厂设置页面仍采用自身的显示方式。
- 支持保存显示偏好，重启后沿用选择。取消修改会保留原设置。
- 沿用 V33 的 P 挡菜单展开与收起动画、随加速度变化的白条流动，以及随车速变化的白条数量。
- 沿用充电页、原厂故障与通话提示、功率和速度双阈值红光，以及最高 100 kW 的功率阈值选项。

### 操作方式

进入原厂设置中的「设备信息」，按左键进入「仪表设置」，选择「胎压显示」。上下切换 ON / OFF，按下确认，返回取消。

### 验证范围

本次在模拟器中验证了默认显示、取消修改、确认隐藏、P 挡及行驶主页、重新开启和重启记忆。实际传感器、蓝牙、车型兼容性及全部故障组合仍需实车验证。60 FPS 为调度目标，实车稳定帧率尚未测量。

## 三、V34 模拟器预览

以下截图来自 V34 固件的模拟器帧缓冲。

<p align="center">
  <img src="V34/images/on.png" width="48%" alt="胎压显示开启" />
  <img src="V34/images/off.png" width="48%" alt="胎压显示关闭" />
</p>
<p align="center">
  <img src="V34/images/visible.png" width="48%" alt="开启胎压显示的 P 挡主页" />
  <img src="V34/images/hidden.png" width="48%" alt="关闭胎压显示的 P 挡主页" />
</p>

![行驶时隐藏胎压](V34/images/drive.png)

## 四、历史更新记录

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
