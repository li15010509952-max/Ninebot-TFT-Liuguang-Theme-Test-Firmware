# V19 · R/H、巡航与音乐操作

> [!CAUTION]
> **历史测试包 / 预发行。** 本次归档未重新进行实车测试。早期实验包仅供离线研究，不建议刷入车辆。请阅读本版限制，不把新版功能套用到旧版。

## 时间与文件

下表时间为本地历史交付文件的最后保存时间，时区为北京时间 UTC+8，用于说明现存文件的年代。GitHub 的发布及修改时间为本次补档时间，未伪造为历史发布时间。包内 ZIP 条目继承原厂日期，不用于排列版本。

| 文件 | 历史文件保存时间（UTC+8） | 大小（字节） |
| :-- | :-- | --: |
| `Ninebot_025C_V19_Dashboard_QEMU_ONLY.bin` | 2026-12-18 21:40:41 | 4,158,588 |

## 本版更新

- 读取倒车、坡道驻车和定速巡航信号，尝试在视频界面显示。
- 加入音乐上一首、下一首、播放暂停命令及音量变化反馈。
- 调整投屏页面范围与返回流程，加入绘制耗时统计。
- 减少光线绘制中的除法计算，并尝试沿用原厂启动资源。

## 验证范围与已知限制

当时的 R/H 字形和 H 信号仍有问题，V29 和 V31 继续修正。音乐命令与真实蓝牙响应也有后续修复。

本次核对原始文件的 SHA256，并对可直接读取的 ZIP 容器检查 CRC。功能说明依据留存源码、当时的交接和模拟器记录整理，本次未重新运行所有历史功能测试。不同车型、真实蓝牙、全部故障与稳定帧率没有统一实车验收。

## 下载与校验

在本发行页的 **Assets** 中下载对应原始文件和 `SHA256.txt`。文件按原样归档，没有重编译或替换内容。

```text
2ff4ee34b80e4071703be8c6ba2eb18c5bf267a22faf4515477262fea650a799  Ninebot_025C_V19_Dashboard_QEMU_ONLY.bin
```

## 对应版本的模拟器画面

画面来自当时对应构建的模拟器记录，使用模拟数据，不能推断实车帧率。

![V19 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v19/images/preview-1.png)

![V19 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v19/images/preview-2.png)


设计参考 [ampm801031-ux 的米系固件仓库](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware)。独立适配未获得原作者对本测试包的验证或背书。
