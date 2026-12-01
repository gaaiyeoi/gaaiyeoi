<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg?v=3">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg?v=3">
    <img src="assets/banner-dark.svg?v=3" alt="gaaiyeoi@github — terminal" width="880">
  </picture>
</p>

<p align="center">
  <a href="#user-content-biff-scheduler"><img alt="biff-scheduler" height="32" src="https://img.shields.io/badge/-biff--scheduler-f0883e?style=flat-square&logo=cloudflareworkers&logoColor=white"></a>
  <a href="#user-content-yab-icons"><img alt="yab-icons" height="32" src="https://img.shields.io/badge/-yab--icons-238636?style=flat-square&logo=gnubash&logoColor=white"></a>
  <a href="#user-content-sanyuan-anki"><img alt="sanyuan-anki" height="32" src="https://img.shields.io/badge/-sanyuan--anki-8957e5?style=flat-square&logo=anki&logoColor=white"></a>
  <a href="#user-content-linglass-pro"><img alt="Linglass-Pro" height="32" src="https://img.shields.io/badge/-Linglass--Pro-3178c6?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="#user-content-gists"><img alt="gists" height="32" src="https://img.shields.io/badge/-gists-6e7681?style=flat-square&logo=github&logoColor=white"></a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="public repos" src="https://img.shields.io/badge/public%20repos-5-238636?style=flat-square">
  <img alt="gists" src="https://img.shields.io/badge/gists-2-8957e5?style=flat-square">
  <img alt="on github" src="https://img.shields.io/badge/on%20github-since%202023-f0883e?style=flat-square">
</p>

## `~/projects`

### biff-scheduler

釜山电影节排片 —— 官方排期拉下来，排成一份能直接导入日历的 `.ics`。

```sh
open https://biff.lcandy.co
```

### yab-icons

Yab 浏览器 17 个图标替换命令，含默认没解锁的那些。换一次图标是这样：

```sh
Y=dev.serafim.fast; killall yab; sleep 1
defaults write $Y appearance.appIcon.unlocked.01-prismatic-frost -bool true
defaults write $Y appearance.appIcon -string 01-prismatic-frost
open -a Yab
```

[全部 17 个 →](https://github.com/gaaiyeoi/yab-icons)

### sanyuan-anki

「三圆词汇」标日中级上 —— 1612 词 / 6470 段音频 / 词级振假名，下载后双击导入 Anki。

```sh
gh release download -R gaaiyeoi/sanyuan-anki -p '*.apkg'
```

### Linglass-Pro

Linglass 的增量改造版：AI 翻译、桌面字幕浮窗、手机字幕屏。

```sh
gh release download -R gaaiyeoi/Linglass-Pro -p '*installer.zip'
```

## `~/gists`

### Change Yab App Icon

换图标命令合集，English / 中文。

[`gist.github.com/gaaiyeoi/7d958cfd`](https://gist.github.com/gaaiyeoi/7d958cfd28eeccce5bbb73bdde110e26)

### BIFF Scheduler

`biff.lcandy.co` 的说明页。

[`gist.github.com/gaaiyeoi/29a99a22`](https://gist.github.com/gaaiyeoi/29a99a22b056fd74b8a1cc320e4174c9)
