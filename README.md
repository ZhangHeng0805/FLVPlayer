# FLVPlayer

一个基于 [flv.js](https://github.com/bilibili/flv.js) 的 FLV 播放与录制页，单文件页面，纯静态部署。播放本地 FLV 或在线 FLV 地址，顺手支持录制成 MP4、截取视频帧、断流自动重连。

在线演示：[https://zhangheng0805.github.io/FLVPlayer/](https://zhangheng0805.github.io/FLVPlayer/)

![FLV 播放器](img/preview.png)

## 功能

- **本地文件 / 在线地址**：本地选 `.flv` 文件直接播放，或填 FLV URL 在线播放（需要服务端允许 CORS）
- **规格栏**：播放后实时显示分辨率、帧率、码率、时长；直播流时长显示为「直播」
- **录制**：把当前画面录成 MP4（浏览器支持时），单段满 10 分钟或 250MB 自动分段续录；切到后台会先把当前段落盘，回到页面接着录
- **截帧**：随时截取当前画面，快照列在播放器下方，可单独下载
- **看门狗**：监控缓冲和卡顿，断流自动重连，缓冲阈值按码率动态计算
- **保持常亮**：录制时申请 Wake Lock，避免息屏中断

## 地址参数

```text
https://zhangheng0805.github.io/FLVPlayer/?shared=https://example.com/live.flv
https://zhangheng0805.github.io/FLVPlayer/?shared=<base64 编码后的地址>
```

`shared` 参数支持明文和 base64 两种写法，页面会自动切到「在线视频」页签并开始播放。HTTPS 页面里如果给的是 `http://` 地址，播放前会自动升级成 `https://`。

## 环境要求

- 浏览器需支持 Media Source Extensions（MSE），推荐 Chrome / Edge / Firefox
- 视频编码 H.264，音频编码 AAC 或 MP3
- 在线播放要求源站允许跨域（CORS）
- 录制依赖 `MediaRecorder`：支持 MP4 的浏览器直接出 `.mp4`，不支持的会回退到 `.webm`
- 录制期间请保持页面在前台、屏幕常亮；切后台会断一段，锁屏或进程被回收会丢数据

## 目录结构

```text
index.html                页面本体，样式与脚本都内联在这一个文件里
js/flv.min.js             flv.js 运行时
js/tailwindcss-3.4.17.js  Tailwind（本地内置，不依赖 CDN）
css/  fonts/              Font Awesome 4.7
img/                      图标与预览图
```

## 部署

纯静态，直接把这个目录丢到 GitHub Pages、Gitee Pages 或任意静态托管即可，不需要任何构建和后台。本地调试起个静态服务器（`python -m http.server`）打开就行，用 `file://` 打开会因为字体和脚本的跨域限制出问题。

## 说明

- 播放器只处理 FLV 容器 + H.264/AAC，不做转码，播放不了的源请先用 FFmpeg 转一遍
- 页面同样带了主项目的地址解析逻辑，嵌入到监控系统里时可以和其它页面共用后端地址参数