# 常见问题

## 安装后无法切换到水杉，或设置窗口一闪即关

绝大多数情况是缺少 **Visual C++ 2015–2022 Redistributable（x64）**。

TSF DLL 采用静态 CRT 构建，被加载进宿主进程时不依赖运行库；但 Server 和设置程序是独立的 64 位动态 CRT 程序，缺少运行库时会在启动阶段直接退出。典型表现：切换不到水杉、Server 反复退出、设置窗口打开后立即消失。

**处理办法**：到 [微软官方下载页](https://learn.microsoft.com/zh-cn/cpp/windows/latest-supported-vc-redist?view=msvc-170) 下载 `vc_redist.x64.exe` 安装，然后重启 Windows。

> **x86 与 x64 是两套独立的运行库。** 即使已装较新的 x86 版本，也不能替代这里需要的 x64 版本。若 Windows 事件查看器记录了 `MetasequoiaImeServer.exe` 或 `MetasequoiaImeSettings.exe` 因 `MSVCP140.dll` 或 `VCRUNTIME140.dll` 无法启动，就是这个原因。

此外，如果设置界面无法打开，请确认系统是否缺少 webview2 运行环境，或者确认是否有安装 Edge 浏览器。关于 webview2 运行时环境，可以到[这里](https://developer.microsoft.com/en-us/microsoft-edge/webview2?form=MA13LH&cs=2775290602#download)下载。

## 候选项翻译功能只有部分候选项有翻译展示，短语没有翻译

这个功能需要自己配置 api key。这里建议优先使用小牛翻译。小牛翻译有持续的免费的额度赠送，足够在日常打字过程中使用。

首先，登录小牛翻译的网站，然后进入控制台，

![](https://github.com/user-attachments/assets/2f540577-29af-43c8-82db-c37c253c2607)

接下来，把这里的 API-KEY 和 APIID 填写到设置中，即可生效。

![](https://github.com/user-attachments/assets/e6e4fbae-10ad-4937-8bc1-a881b2ef6af2)

![](https://github.com/user-attachments/assets/64db6109-0a07-486f-860b-d7dad5c6b4f3)

如果不确定填写的配置是否生效，可以点击下面的测试配置的按钮进行测试。

![](https://github.com/user-attachments/assets/9b707358-8f55-41e0-a3e9-0aabf431e527)

## 隐藏工具栏之后，该怎么重新打开设置界面？

可以右键语言栏的中英图标。也可以直接点击应用的图标。

![](https://github.com/user-attachments/assets/e3b1f750-9265-487e-ab2a-198f2c9219a8)

## 为什么我无论如何也找不到调整候选项数量的设置？

请看下面的截图。

![](https://github.com/user-attachments/assets/485ce25c-8914-48b6-aa52-48a10abf775a)


## 如何将翻译出来的英文直接上屏

使用 Ctrl + Enter 快捷键。

## 为什么我按斜杠打不出中文的顿号

当前版本的水杉的中文顿号是通过反斜杠(\)来打出。后续版本可能会支持自定义正斜杠也可以打出中文顿号。

## 可以用中括号翻页吗？

可以的。配置方式如下。

![](https://github.com/user-attachments/assets/f4aae8fa-d73b-404e-a66e-d7edc0c0ac0d)

## 为什么我的输入法切换过来默认总是英文的

这个可以在设置->输入->默认中英文以及中英文状态那里进行设置。

![](https://github.com/user-attachments/assets/699add6e-bc9e-4296-98fa-57963ebcbad1)

## 候选窗的 emoji 可以关闭吗

可以在，在实用功能中可以进行关闭，如下图所示。

![](https://github.com/user-attachments/assets/cf3ea71e-9167-457c-9176-88dae4954aad)

## 如何配置AI辅助的 api？

如果愿意花钱，可以使用 deepseek 的 api。如果想试一下免费模型，可以去[硅基流动](https://cloud.siliconflow.cn/me/models)试用一下他们的免费模型。

这里以 XingChenAGI/Xing4.0-29B 模型为例：

![](https://github.com/user-attachments/assets/192944d8-bc1c-4a25-bcb9-0a643f0a4e96)

![](https://github.com/user-attachments/assets/a93ea171-d7b3-468b-947b-b81fac456d33)

![](https://github.com/user-attachments/assets/dc82204e-ebbf-48f8-9501-619e2ebdcddb)

这里选择 siliconflow 供应商，然后，把模型名称和密钥分别填入，点击测试按钮，测试成功，接下来就可以使用了。

![](https://github.com/user-attachments/assets/f9407f13-2de3-4428-adc6-75ce75f1128a)

## 如何将水杉设置为默认的输入法

https://github.com/user-attachments/assets/3eb4624a-d4fe-4821-8e91-e95a9bf361eb

### 如何把英文键盘也删掉呢

这个时候需要删掉英文语言包，可视个人需要来定。

![](https://github.com/user-attachments/assets/24b895eb-6fbf-4a5a-914e-0348a0fb21ac)

![](https://github.com/user-attachments/assets/a6706d70-5467-44d5-a878-2410e271c92f)

## 如何导入词汇包？

可将自己的词库包的格式整理成水杉支持的格式：

![](https://github.com/user-attachments/assets/af719458-b3c7-4342-8f60-bc4ebee6db33)

## 皮肤是放在了哪个目录？

在皮肤页面，往下翻到外部皮肤那里，可以打开皮肤目录：

![](https://github.com/user-attachments/assets/66121cf2-f9fe-48de-9b03-660f20133459)

## 候选窗始终不出现

先确认已安装 **Microsoft Edge WebView2 Runtime**（在「设置 → 应用 → 已安装的应用」里搜索 WebView2）。当前版本的候选窗由 WebView2 渲染，运行时缺失会导致窗口无法显示。

## 手写识别没有候选结果

需要先在 Windows 中安装「中文手写包」：设置 → 时间和语言 → 语言和区域 → 中文（简体，中国）→ 语言选项 → 手写。

## 云联想 / AI 联想 / 语音没反应

这些是在线功能，需要联网。请确认：网络可用、对应功能已在设置中开启、并已正确填入所需的 API Token 和接口地址。离线时本地输入不受影响。

## 辅助码打了没生效

辅助码只有在前面的拼音 / 双拼编码**完整**时才生效。如果前面的拼音尚未完整，末尾输入的字母会按普通拼音处理。大小写规则见 [[功能与配置|Configuration#辅助码]]。

## 如何反馈问题

在 [Issues](https://github.com/metasequoiaime/MSIME-Windows/issues) 中反馈。为便于定位，请附上：

- 输入法版本号
- Windows 版本（`Win + R` 输入 `winver`）
- 出问题的宿主程序
- 最短复现步骤

与按键、候选窗相关的问题，可在 `%LOCALAPPDATA%\metasequoiaime\config.toml` 的 `[general]` 段设 `tsf_diagnostic_log = true`，复现一次后贴上日志。

> ⚠️ 日志中可能包含你输入的内容，**贴出前请先自行检查**，并注意不要在截图或日志中泄露 API Key 等敏感信息。

## 交流群

- Telegram：<https://t.me/msimegroup>
- QQ 群：`829919142`
