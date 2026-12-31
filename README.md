# bai-dixi

**写代码，把重复的事交给机器。**

关注：LLM Agent 工具链 · Local-first 系统 · 数据采集与校验

---

## 关于我

- 2027 届 · 统计学本科 · 求职方向：软件开发 / 软件测试
- 主力 Python；做过 Java 全栈（Spring Boot + Vue 3）与数据采集自动化
- 日常用 Claude Code / Codex CLI 等 Agent 工具辅助开发与验证

## 项目

### [local-first-agent](https://github.com/bai-dixi/local-first-agent) · 个人 AI 自动化工作台

四层 Local-first 架构（调度 / 工具 / 记忆 / 数据）—— MCP 工具层 + 上下文工程 + 定时任务。

`Python` · `SQLite` · `MCP` · `Shell`

### [ocr-pipeline](https://github.com/bai-dixi/ocr-pipeline) · OCR 数据采集与校验流水线

端到端：滚动截图 → OCR → 结构化解析 → 多轮去重 → 落库；三道质量校验 + 断言验收。

`Python` · `百度 OCR` · `Pillow` · `openpyxl`

### [win-desktop-mcp](https://github.com/bai-dixi/win-desktop-mcp) · Windows 桌面控制 MCP 服务

基于 MCP 协议封装 18 个桌面自动化工具：截图 / OCR / 文本定位 / 键鼠 / 剪贴板。

`Python` · `Bun` · `MCP` · `Win32 API`

### [law-firm-case](https://github.com/bai-dixi/law-firm-case) · 律师事务所案件管理系统

Spring Boot + Vue 3 全栈；状态机流转、JWT 鉴权、7 张表 / 11 项接口。

`Java` · `Spring Boot` · `Vue 3` · `MySQL`

---

## 技术栈

- **语言**：Python（主力）· Java · JavaScript · Shell · SQL（SQLite / MySQL）
- **AI 工程**：MCP · Prompt Engineering · Function Calling · 上下文工程

---

> 用数据和对照实验验证结论；改前备份，改后校验。
