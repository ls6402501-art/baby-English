每日英语跟读（iPhone PWA 网页版 · v8）
==========================================

更新内容：
- 朗读完成后切换到下一张卡片的停留时间缩短至 0.5 秒（500ms）
- 保留 4 档校准语速（默认 1 倍速对应底层 0.8 语速）、单词/例句独立次数、分类进度记忆、竖线 | 粘贴加词与“一键修复缓存与语音”按钮

包含文件：
- index.html          : 完整网页应用
- service-worker.js   : 离线缓存与自动更新支持（当前版本 daily-english-v8）
- manifest.webmanifest: PWA 清单与 iPhone 添加到主屏幕配置
- icon-192.png        : 桌面图标（192x192 PNG）
- icon.svg            : 矢量图标（SVG）
- AI扩词提示词.txt    : 批量生成竖线分隔词条的 AI 提示词模板
- README.txt          : 部署与使用说明
- 修复手机端语音引擎将全大写单词逐字母拼读的问题，优化英文语音筛选与队列唤醒
- 单词显示与粘贴导入改为自然规范大小写，不再强制全部大写
- 修复 runCardCycle 中缺少 waitMs 函数与 speakText 中缺少 getEffectiveRate 函数导致的点击播放无反应
