# 流光 V36 · 设置直调、音乐与分段能耗

> [!CAUTION]
> **025C 预发行，未经实车测试。** 模拟器画面使用模拟输入。

## 本版更新

- 实时功率图的顶部刻度使用「红光触发功率」设置，曲线按同一尺度缩放。右上角的仪表设置箭头改为向右。
- 仪表设置用上下选项、左右调整，修改即时生效并自动保存，无需确认。25 km/h 显示上限默认关闭。开启后，流光主页和二级菜单中的速度读数最高显示 25 km/h，关闭后恢复正常显示。该功能只调整显示，车辆实际速度、控制和统计数据保持原样。旧版超速提示状态不会自动启用新上限。
- 音乐文字按一行宽度调节字号，对字形边缘做抗锯齿，并将歌名稍微下移。主菜单高亮音乐时可直接用左键切上一首、右键切下一首。
- 未打开二级菜单时按返回键，主菜单高亮回到主页。关闭二级菜单时保留当时的选项。
- 主页二级菜单显示原厂行驶小计。向右看能耗，向左回实时功率。能耗曲线按每 1 km 记录一个估算点，使用上报的正向功率和总里程，不扣除动能回收。满一段后出点，保留最近 12 段，本次开机内有效。

## 文件与验证

- 构建交付文件时间为 **2026-12-20 21:25:23 UTC+8**。
- 模拟器验证覆盖左右切歌命令、返回焦点、设置自动保存和重启恢复、25 km/h 上限打开与关闭、长短歌词、功率刻度与能耗点。切歌验证到仪表发出命令，手机回应和能耗精度待实车验证。
- 在发行页 Assets 下载 BIN 和 `SHA256.txt`。

```text
066cb3a9706bd4c55bcd43711d38dd20744013f517edc2d5589130e77d02f265  Liuguang_025C_V36_QEMU_ONLY.bin
```

## 模拟器画面

![无需确认的仪表设置](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v36/images/settings.png)

![短句歌词](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v36/images/short.png)

![自适应长句歌词](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v36/images/long.png)

![功率刻度与小计里程](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v36/images/power.png)

![每公里能耗曲线](https://raw.githubusercontent.com/li15010509952-max/Ninebot-TFT-Liuguang-Theme-Test-Firmware/internal-testing/history/v36/images/energy.png)

