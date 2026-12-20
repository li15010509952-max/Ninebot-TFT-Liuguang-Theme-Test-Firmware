# V10 · 完整与精简模拟器版

> [!CAUTION]
> **历史测试包 / 预发行。** 本次归档未重新进行实车测试。早期实验包仅供离线研究，不建议刷入车辆。请阅读本版限制，不把新版功能套用到旧版。

## 时间与文件

下表时间为本地历史交付文件的最后保存时间，时区为北京时间 UTC+8，用于说明现存文件的年代。GitHub 的发布及修改时间为本次补档时间，未伪造为历史发布时间。包内 ZIP 条目继承原厂日期，不用于排列版本。

| 文件 | 历史文件保存时间（UTC+8） | 大小（字节） |
| :-- | :-- | --: |
| `V10_QEMU_full.bin` | 2026-12-13 21:04:52 | 4,569,048 |
| `V10_Slim_QEMU_ONLY.bin` | 2026-12-14 01:07:40 | 4,330,528 |

## 本版更新

- 恢复修改界面和原厂仪表的双向切换及返回键五连按入口。
- 加入通知详情、天气、日期与星期、原厂设置入口和底部条形电量。
- 保留 Full 与 Slim 两种包。Slim 压缩字库，减小包体并改变字形边缘灰阶。

## 验证范围与已知限制

安装容量问题在本阶段尚未解决。历史交接记录的 Full / Slim XIP 分别约 7,327,748 / 6,942,724 字节，远大于后续核对的分区预算。这两包仅供模拟器历史归档。历史通知手势与后续版本不同。

本次核对原始文件的 SHA256，并对可直接读取的 ZIP 容器检查 CRC。功能说明依据留存源码、当时的交接和模拟器记录整理，本次未重新运行所有历史功能测试。不同车型、真实蓝牙、全部故障与稳定帧率没有统一实车验收。

## 下载与校验

在本发行页的 **Assets** 中下载对应原始文件和 `SHA256.txt`。文件按原样归档，没有重编译或替换内容。

```text
4046543a6687107a68ecaa27784696352f51842944752af903da694a399f864b  V10_QEMU_full.bin
1dfff8df165f828526d1d57c3dbf4d912676856c54934f9db3d9af7381badec1  V10_Slim_QEMU_ONLY.bin
```

## 对应版本的模拟器画面

画面来自当时对应构建的模拟器记录，使用模拟数据，不能推断实车帧率。

![V10 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v10/images/preview-1.png)

![V10 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v10/images/preview-2.png)


设计参考 [ampm801031-ux 的米系固件仓库](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware)。独立适配未获得原作者对本测试包的验证或背书。
