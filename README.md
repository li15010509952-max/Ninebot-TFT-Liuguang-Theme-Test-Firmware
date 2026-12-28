# 流光 Liuguang · 公测频道

## 最新公测版 [R3](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/r3)

**公测频道 · D2X5 025C · 仅完成 QEMU 模拟器验证，尚未实车验证。**

R3 基于 V66。急加速进入二段后，车速数字在屏幕中央放大，开始减速时周边信息回到原位。按下滚轮进入功率页，再向右按一次，就能查看本次行程的六项数据。

> [!CAUTION]
> 正确的文件名为 `Liuguang_025C_R3_QEMU_ONLY.bin`。本包基于 D2X5 025C，版本字段为 `0x0002050C`。要求 `0x0002050F` 的导入工具与本包不匹配。
> 25 km/h 选项只限制仪表显示，实际车速可能更高。各车型的蓝牙歌词、告警覆盖、长时间休眠唤醒和实际帧率仍需验证。

| 分类 | 内容 |
| --- | --- |
| 固件与校验 | [R3 模拟器固件 BIN](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/download/r3/Liuguang_025C_R3_QEMU_ONLY.bin) · [SHA-256](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/download/r3/SHA256.txt) |
| 更新说明 | [R2 → R3 图文对照（50 张截图）](README_R3.md) · [PDF（15 页）](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/download/r3/Liuguang_R2_to_R3.pdf) · [离线网页（含 3 段实录）](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/download/r3/Liuguang_R2_to_R3.html) |
| 动效视频 | [下载完整实录 · 2 分 30 秒 · 1080p / 30 fps](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/download/r3/Liuguang_R3_1080p30.mp4) |
| 离线资料包 | [ZIP · 固件、校验文件、图文说明和 3 段短片](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/download/r3/Liuguang_R3_QEMU_ONLY.zip) |

![流光 R3 二段加速的车速、挡位与功率](images/r3/R3_nos_fast.png)

## 从 R2 升级

| 界面 | 相比 R2 的变化 |
| --- | --- |
| 红光加速 | 可单独设置二段触发速度。减速即退出，转入动能回收时光条逐渐变绿。 |
| 挡位与氮气 | 延续 R2.1 的 D、S 挡识别。收到有效氮气数据时，左侧用紫色显示余量，其他情况下显示功率。 |
| 功率与行程 | 功率曲线跟随本次峰值调整。新增距离、累计能耗、平均速度、最高车速、平均能耗和行驶时长。移除数据源尚未确认的电压栏。 |
| 音乐与菜单 | 歌词在封面右侧换行，歌名与歌手在封面下方同排显示。黑底面板从左侧展开，途中可返回。 |
| 仪表设置 | 5 项扩展为 10 张卡片，新增投屏状态框、侧边栏、开机动画、二段加速和系统信息。 |
| 驻车与提醒 | 优化解锁倒车和切入充电的过渡。收起提醒后可继续切换菜单，电池高低温标记跟随原车状态。 |

| 本次行程 | 音乐与歌词 |
| --- | --- |
| ![本次行程六项数据](images/r3/R3_compare_summary.png) | ![歌名和歌手在封面下方](images/r3/R3_compare_lyrics.png) |

截图和视频均来自模拟器，车辆、时钟及音乐信息使用模拟输入。视频按 30 fps 输出，实车刷新率待测。

[查看全部更新与实测范围](README_R3.md) · [进入 R3 发行页](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/r3)

## 历史版本

| 频道 | 版本与记录 |
| --- | --- |
| 公测 R 系列 | [R2.1 发行页](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/r2.1) · [R2 发行页](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/tag/r2) · [R2.1 与 R2 图文说明](README_R2.md) · [R1 图文说明](README_R1.md) |
| 内测 V 系列 | [内测分支](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/tree/internal-testing) · [历史测试版本目录](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/blob/internal-testing/history/README.md) |
