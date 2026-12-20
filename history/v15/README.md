# V15 · 菜单隔离、主题记忆与音乐数据

> [!CAUTION]
> **历史测试包 / 预发行。** 本次归档未重新进行实车测试。早期实验包仅供离线研究，不建议刷入车辆。请阅读本版限制，不把新版功能套用到旧版。

## 时间与文件

下表时间为本地历史交付文件的最后保存时间，时区为北京时间 UTC+8，用于说明现存文件的年代。GitHub 的发布及修改时间为本次补档时间，未伪造为历史发布时间。包内 ZIP 条目继承原厂日期，不用于排列版本。

| 文件 | 历史文件保存时间（UTC+8） | 大小（字节） |
| :-- | :-- | --: |
| `Ninebot_025C_V15_Dashboard_QEMU_ONLY.bin` | 2026-12-17 23:48:03 | 4,157,099 |

## 本版更新

- 增加主题选择保存，重启后尝试恢复上次选择。
- 音乐页上下滚动调整音量，避免直接切换到其他二级页面。
- 加入封面读取、两行歌词解析，以及导航页的预留入口。
- 收紧红光进入条件到速度与功率，并调整左侧菜单隐藏和滑出效果。

## 验证范围与已知限制

主题移植仍未等同原版全部页面。导航预留入口不代表已接入 CarPlay。

本次核对原始文件的 SHA256，并对可直接读取的 ZIP 容器检查 CRC。功能说明依据留存源码、当时的交接和模拟器记录整理，本次未重新运行所有历史功能测试。不同车型、真实蓝牙、全部故障与稳定帧率没有统一实车验收。

## 下载与校验

在本发行页的 **Assets** 中下载对应原始文件和 `SHA256.txt`。文件按原样归档，没有重编译或替换内容。

```text
611908431c48144a7ef67c337f5e1a193a2ccb4bbd4b5084920028ba074cbda5  Ninebot_025C_V15_Dashboard_QEMU_ONLY.bin
```

## 对应版本的模拟器画面

画面来自当时对应构建的模拟器记录，使用模拟数据，不能推断实车帧率。

![V15 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v15/images/preview-1.png)

![V15 模拟器画面](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v15/images/preview-2.png)


设计参考 [ampm801031-ux 的米系固件仓库](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware)。独立适配未获得原作者对本测试包的验证或背书。
