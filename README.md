# 九号 TFT 流光主题仪表测试固件

> **流光 Liuguang · V 系列历史测试包**
>
> 当前最新内部迭代为 **V38**。历史 v2～v7、V9～V38 均提供逐版说明和校验文件。

> [!CAUTION]
> **V 系列为预发行测试包，不建议直接用于日常骑行。** 现有模拟器记录不能证明全部车型、车辆控制、真实传感器和实际帧率已经验证。早期红光候选与超出分区预算的包只供离线归档。
> Mz330 等无背光、四路控制的新款五寸仪表仍缺少完整实车适配验证。刷写可能失败或出现显示异常，基于原厂固件无法保证不会变砖。

## 一、下载与版本时间

固件在各版 Release 的 **Assets** 中，全部标为 **Pre-release**。V10 的 Full / Slim 和 V21 的展示 / DEMO 按原文件名区分。

- [最新 V38 发行页](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v38)
- [全部版本与时间目录](history/README.md)
- [全部 SHA256](history/SHA256SUMS.txt)

**时间说明**　历史时间使用原交付文件的最后保存记录，统一为北京时间 UTC+8。GitHub 显示的发行或修改时间为本次补档时间。包内 ZIP 继承原厂日期，不能拿来判断主题开发时间。V1、V8 没有找到能确认身份的最终包，未创建空发行版。

| 版本 | 历史文件日期（UTC+8） | 本版内容 | 说明与下载 |
| :-- | :-- | :-- | :-- |
| V38 | 2026-12-21 | 常规仪表总里程显示 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v38) · [更新说明](history/v38/README.md) |
| V37 | 2026-12-21 | 百公里里程动画、切歌翻转与原厂提醒 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v37) · [更新说明](history/v37/README.md) |
| V36 | 2026-12-20 | 设置直调、音乐与分段能耗 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v36) · [更新说明](history/v36/README.md) |
| V35 | 2026-12-20 | 音乐字号与中文歌词字距 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v35) · [更新说明](history/v35/README.md) |
| V34 | 2026-12-20 | 胎压显示开关 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v34) · [更新说明](history/v34/README.md) |
| V33 | 2026-12-20 | P 挡转场、加速度白条与高功率阈值 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v33) · [更新说明](history/v33/README.md) |
| V32 | 2026-12-20 | 流光充电页与 ABS 去重 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v32) · [更新说明](history/v32/README.md) |
| V31 | 2026-12-20 | 故障与通话叠加、H 挡补读 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v31) · [更新说明](history/v31/README.md) |
| V30 | 2026-12-19 | 磨砂菜单与音量符号 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v30) · [更新说明](history/v30/README.md) |
| V29 | 2026-12-19 | 音乐按键与清晰 R/H 字形 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v29) · [更新说明](history/v29/README.md) |
| V28 | 2026-12-19 | 设备信息入口与低速平滑 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v28) · [更新说明](history/v28/README.md) |
| V27 | 2026-12-19 | 速度与功率双阈值 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v27) · [更新说明](history/v27/README.md) |
| V26 | 2026-12-19 | 60 Hz 调度与故障返回修复 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v26) · [更新说明](history/v26/README.md) |
| V25 | 2026-12-19 | 功率百分比绑定阈值 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v25) · [更新说明](history/v25/README.md) |
| V24 | 2026-12-19 | 15 kW 阈值与原厂切换 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v24) · [更新说明](history/v24/README.md) |
| V23 | 2026-12-19 | 精简第三方主题与功率阈值 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v23) · [更新说明](history/v23/README.md) |
| V22 | 2026-12-19 | 40 Hz 调度候选 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v22) · [更新说明](history/v22/README.md) |
| V21 | 2026-12-18 | 展示版与独立开关演示版 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v21) · [更新说明](history/v21/README.md) |
| V20 | 2026-12-18 | 换挡与二级菜单动画 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v20) · [更新说明](history/v20/README.md) |
| V19 | 2026-12-18 | R/H、巡航与音乐操作 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v19) · [更新说明](history/v19/README.md) |
| V18 | 2026-12-18 | 导航范围与底部显示细节 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v18) · [更新说明](history/v18/README.md) |
| V17 | 2026-12-18 | 原厂状态栏接入 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v17) · [更新说明](history/v17/README.md) |
| V16 | 2026-12-18 | 电量条、隧道与 P 挡视觉 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v16) · [更新说明](history/v16/README.md) |
| V15 | 2026-12-17 | 菜单隔离、主题记忆与音乐数据 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v15) · [更新说明](history/v15/README.md) |
| V14 | 2026-12-17 | 胎压、自检与视频动效细节 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v14) · [更新说明](history/v14/README.md) |
| V13 | 2026-12-17 | 显示刷新与绘制接管重构 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v13) · [更新说明](history/v13/README.md) |
| V12 | 2026-12-17 | 缩小 XIP 与三主题候选 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v12) · [更新说明](history/v12/README.md) |
| V11 | 2026-12-16 | 三主题集成候选 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v11) · [更新说明](history/v11/README.md) |
| V10 | 2026-12-13 / 2026-12-14 | 完整与精简模拟器版 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v10) · [更新说明](history/v10/README.md) |
| V9 | 2026-12-13 | 全屏定制界面基线 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v9) · [更新说明](history/v9/README.md) |
| V7 | 2026-12-13 | 早期光线与分层叠加 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v7) · [更新说明](history/v7/README.md) |
| V6 | 2026-12-12 | 宽光带实验 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v6) · [更新说明](history/v6/README.md) |
| V5 | 2026-12-12 | 快速刷新间隔实验 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v5) · [更新说明](history/v5/README.md) |
| V4 | 2026-12-12 | 点击穿透与车速诊断实验 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v4) · [更新说明](history/v4/README.md) |
| V3 | 2026-12-12 | 早期红光与点击穿透实验 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v3) · [更新说明](history/v3/README.md) |
| V2 | 2026-12-12 | 早期红光刷新实验 | [Release](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/v2) · [更新说明](history/v2/README.md) |

