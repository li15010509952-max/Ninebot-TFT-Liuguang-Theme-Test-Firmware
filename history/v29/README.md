# V29 · 音乐按键与清晰 R/H 字形

> [!CAUTION]
> **历史测试包 / 预发行。** 本次归档未重新进行实车测试。早期实验包仅供离线研究，不建议刷入车辆。请阅读本版限制，不把新版功能套用到旧版。

## 时间与文件

下表时间为本地历史交付文件的最后保存时间，时区为北京时间 UTC+8，用于说明现存文件的年代。GitHub 的发布及修改时间为本次补档时间，未伪造为历史发布时间。包内 ZIP 条目继承原厂日期，不用于排列版本。

| 文件 | 历史文件保存时间（UTC+8） | 大小（字节） |
| :-- | :-- | --: |
| `Ninebot_025C_V29_Dashboard_QEMU_ONLY.bin` | 2026-12-19 19:49:21 | 4,154,756 |

## 本版更新

- 音乐二级菜单左键上一首、右键下一首、按下播放或暂停。
- 返回保留原来的音乐、导航或设置候选位置。
- R/H 使用实心几何字形，并增强急加速时的白色光条。
- 歌词放大，调整字幕行和封面布局。

## 验证范围与已知限制

H 挡信号在部分车辆仍未覆盖，V31 补读原厂坡道辅助信号。真实手机播控需车辆验证。

本次核对原始文件的 SHA256，并对可直接读取的 ZIP 容器检查 CRC。功能说明依据留存源码、当时的交接和模拟器记录整理，本次未重新运行所有历史功能测试。不同车型、真实蓝牙、全部故障与稳定帧率没有统一实车验收。

## 下载与校验

在本发行页的 **Assets** 中下载对应原始文件和 `SHA256.txt`。文件按原样归档，没有重编译或替换内容。

```text
2292ae74734a46e1fdd6791597d813facb6dcd9535f6880746ac379ca36590a9  Ninebot_025C_V29_Dashboard_QEMU_ONLY.bin
```

## 对应版本的模拟器画面

画面来自当时对应构建的模拟器记录，使用模拟数据，不能推断实车帧率。

![V29 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v29/images/preview-1.png)

![V29 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v29/images/preview-2.png)


设计参考 [ampm801031-ux 的米系固件仓库](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware)。独立适配未获得原作者对本测试包的验证或背书。
