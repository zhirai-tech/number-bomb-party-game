# Number Bomb Party Game

Windows party game: number-bomb boards plus a spinning wheel, name capture and offline speech.

<p>
  <a href="https://zhirai.cloud/#work/number-bomb-party-game"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <a href="https://github.com/zhirai-tech/number-bomb-party-game/releases"><img src="https://img.shields.io/badge/version-v1.0.0-2f9e44" alt="version"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> Project page: https://zhirai.cloud/#work/number-bomb-party-game · [Releases](https://github.com/zhirai-tech/number-bomb-party-game/releases) · [中文文档](README.zh-CN.md)

A Windows desktop game for live parties, with number-bomb and spinning-wheel modes in one program.

Player names can be typed or captured from the screen with OCR; announcements use the built-in offline speech engine.

![Number Bomb Party Game](screenshots/game-board.jpg)

## Features

- Number bomb: 1–30 / 1–50 / 1–100, ten cells per row
- Wheel: 12 / 24 / 48 / all sectors, every sector owned by a player
- 1–8 players, rename any time
- Screen OCR name capture (Windows.Media.Ocr)
- Offline speech with multiple voices and adjustable rate

## Requirements

| Item | Requirement |
| --- | --- |
| Platforms | Windows x64 |
| Stack | Tauri / Rust |
| System | Windows desktop (no web build) |
| Runtime | Run the exe directly, nothing to install |
| Building | Rust toolchain (cargo) |

## Install

1. **Download the exe** — Take the Windows binary from the v1.0.0 release; the repository also keeps 程序/数字炸弹.exe.

2. **Start a round** — Pick number bomb or wheel, set the range and player count (1–8), then start.

3. **Build it yourself**

   ```bash
   cd 源码/src-tauri
   cargo build --release
   ```

## Usage

- Skip the build: grab the [release package](https://github.com/zhirai-tech/number-bomb-party-game/releases/download/v1.0.0/number-bomb-windows.exe)
- Runs on: Windows x64

## FAQ

**Q: Can I play in a browser or on a phone?**

No, it is a Windows desktop build only.

**Q: Does speech need a network?**

No, it uses the offline WinRT speech engine.

## Changelog

| Version | Date |
| --- | --- |
| `v1.0.0` | 2026-12-11 |
| `v0.9.0` | 2026-11-20 |

Full history and assets: [Releases](https://github.com/zhirai-tech/number-bomb-party-game/releases).

## Known issues

- Windows desktop only — there is no web or mobile build.

## License

MIT — see [LICENSE](LICENSE).

## Author & Contact

ZHIRAI Studio · <https://zhirai.cloud> · [All works](https://zhirai.cloud/#works)

## More documentation

- [STANDARD.md](STANDARD.md)
- [备份说明.md](备份说明.md)
