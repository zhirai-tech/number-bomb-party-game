[English](README.md) | [简体中文](README.zh-CN.md) | [Personal Website](https://zhirai.cloud)

# Number Bomb Party Game

A Windows desktop party game built with Tauri and Rust.

**Status:** BETA · **Latest release:** [v1.0.0](https://github.com/zhirai-tech/number-bomb-party-game/releases/tag/v1.0.0)

![Number Bomb start screen](screenshots/menu.jpg)

![Number Bomb 1–100 board](screenshots/game-board.jpg)

## Download

Download the Windows executable from [GitHub Releases](https://github.com/zhirai-tech/number-bomb-party-game/releases/tag/v1.0.0). The repository also keeps a packaged backup at `程序/数字炸弹.exe`.

## Usage

1. Run the Windows executable and choose Number Bomb or the Wheel.
2. Set the number range and the number of players (1–8), then start the game.
3. The board supports the 1–30, 1–50 and 1–100 modes; player names can be entered or captured with screen OCR.

## Features
- Number Bomb modes: 1–30, 1–50, 1–100; fixed 10-cell rows.
- Wheel with 12/24/48/all sectors and player ownership.
- 1–8 players with editable names.
- Screen OCR for player names using Windows.Media.Ocr.
- Offline WinRT speech with multiple voices and adjustable rate.
- Packaged Windows program included in the repository backup.

## Build
```powershell
cd 源码/src-tauri
cargo build --release
```

## Platform
Windows desktop only. No web version.

## License
MIT License. Retain LICENSE and NOTICE when redistributing. Third-party components remain under their own licenses.

---

## Author & Contact

**ZHIRAI · 智睿科技 · 独立开发者**

- Personal website: [zhirai.cloud](https://zhirai.cloud)
- GitHub: [github.com/zhirai-tech](https://github.com/zhirai-tech)
- Technical support: [xtang3125@gmail.com](mailto:xtang3125@gmail.com)
- Business / cooperation: [zhirai@zhirai.cloud](mailto:zhirai@zhirai.cloud)
- Slogan: *Build Ideas Into Reality / 把想法变成现实*
- Copyright: © 2026 ZHIRAI. All Rights Reserved.
