# MRT To Go (捷運去哪玩)

[中文](README.md) | **English**

Week 4 assignment for a SwiftUI course. Not sure where to go this weekend? Tap once to draw a random Taipei MRT station and get nearby sights and food.

## Screenshots

| A random station | Draw again | Food and next stop |
| :---: | :---: | :---: |
| <img src="docs/screenshots/mrt_1.jpg" width="240"> | <img src="docs/screenshots/mrt_2.jpg" width="240"> | <img src="docs/screenshots/mrt_3.jpg" width="240"> |

## Features

- Tap the button to draw a random station. Five stations are included, each on a different line: Xiangshan, Taipei City Hall, Jingmei, Taipei Zoo and Xingtian Temple.
- Shows the line, station, a nearby attraction and its photo.
- A food guide with one pick each for breakfast, lunch, afternoon tea, dinner and a drink stand.
- Suggests where to go next.
- Plays that line's arrival jingle.

## Technical notes

- `struct MRT` holds each station's data; stations live in an array and are picked at random.
- `AVPlayer` plays each line's music file (`.m4a`).
- `ZStack` and `ScrollView` lay out the background and info cards.

## How to run

1. Open `MRTtogo.xcodeproj` in Xcode.
2. Pick an iPhone simulator or device.
3. Press Run (⌘R).

## Project structure

```
MRTtogo/
├── MyApp.swift        App entry
├── MRT.swift          Station data model
├── ContentView.swift  Screen, random draw and music playback
└── *music.m4a         Arrival jingles per line
```
