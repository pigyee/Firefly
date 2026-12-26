---
title: "Kirisame"
slug: kirisame
published: 2026-12-26
draft: false
description: "一个原生运行在 Linux 桌面上的 galgame 游戏库，支持 KiriKiri / ONScripter 两大引擎，GTK4 界面。"
image: "https://raw.githubusercontent.com/pigyee/Kirisame/main/docs/library.png"
status: "published"
tags:
  - Linux
  - GTK4
  - Galgame
  - KiriKiri
  - ONScripter
link:
  - label: GitHub
    icon: fa7-brands:github
    value: https://github.com/pigyee/Kirisame
  - label: Releases
    icon: ""
    value: https://github.com/pigyee/Kirisame/releases
lang: ""
---

# Kirisame

![Kirisame 图标](https://raw.githubusercontent.com/pigyee/Kirisame/main/resources/icons/kirisame.png)

一个原生运行在 Linux 桌面上的 galgame 游戏库，支持 KiriKiri（krkr）与 ONScripter（ons）两大引擎，使用 GTK4 界面。

## 项目简介

Kirisame 内置两个游戏引擎运行时：[Kirikinux2](https://github.com/Comet387/Kirikinux2) 与 [OnscripterYuri](https://github.com/YuriSizuku/OnscripterYuri)。界面与功能参考 ReinaManager，播放器以子进程方式启动，做到引擎零改动。

## 功能特性

- **游戏库**：封面网格展示，支持搜索、排序与按游玩状态过滤。
- **引擎自动识别**：添加游戏时自动检测 KiriKiri / ONS 特征文件（如 nscript.dat、arc.nsa 等），并在详情页展示。
- **VNDB 元数据补全**：自动获取封面、名称、介绍、评分、开发商、发售日与标签。
- **游玩时长统计**：自动记录游玩时长，统计页展示总量与每游戏榜单。
- **WebDAV 云存档**：支持 Nextcloud、坚果云、InfiniCLOUD 等服务，游戏退出后可自动上传存档。
- **主题切换**：跟随系统 / 浅色 / 深色三种模式。

## 截图

![游戏库](https://raw.githubusercontent.com/pigyee/Kirisame/main/docs/library.png)

![游玩记录](https://raw.githubusercontent.com/pigyee/Kirisame/main/docs/record.png)

## 安装

从 [Releases](https://github.com/pigyee/Kirisame/releases) 页面下载最新版本，提供 Flatpak、AppImage、pacman、deb、rpm 五种安装包。

目前只提供 x86_64 版本，其他架构需要自行编译。未来计划上架 Flathub。

## 从源码构建

在 Debian/Ubuntu 上：

```sh
./scripts/linux/install-deps-debian.sh
./scripts/linux/build.sh -DCMAKE_BUILD_TYPE=Release
./build/linux/bin/kirisame
```

构建脚本会自动下载 Cocos2d-x 3.17.2 等依赖，必要时还会编译一份私有的 FFmpeg 4.4.5。完整的构建选项、打包方法和测试说明见 [构建与打包](https://github.com/pigyee/Kirisame/blob/main/docs/building.md)。

## 文档

- [构建与打包](https://github.com/pigyee/Kirisame/blob/main/docs/building.md)
- [Linux 移植说明](https://github.com/pigyee/Kirisame/blob/main/docs/linux-port.md)：架构、启动流程、桌面界面、崩溃报告和环境变量
- [插件](https://github.com/pigyee/Kirisame/blob/main/docs/plugins.md)：内置插件和脚本调试工具
- [XP3 提取工具](https://github.com/pigyee/Kirisame/blob/main/tools/README.md)

## Star History

![Star History Chart](https://api.star-history.com/chart?repos=pigyee/kirisame&type=date&legend=top-left)
