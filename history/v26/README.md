# V26 · 60 Hz 调度与故障返回修复

> [!CAUTION]
> **历史测试包 / 预发行。** 本次归档未重新进行实车测试。早期实验包仅供离线研究，不建议刷入车辆。请阅读本版限制，不把新版功能套用到旧版。

## 时间与文件

下表时间为本地历史交付文件的最后保存时间，时区为北京时间 UTC+8，用于说明现存文件的年代。GitHub 的发布及修改时间为本次补档时间，未伪造为历史发布时间。包内 ZIP 条目继承原厂日期，不用于排列版本。

| 文件 | 历史文件保存时间（UTC+8） | 大小（字节） |
| :-- | :-- | --: |
| `Ninebot_025C_V26_Dashboard_QEMU_ONLY.bin` | 2026-12-19 10:39:14 | 4,153,810 |

## 本版更新

- 改用 16 / 17 ms 周期交替调度，平均目标约 60 Hz。
- 原厂故障页面退出后恢复自定义页面归属，减少卡在原厂背景的情况。
- 加入仪表版本标识及独立设置区域，调整白条与红光绘制。

## 验证范围与已知限制

60 Hz 是调度目标，模拟器和实车实际帧率不同。设备信息与连接手机入口在此版仍有误判，V28 修正。

本次核对原始文件的 SHA256，并对可直接读取的 ZIP 容器检查 CRC。功能说明依据留存源码、当时的交接和模拟器记录整理，本次未重新运行所有历史功能测试。不同车型、真实蓝牙、全部故障与稳定帧率没有统一实车验收。

## 下载与校验

在本发行页的 **Assets** 中下载对应原始文件和 `SHA256.txt`。文件按原样归档，没有重编译或替换内容。

```text
5ff233901f84ffa6a902d19959f9b7b406f7586d9db34f7d53c927415a5ee253  Ninebot_025C_V26_Dashboard_QEMU_ONLY.bin
```

## 对应版本的模拟器画面

画面来自当时对应构建的模拟器记录，使用模拟数据，不能推断实车帧率。

![V26 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v26/images/preview-1.png)

![V26 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v26/images/preview-2.png)


设计参考 [ampm801031-ux 的米系固件仓库](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware)。独立适配未获得原作者对本测试包的验证或背书。
