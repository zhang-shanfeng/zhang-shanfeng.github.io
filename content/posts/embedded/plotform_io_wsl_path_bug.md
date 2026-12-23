---
title: 'WSL 遇到无法在 PlotformIO Home 页面打开项目、识别项目路径、创建项目路径为 \ 的解决办法'
date: '2026-12-23T21:20:42+08:00'
draft: false
lastmod: '2026-12-23T21:20:42+08:00'

categories: ['嵌入式开发']
tags: ['PlotformIO', 'WSL2', '路径错误']
slug: "plotform_io_wsl_path_bug"
cover: "/images/posts/pexels-mehmetakifarts-37330367.jpg"
nolastmod: true
showtoc: true
comments: true
math: false
---

分享一个解决 `WSL` 遇到无法在 `PlotformIO Home` 页面打开项目、识别项目路径、创建项目路径为 `\` 的解决办法。

<!--more-->

解决的办法来源与 ：[https://github.com/platformio/platformio-home/issues/2316#issuecomment-1151332626](https://github.com/platformio/platformio-home/issues/2316#issuecomment-1151332626)

下面是解决问题的代码：

> So ive long forgotten how I originally did this, but I came back to it and ended up editing the file at /home/$USER/.platformio/packages/contrib-piohome/main.*********.min.js . I then searched the code for "\":"/" and replaced that with "/":"/" . Very unorthodox, but it worked for me this time around.

**@unsplorer, you are a genius! This solved my problem after hours of trying to find the reason for the "Invalid Params" issue I was receiving on WSL 2 with a Devcontainer setup. As a temporary fix, I created a bash command to automate the steps post-installation.**

```bash
#!/bin/bash
cd /home/$USER/.platformio/packages/contrib-piohome/
find . -maxdepth 1 -name "main*" -exec sed -i 's#"\\\\":"/"#"/":"/"#g' {} +
```

This should be added as a setting for PlatformIO IDE so that users can decide to use \ on windows or / on Linux
