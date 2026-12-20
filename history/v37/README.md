# 流光 V37 · 百公里里程动画、切歌翻转与原厂提醒

> [!CAUTION]
> **025C 预发行，未经实车测试。** 模拟器画面使用模拟输入。

## 本版更新

- 修正仪表设置的左右键方向。实际操作左键减小、右键增大，调整后自动保存。双选开关向左关闭、向右开启。
- 上一首和下一首的封面分别向相反方向翻转。手机在同一条蓝牙消息中提供两句独立歌词时，上方显示当前句，下方预览下一句。仅收到一句时只显示可用内容，当前句更新时使用淡出和淡入。歌词文本缓冲与可见字形仍受仪表限制，单句末尾不会被当成下一句。
- 流光界面 ODO 显示到 0.01 km。距离下个整百公里 100 米时，主页在行驶中切换到大字速度与 ODO，保留顶部状态。跨过里程点时撒出彩色纸屑。低电量、已识别的故障和原厂提醒优先显示，里程特效自动让出画面。
- 恢复原厂底部提示，包括应急骑行、坡道驻车。动能回收受限和未生效按照原厂事件在流光界面显示。

## 报警核验

| 模拟器输入 | 已观察到的显示 |
| :-- | :-- |
| 电量降到 9% | 原厂低电量弹窗，打断里程放大 |
| C4005 | 原厂 ABS 故障弹窗，打断里程放大 |
| 五组通用故障位 | 分别显示编号 10、26、42、58、74 的原厂提示 |
| 前轮快速漏气 | 原厂胎压弹窗 |
| 低温、高温 | 原厂温度告警界面 |
| 充电器与电池电压不匹配 | 原厂异常充电提示 |
| 原厂坡道驻车、应急骑行 | 底部原厂短提示 |
| 动能回收受限、未生效 | 底部提示 |

以上是可注入的代表性样本。未逐条验证所有控制器报码、所有车型，以及实车条件下的轮询、蓝牙歌词和故障组合。

## 文件与实录

- 交付文件时间为 **2026-12-21 00:05:46 UTC+8**。
- Assets 中包含 BIN、SHA256，以及实际运行 V37 时的 QEMU 里程和音乐录像。录像按采到的画面编码，帧率受模拟器速度影响。里程用模拟上报数据依次注入，封面使用模拟器占位图。
- 模拟器验证了 99.90 km 放大、100 km、1000 km 和 1900 km 里程庆祝，以及音乐切歌命令和设置方向。

```text
c70282d196d9c00a673918ebf5565c2fcb7b222131b0ad249b38b8be8a209f07  Liuguang_025C_V37_QEMU_ONLY.bin
```

## 模拟器画面

![距整百公里 100 米](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v37/images/approach.png)

![1000 km 彩色纸屑](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v37/images/confetti.png)

![当前和下一句歌词](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v37/images/lyrics.png)

![原厂应急骑行提示](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v37/images/emergency.png)

![原厂坡道驻车提示](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v37/images/hill.png)

![低电量优先于里程动画](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v37/images/battery9_priority.png)

![动能回收受限](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v37/images/regen17.png)

![动能回收未生效](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v37/images/regen18.png)

[里程模拟器实录](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/download/v37/Liuguang_V37_ODO_QEMU.mp4) · [音乐模拟器实录](https://github.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/releases/download/v37/Liuguang_V37_Music_QEMU.mp4)
