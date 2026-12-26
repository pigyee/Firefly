---
title: "smartpen2gun"
slug: smartpen2gun
published: 2026-12-25
draft: false
description: "把词典笔变成一把枪的软件！3D 枪模、枪声、振动、抛壳、枪口焰、换弹动画，六种武器任你切换，Android 7.0+ 的词典笔就能玩。"
image: "http://pics.nqh.qzz.io/images/2026/12/4813ac94dc002da5691cd50342514841.png"
status: "published"
tags:
  - Android
  - Kotlin
  - OpenGL ES
  - 词典笔
link:
  - label: "GitHub"
    icon: "fa7-brands:github"
    value: "https://github.com/pigyee/smartpen2gun"
  - label: "下载 APK"
    icon: "material-symbols:download"
    value: "https://github.com/pigyee/smartpen2gun/releases"
lang: "zh_CN"
---

# smartpen2gun

把词典笔变成一把枪的软件！3D 枪模、枪声、振动、抛壳、枪口焰、换弹；拖动画面让枪绕 Y 轴旋转（改变枪口朝向）；开枪时闪光灯跟着闪。

整个项目用纯 Kotlin + OpenGL ES 2.0 从零实现：不依赖 AndroidX，不含任何原生库，所有枪模、贴图、音效都是程序生成的，没有用一个美术资源。一部 Android 7.0+ 的 32 位（armeabi-v7a）词典笔就能装。

## 六把武器

内置 6 种武器，◀ ▶ 随时切换，每把枪的弹药数独立保留：M1911、Python .357（左轮）、MP5、AK-47、M870（霰弹枪）、AWM（栓动狙击枪）。

## 操作方式

| 操作 | 效果 |
| --- | --- |
| 点一下画面 | 开一枪 |
| 横向拖动画面 | 枪绕竖直 Y 轴旋转，枪口朝向跟着变（底部实时显示角度） |
| 按住「开火」 | 按该枪射速连发 |
| 「换弹」/ 打空自动换弹 | 播放换弹动画：拔弹匣 → 插新弹匣 → 上膛（左轮甩弹巢、霰弹枪逐发装填、栓动枪开栓） |
| ◀ ▶ | 切换武器（6 把，弹药数各自独立保留） |
| 「闪光灯」开关 | 开枪时 LED 闪一下（需要相机权限） |
| 「甩动开火」开关 | 甩一下就开火（默认关闭） |

## 技术实现

- **纯 Kotlin（85.7%）**：无 AndroidX、无 Native Library、零第三方依赖
- **OpenGL ES 2.0** 渲染 3D 枪模与枪口焰
- **Python（14.3%）**：程序化生成资源的脚本
- 所有模型、贴图、音效均为程序生成，APK 里没有美术资源
- 最低支持 Android 7.0

## 许可证

本项目基于 MIT 协议开源。
