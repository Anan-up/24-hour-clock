[English](README.md) | [简体中文](README_Simplified_Chinese.md) | [繁體中文](README_Classical_Chinese.md)

# 24 小时时钟

下载 [clock.html](https://github.com/Anan-up/24-hour-clock/releases/latest/download/clock.html)，用浏览器打开即可离线使用，无需安装或构建。完整压缩包和更新说明见 [v0.2 发布页](https://github.com/Anan-up/24-hour-clock/releases/tag/v0.2)。

表盘和数字时钟同步显示设备的本地时间，布局随屏幕宽度调整。页面还显示中文日期、星期、设备时区和 UTC 偏移量（如 `UTC+05:45`）。

## 如何使用

- 默认使用 **24 小时制**。时针每天走一圈，正午指向下方的 12，午夜指向上方的 24，此时数字时钟显示 00:00:00。
- 选择 **12 小时制**，表盘会变为 1 至 12，数字时钟也会同步切换，用 AM、PM 区分上下午。
- **外观**默认跟随系统，也可以手动切换浅色和深色。浏览器允许本地存储时，时钟会记住所选的时制和配色。
- **全屏**按钮可进入或退出全屏。浏览器不支持全屏时，按钮会自动隐藏。

## 实现方式

表盘用 SVG 绘制刻度和数字，用 CSS 绘制指针，两者随屏幕尺寸等比例缩放。浏览器负责秒针的平滑动画，JavaScript 每秒按设备时间校准一次。开启系统的“减少动态效果”后，秒针每秒走一格。页面隐藏时暂停更新，重新显示时立即校时。

![项目截图](24-hour-clock.png)

## 许可证

[MIT](LICENSE)
