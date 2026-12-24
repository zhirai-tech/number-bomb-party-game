# 数字炸弹小游戏

Windows 聚会小游戏：数字炸弹加转盘，能抓名单、能离线播报。

<p>
  <a href="https://zhirai.cloud/#work/number-bomb-party-game"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <a href="https://github.com/zhirai-tech/number-bomb-party-game/releases"><img src="https://img.shields.io/badge/version-v1.0.0-2f9e44" alt="version"></a>
  <img src="https://img.shields.io/badge/license-MIT-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> 项目主页：https://zhirai.cloud/#work/number-bomb-party-game · [更新记录](https://github.com/zhirai-tech/number-bomb-party-game/releases) · [English](README.md)

给聚会现场用的 Windows 桌面小游戏，一个程序里放了数字炸弹和转盘两种玩法。

玩家名单可以直接打字，也可以用屏幕 OCR 从画面里抓；播报用系统自带的离线语音，不联网。

![数字炸弹小游戏](screenshots/game-board.jpg)

## 功能特性

- 数字炸弹：1–30 / 1–50 / 1–100，固定十格一行
- 转盘：12 / 24 / 48 / 全部分区，扇区归玩家所有
- 1–8 人，名字随时可改
- 屏幕 OCR 抓名单（Windows.Media.Ocr）
- 离线语音播报，多音色、可调语速

## 环境要求

| 项 | 要求 |
| --- | --- |
| 支持平台 | Windows x64 |
| 技术栈 | Tauri / Rust |
| 系统 | Windows 桌面（没有网页版） |
| 运行 | 直接跑 exe，不用装运行环境 |
| 自己编译 | 需要 Rust 工具链（cargo） |

## 安装

1. **下载 exe** — 从 Releases 的 v1.0.0 拿 Windows 可执行文件；仓库里也留了一份 程序/数字炸弹.exe。

2. **开一局** — 运行后选数字炸弹或转盘，设号码范围和人数（1–8），开始。

3. **自己编译**

   ```bash
   cd 源码/src-tauri
   cargo build --release
   ```

## 使用

- 不想自己编译：直接下 [发布包](https://github.com/zhirai-tech/number-bomb-party-game/releases/download/v1.0.0/number-bomb-windows.exe)
- 运行环境：Windows x64

## 常见问题

**Q：能在网页或手机上玩吗？**

不行，只做了 Windows 桌面版。

**Q：语音播报要联网吗？**

不用，用的是 WinRT 自带离线语音。

## 更新记录

| 版本 | 日期 | 内容 |
| --- | --- | --- |
| `v1.0.0` | 2026-12-11 | 正式版：转盘加 OCR 抓名单 |
| `v0.9.0` | 2026-11-20 | 语音播报换成 WinRT 离线语音 |

完整记录见 [Releases](https://github.com/zhirai-tech/number-bomb-party-game/releases)。

## 已知问题

- 只有 Windows 桌面版，没有网页或手机版

## 许可

MIT — see [LICENSE](LICENSE).

## 作者与联系

智睿工作室（ZHIRAI Studio）· <https://zhirai.cloud> · [全部作品](https://zhirai.cloud/#works)

## 更多文档

- [STANDARD.md](STANDARD.md)
- [备份说明.md](备份说明.md)
