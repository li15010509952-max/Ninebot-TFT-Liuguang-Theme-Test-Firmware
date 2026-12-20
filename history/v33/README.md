# V33 · P 挡转场、加速度白条与高功率阈值

> [!CAUTION]
> **历史测试包 / 预发行。** 本次归档未重新进行实车测试。早期实验包仅供离线研究，不建议刷入车辆。请阅读本版限制，不把新版功能套用到旧版。

## 时间与文件

下表时间为本地历史交付文件的最后保存时间，时区为北京时间 UTC+8，用于说明现存文件的年代。GitHub 的发布及修改时间为本次补档时间，未伪造为历史发布时间。包内 ZIP 条目继承原厂日期，不用于排列版本。

| 文件 | 历史文件保存时间（UTC+8） | 大小（字节） |
| :-- | :-- | --: |
| `Liuguang_025C_V33_QEMU_ONLY.bin` | 2026-12-20 14:43:01 | 4,164,835 |

## 本版更新

- P 挡加入二级菜单展开及收起动画。
- 白条流动速度随加速度变化，数量随车速变化，匀速后平缓回落。
- 15 kW 之后增加 25、35、45、55、65、75、85、95、100 kW 阈值，并修正高功率数据读取。
- 设置加入 25 km/h 超速提示开关，保留真实速度显示。

## 验证范围与已知限制

该选项是超速提示，不是把车速读数封顶为 25。高功率能否触发取决于车辆真实上报范围。原厂自定义键菜单已在固件中找到，未强制开启车辆能力标志。

本次核对原始文件的 SHA256，并对可直接读取的 ZIP 容器检查 CRC。功能说明依据留存源码、当时的交接和模拟器记录整理，本次未重新运行所有历史功能测试。不同车型、真实蓝牙、全部故障与稳定帧率没有统一实车验收。

## 下载与校验

在本发行页的 **Assets** 中下载对应原始文件和 `SHA256.txt`。文件按原样归档，没有重编译或替换内容。

```text
83f1580a5f2dc51774624e240da3c07396fce00a2716fedccce47f9a2eb13576  Liuguang_025C_V33_QEMU_ONLY.bin
```

## 对应版本的模拟器画面

画面来自当时对应构建的模拟器记录，使用模拟数据，不能推断实车帧率。

![V33 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v33/images/preview-1.png)

![V33 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v33/images/preview-2.png)


设计参考 [ampm801031-ux 的米系固件仓库](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware)。独立适配未获得原作者对本测试包的验证或背书。