## 二、近期更新

### V38 · 常规仪表总里程显示

流光常规仪表的 ODO 恢复整公里显示，整百公里动效仍保留两位小数。详见 [V38 更新说明与截图](history/v38/README.md)。

### V37 · 百公里里程动画、切歌翻转与原厂提醒

修正设置方向，加入相反方向的切歌封面翻转、双行歌词与百公里庆祝。恢复底部提醒并核验代表性原厂告警。详见 [V37 更新说明与截图](history/v37/README.md)。

### V36 · 设置直调、音乐与分段能耗

设置支持上下选项和左右调整，音乐高亮时可以直接切歌。主页二级菜单加入按公里记录的能耗估算和原厂小计里程。详见 [V36 更新说明与截图](history/v36/README.md)。

### V35 · 音乐字号与歌词字距

- 歌名、歌手和歌词采用分级字号，调整文字垂直位置。
- 修复放大后的中文字距，避免重叠，保留歌词换行过渡。
- 手机传入的问号无法由仪表恢复成原字符。

### V34 · 胎压显示开关

- 在设备信息 → 仪表设置加入胎压显示选项，默认开启。
- 关闭后隐藏前后轮胎压和温度，保留原厂报警与顶部指示灯。
- 支持取消、重新开启及重启记忆。

### V33 · P 挡转场与加速度白条

- P 挡加入二级菜单展开、收起动画。
- 白条数量随车速变化，流速随加速度变化，匀速后平滑回落。
- 红光功率阈值最高扩展到 100 kW，增加 25 km/h 超速提示开关，保持真实车速读数。

## 三、对应版本的模拟器画面

画面来自各版当时的模拟器记录，使用模拟数据，不能据此推断实车帧率。

<p align="center">
  <img src="history/v35/images/preview-1.png" width="48%" alt="V35 音乐信息" />
  <img src="history/v35/images/preview-2.png" width="48%" alt="V35 歌词" />
</p>
<p align="center">
  <img src="history/v34/images/preview-1.png" width="48%" alt="V34 胎压显示设置" />
  <img src="history/v34/images/preview-2.png" width="48%" alt="V34 隐藏胎压后的主页" />
</p>

## 四、归档与验证范围

本次按原字节归档现存固件，核对 SHA256，并检查可直接读取的 ZIP 容器 CRC。逐版变化从保留源码、交接记录和当时的模拟器资料整理，没有重新运行全部历史功能测试，也没有把后续修复写成旧版已具备的功能。逐版说明列出了已知限制和仍需实车验证的部分。

V21 的 DEMO 开关只改变本地界面，不控制车辆 ABS、TCS 或陡坡缓降。V9～V11 的大体积历史包另有容量限制，请阅读对应版本说明。

## 参考与致谢

界面设计参考 [MiOS 米系固件仓库](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware)，仓库作者为 ampm801031-ux。EVA 与 KTM 的设计参考来自该仓库。NTM 工具链由 [shaun071212-cell](https://github.com/shaun071212-cell/MiOS-NTM-Theme-Design) 开源。

本项目的 025C 适配独立开发，未获得原作者对本测试包的验证或背书。
