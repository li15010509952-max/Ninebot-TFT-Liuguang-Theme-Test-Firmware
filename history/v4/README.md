# V4 · 点击穿透与车速诊断实验

> [!CAUTION]
> **历史测试包 / 预发行。** 本次归档未重新进行实车测试。早期实验包仅供离线研究，不建议刷入车辆。请阅读本版限制，不把新版功能套用到旧版。

## 时间与文件

下表时间为本地历史交付文件的最后保存时间，时区为北京时间 UTC+8，用于说明现存文件的年代。GitHub 的发布及修改时间为本次补档时间，未伪造为历史发布时间。包内 ZIP 条目继承原厂日期，不用于排列版本。

| 文件 | 历史文件保存时间（UTC+8） | 大小（字节） |
| :-- | :-- | --: |
| `Ninebot_TFT_025C_red_edge_25ms_v4_clickthrough_candidate.bin` | 2026-12-12 14:52:08 | 4,014,152 |
| `Ninebot_TFT_025C_red_edge_25ms_v4_speed_only_DIAGNOSTIC.bin` | 2026-12-12 18:02:05 | 4,014,136 |

## 本版更新

- 归档 v4_clickthrough_candidate。
- 同时保留 v4_speed_only_DIAGNOSTIC，只用于车速显示路径诊断，不具备完整主题功能。

## 验证范围与已知限制

DIAGNOSTIC 为专门的诊断构建，不能作为日常仪表固件。未找到逐版实车验收。

本次核对原始文件的 SHA256，并对可直接读取的 ZIP 容器检查 CRC。功能说明依据留存源码、当时的交接和模拟器记录整理，本次未重新运行所有历史功能测试。不同车型、真实蓝牙、全部故障与稳定帧率没有统一实车验收。

## 下载与校验

在本发行页的 **Assets** 中下载对应原始文件和 `SHA256.txt`。文件按原样归档，没有重编译或替换内容。

```text
9b0f40a0bf1d27e481a57393389aad8eb6b2c5cf6709f36308a5dbb19777430a  Ninebot_TFT_025C_red_edge_25ms_v4_clickthrough_candidate.bin
b257e79fdc653a91b87ead992ebb090c5558363d36462b3f0173cf62d89836f3  Ninebot_TFT_025C_red_edge_25ms_v4_speed_only_DIAGNOSTIC.bin
```

本版未找到能可靠对应最终交付文件的截图，因此未使用其他版本的画面替代。

设计参考 [ampm801031-ux 的米系固件仓库](https://github.com/ampm801031-ux/ninebot-tft-miui-firmware)。独立适配未获得原作者对本测试包的验证或背书。
