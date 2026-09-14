# 水杉输入法 · Windows

一款开源、自由的 Windows 输入法，面向 Windows 10 / Windows 11，采用纯 [TSF](https://learn.microsoft.com/windows/win32/tsf/text-services-framework) 方案。支持中文（全拼 / 双拼 / 五笔）与日文输入，内置云联想、AI 联想、语音输入、候选翻译、词库管理等能力。

> 本项目现在及未来都会保持 **100% 开源**（GPL-3.0）。目前仍处于内测阶段，版本号在 `0.x`，功能与稳定性可能变动。

- 官网：<https://msime.app>
- 用户文档：<https://msime.app/docs/>
- 下载：[Releases](https://github.com/metasequoiaime/MSIME-Windows/releases) · [官网下载页](https://msime.app/download/)
- 交流：Telegram [msimegroup](https://t.me/msimegroup) · QQ 群 `829919142`

## 快速开始

1. 从 [官网下载页](https://msime.app/download/) 或 [Releases](https://github.com/metasequoiaime/MSIME-Windows/releases) 下载安装包。
2. 双击安装，按向导完成。安装器会自动把水杉加入输入法列表。
3. 用 `Win + 空格`（或 `Ctrl + Shift`）切换到水杉输入法。

安装后如果切换不过去、Server 反复退出或设置窗口一闪即关，多半是缺少 **Visual C++ 2015–2022 Redistributable（x64）**，处理办法见 **[[常见问题|FAQ]]**。

## Wiki 导航

| 页面 | 内容 |
|---|---|
| **[[安装指南\|Installation]]** | 环境要求、下载渠道、安装步骤 |
| **[[快速上手\|Getting-Started]]** | 首次使用、切换、基本操作 |
| **[[功能与配置\|Configuration]]** | 输入方案、辅助码、AI/云联想、语音、词库等详解 |
| **[[常见问题\|FAQ]]** | 安装、候选窗、手写等疑难排查 |
| **[[更新日志\|Changelog]]** | 版本发布与频道说明 |
| **[[参与贡献\|Contributing]]** | 如何参与开发、文档、词库、本地化 |

## 功能一览

- **中文输入**：全拼、双拼（小鹤 / 自然码 / 首道 / 微软）、86 五笔；拼音方案支持辅助码。
- **日文输入**：罗马字方案，平/片假名与日语词库候选；中文下可用临时日语（R 模式）。
- **智能候选**：谷歌云候选、AI 联想（DeepSeek / OpenAI / SiliconFlow / Groq）、候选翻译。
- **混合输入**：中英混输、emoji / 颜文字混输、独立英文候选模式。
- **语音输入**：豆包流式识别，OpenAI / SiliconFlow / Groq 转写，可选文本润色。
- **实用工具**：手写识别、屏幕键盘、悬浮工具栏、剪贴板历史、快捷短语、日期时间、Unicode / Emoji / 颜文字。
- **词库管理**：全拼 / 五笔 / 英文词库查询、新增、批量导入导出。
- **多皮肤**：Fluent、微信绿、石墨 Graphite、杨柳青 Willow green，均支持深色 / 浅色。

## 其他平台

- macOS 与 iOS：[MSIME-Apple](https://github.com/metasequoiaime/MSIME-Apple)
- Linux：[MSIME-Linux](https://github.com/metasequoiaime/MSIME-Linux)

---

> 本 Wiki 与 [官网用户文档](https://msime.app/docs/) 内容可能重叠。官网文档按设置窗口的实际布局组织、更新更及时；两处不一致时**以官网文档为准**。
