# Hi, I'm tingke

8 年端上开发：3 年 iOS，5 年 Web，大部分时间在写业务代码。2026 年开始，把业务里反复踩的坑一个个做成工具——原型文件没法预览、接口联调要改代码、Office 文件在笔记里打不开、PPT 要按业务字段排版、页面挂了没人知道——于是有了下面这些项目。

## 作品

| 项目 | 一句话 | 技术亮点 | 状态 |
| --- | --- | --- | --- |
| **[vue-ppt](https://github.com/tingke/vue-ppt)** | Vue 2 / Vue 3 通用的 PPT 编辑器组件库，业务字段可直接混排进幻灯片 | 框架无关 `core` + Vue 2.6 / 2.7 / 3 同构组件；ProseMirror 富文本内核；拖拽吸附、标尺参考线、撤销重做；pnpm monorepo | npm `@tthappy/ppt-*`，月下载 ~850 · [在线 Demo](https://tingke.github.io/vue-ppt/) |
| **[obsidian-any-viewer](https://github.com/tingke/obsidian-any-viewer)** | 在 Obsidian 笔记里直接预览 docx / xlsx / pptx / html / csv | 自定义 `![[file#fragment\|WxH]]` 嵌入语法；docx 大纲、文内搜索、阅读位置记忆；GitHub Actions 自动构建 + 构建溯源 | 8 个 Release，v0.6.1 · [文档](https://tingke.github.io/obsidian-any-viewer/) |
| **[skill-deck](https://github.com/tingke/skill-deck)** | 本地 AI Skill 管理器：一套能力库按需接线到 Claude / Codex / Cursor 等 Agent | Tauri 2 + React + Rust + SQLite；Skill 安全体检引擎；Agent 注册表与冲突识别；三平台签名 Release | v0.0.5 · Windows / macOS / Linux 安装包 |
| **[tk-monitor](https://github.com/tingke/tk-monitor)** | 轻量前端监控 SDK：错误、接口、性能、行为 | 零框架依赖 ~10KB gz；sendBeacon 批量队列、错误去重、会话采样；changesets 自动发版 | npm `tk-monitor` |
| **[rp-viewer](https://github.com/tingke/rp-viewer)** | 不打开 Axure 也能预览 `.rp` 原型文件 | 纯浏览器解码 RP 9 / 10 / 11 二进制（gzip + LZ4 manifest + 对象图），零后端 | [在线使用](https://tingke.github.io/rp-viewer/) |

更多小工具：[tk-image-grab](https://github.com/tingke/tk-image-grab)（图片批量下载扩展）· [tk-wx-reader](https://github.com/tingke/tk-wx-reader)（公众号阅读增强）· [quick-mock](https://github.com/tingke/quick-mock)（接口 Mock 扩展）· [dosn](https://github.com/tingke/dosn)（博客）

## 我关注的方向

- **画布与编辑器**：拖拽几何、对齐吸附、标尺参考线、快捷键系统、撤销 / 重做
- **富文本**：ProseMirror schema 与快捷键、白名单过滤、业务字段 tag 混排
- **文件格式**：浏览器端解析 docx / xlsx / pptx / Axure `.rp`，大文档分批渲染
- **工程化**：monorepo、Vue 2 → 3 同构、CI 自动发版（GitHub Actions / changesets）、构建溯源

## 技术栈

Vue 2 / 3 · TypeScript · Vite · ProseMirror · Tauri · React · Rust · WXT（浏览器扩展）· GitHub Actions

## 来时路

- 2017–2020：iOS（ObjC）。仓库列表里那些 iOS fork 是那几年的书签；LK* 组件是这个时期自己写的，已归档
- 之后转到 Web（Vue），大部分时间在写业务代码
- 2026：开始把踩过的坑做成工具——就是上面那些

## 联系

📍 Wuhan, China · 欢迎交流组件库设计、编辑器架构、Obsidian 插件开发——直接开 Issue。
