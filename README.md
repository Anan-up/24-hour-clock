<p align="center">
  <img width="100%" src="https://repository-images.githubusercontent.com/1345345016/98a46595-077f-4de9-b5bc-b63a01dc1b8b" alt="24-Hour Clock · Anan Island pixel art">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Built%20with-HTML-32699a?style=flat-square&amp;labelColor=1e3553" alt="Built with · HTML">
  <img src="https://img.shields.io/badge/Dial-12h%20or%2024h-137768?style=flat-square&amp;labelColor=1e3553" alt="Dial · 12h or 24h">
</p>

<p align="center">
  <strong><a href="https://game.anan666.cn/24-hour-clock/">Try it</a> · <a href="#user-content-guide">Guide</a> · <a href="clock.html">Source</a> · <a href="LICENSE">License</a> · <a href="https://github.com/Anan-up#user-content-01-studio">Anan Island</a></strong><br>
  <sub>English · <a href="README_Simplified_Chinese.md">Simplified Chinese</a> · <a href="README_Classical_Chinese.md">Traditional Chinese</a></sub>
</p>

> **Reading the dial** · In 24-hour mode the hour hand makes one turn per day. At noon it points straight down to 12. At midnight it points straight up to 24, and the digital clock reads 00:00:00.

<a name="guide"></a>

# 24-Hour Clock

Download [clock.html](https://github.com/Anan-up/24-hour-clock/releases/latest/download/clock.html) and open it in a browser. The entire clock runs offline in one file, with no installation, build step or external dependencies. See the [v0.2 release](https://github.com/Anan-up/24-hour-clock/releases/tag/v0.2) for the ZIP bundle and release notes.

The dial and digital display show your device’s local time. The layout adapts to narrow screens and shows the date and weekday in Chinese, along with the device’s time zone and UTC offset (for example, `UTC+05:45`).

## Controls

- **Time format** defaults to 24 hours (24 小时). Choose 12 小时 to switch the dial to 1–12 and show AM or PM on the digital clock.
- **Appearance** follows your system theme until you choose light or dark. When browser storage is available, the clock remembers your time format and theme.
- **Fullscreen** enters or exits fullscreen. This control appears only in browsers that support it.

## How it works

The SVG markings and numerals scale with the CSS hands. The browser animates the second hand smoothly while JavaScript checks the device clock once a second. With reduced motion enabled, the second hand advances in whole seconds. Updates pause when the page is hidden and resume at the current time when you return.

![project-screenshot](24-hour-clock.png)

## License

[MIT](LICENSE)
