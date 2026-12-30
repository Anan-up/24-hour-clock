[English](README.md) | [简体中文](README_Simplified_Chinese.md) | [繁體中文](README_Classical_Chinese.md)

# 二十四小時鐘

取 [clock.html](https://github.com/Anan-up/24-hour-clock/releases/latest/download/clock.html) 一檔，以瀏覽器啟之即可用。毋須安裝，雖離線亦可觀時。欲取全帙或覽所更之處，請見 [v0.2 發布頁](https://github.com/Anan-up/24-hour-clock/releases/tag/v0.2)。

指針、數字二鐘並陳，皆以所用裝置之時為準。屏有廣狹，佈局隨之。又以中文載日期、星期，並列時區及其與 UTC 之差（如 `UTC+05:45`）。

## 用法

- **二十四小時制**為初啟之式。時針一晝夜行一周。正午下指十二，子夜上指二十四，數字鐘則示 00:00:00。
- **十二小時制**，盤列一至十二，數字鐘以 AM、PM 別午前、午後。易其制，二鐘俱變。
- **明暗**初隨系統，亦可自行更易。瀏覽器若許存於本機，則所選時制、配色皆可留存。
- **全螢幕**，按之則入，再按則出。瀏覽器無此用者，則隱其鈕。

## 製作之法

以 SVG 繪刻度與數字，與 CSS 所製之針同縮放。秒針之徐行，由瀏覽器掌之，JavaScript 每秒依裝置之時校之。若啟「減少動態效果」，則秒針一秒一進。頁隱則暫止，復見則即校其時。

![案影](24-hour-clock.png)

## 版權

[MIT](LICENSE)
