# 捷運去哪玩

**中文** | [English](README.en.md)

SwiftUI 課程第 4 週作業。不知道週末去哪？按一下，隨機抽一個臺北捷運站，帶你去附近的景點和美食。

## 畫面

| 隨機抽到一站 | 換一站再抽 | 美食與下一站 |
| :---: | :---: | :---: |
| <img src="docs/screenshots/mrt_1.jpg" width="240"> | <img src="docs/screenshots/mrt_2.jpg" width="240"> | <img src="docs/screenshots/mrt_3.jpg" width="240"> |

## 功能

- 按下按鈕隨機抽出一站，目前收錄 5 站，各在不同路線：象山站、市政府站、景美站、動物園站、行天宮站。
- 顯示路線、站名、附近景點與照片。
- 「順遊周邊美食指南」：早餐、午餐、下午茶、晚餐、手搖飲料各推薦一家。
- 推薦下一站可以順便去哪裡。
- 播放該路線的進站音樂。

## 技術重點

- `struct MRT` 整理每一站的資料，用陣列存放並隨機取用。
- `AVPlayer` 播放各路線的音樂檔（`.m4a`）。
- `ZStack`、`ScrollView` 排出底圖與資訊卡。

## 如何執行

1. 用 Xcode 打開 `MRTtogo.xcodeproj`。
2. 選一台 iPhone 模擬器或實機。
3. 按 Run（⌘R）。

## 專案結構

```
MRTtogo/
├── MyApp.swift        App 入口
├── MRT.swift          車站資料結構
├── ContentView.swift  畫面、隨機抽站與音樂播放
└── *music.m4a         各路線進站音樂
```
