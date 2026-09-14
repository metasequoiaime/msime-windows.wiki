# 安装指南

> 具体版本号、下载链接与该版本的已知问题一律以 [Releases](https://github.com/metasequoiaime/MSIME-Windows/releases) 页面为准。本页不写死版本号，避免文档落后于实际发布。完整版见仓库内 [`docs/installation.md`](https://github.com/metasequoiaime/MSIME-Windows/blob/develop/docs/installation.md)。

## 环境要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows 10 / Windows 11 |
| 处理器架构 | 同时提供 64 位与 32 位组件，x64 / x86 Windows 均可安装 |
| 磁盘空间 | 安装包约 61 MB，安装后占用约 250 MB |
| 网络 | 云联想、AI 联想、语音输入、候选翻译等在线功能需要联网；离线状态下本地输入不受影响 |
| Visual C++ 运行库 | **需要 x64 版**。缺失会导致 Server 反复退出、设置窗口一闪即关，详见 [[常见问题\|FAQ]] |
| 候选窗渲染 | 需要 **Microsoft Edge WebView2 Runtime** |
| 手写识别 | 需先在 Windows 中安装「中文手写包」 |

## 下载

**最省心的方式**是用 [官网下载页](https://msime.app/download/)：它读取的 `update.json` 始终指向当前推荐版本，并附带安装包的 SHA256 校验值。

也可以直接从 GitHub 取：

1. 打开 [Releases 页面](https://github.com/metasequoiaime/MSIME-Windows/releases)。
2. 下载最上面那个版本的 `MetasequoiaIME_Setup_v<版本号>.exe`。
3. 带 `_with_pdb` 的版本仅供有技术背景的用户定位 bug，一般用户下载不带 pdb 的即可。

### 发布频道

| 频道 | 页面上的样子 | 谁该用 |
|---|---|---|
| 发布 | 最新的一个带 **Latest** 徽章 | **一般都用这个** |
| 自动构建 | 标记 **Pre-release**，版本带 `-beta`、标题带「（自动构建）」 | 只在需要某个尚未进入发布频道的修复、且能接受未经验证的改动时用 |

> 当前仍在内测阶段，版本号在 `0.x`。「发布」频道的含义是「有人挑过」，不是「已经稳定」。重要环境建议先在虚拟机或非主力机试用。

## 安装步骤

双击安装包，按向导提示完成。

- 默认安装路径：`C:\Program Files\MetasequoiaIme`
- 安装程序会自动把水杉加入输入法列表，无须手动添加
- 安装完成后会自动启动 `MetasequoiaImeServer`

## 在 Windows 中启用

用 `Win + 空格` 在已安装的输入法之间切换，或用 `Ctrl + Shift` 切换。

安装后遇到问题，先看 **[[常见问题\|FAQ]]**——绝大多数「切换不过去 / 设置一闪即关」都是缺 Visual C++ x64 运行库。
