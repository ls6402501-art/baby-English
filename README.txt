每日英语跟读（iPhone PWA 网页版）
====================================

包含文件：
- index.html          : 主页面、词库、朗读与切卡逻辑、粘贴加词、分类进度记忆
- service-worker.js   : 离线缓存与版本更新支持（每次发版可更新 CACHE_VERSION）
- manifest.webmanifest: iPhone 添加到主屏幕配置
- icon-192.png        : 桌面图标
- icon.svg            : 矢量图标

使用方式：
1. 将本压缩包解压后覆盖更新到 GitHub 仓库并开启 GitHub Pages（HTTPS）。
2. 在 iPhone Safari 中打开网址，点击“分享” -> “添加到主屏幕”。
3. 以后每次修改代码或词库，记得将 service-worker.js 中的 CACHE_VERSION 递增（如 v4）。
