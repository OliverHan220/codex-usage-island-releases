# Codex Usage Island

一个个人制作的 macOS 菜单栏工具，用于显示当前 Codex 账户的精确剩余用量：

```text
● CODEX  5h 58% · 周 39%
```

点击菜单栏项目可以查看完整详情、额度重置时间和数据更新时间。

> 本项目不是 OpenAI 官方应用。目前提供的是个人测试版，请在了解下方安装限制后使用。

## 下载

前往 [Releases](https://github.com/OliverHan220/codex-usage-island-releases/releases) 下载最新版：

```text
Codex-Usage-Island-v0.1.0-arm64.zip
```

请下载 Releases 页面 `Assets` 区域中的安装包，不要下载 GitHub 自动生成的 `Source code.zip`。

## 系统要求

- Apple 芯片 Mac（M1 或更新机型）
- macOS 14 或更高版本
- `/Applications` 中已经安装 ChatGPT，并已登录自己的账户

## 安装

1. 下载并解压 ZIP。
2. 将 `Codex Usage Island.app` 拖入“应用程序”。
3. 双击启动。
4. 如果 macOS 阻止首次打开，请进入“系统设置 → 隐私与安全性”，确认应用来源后选择“仍要打开”。

当前测试版尚未使用 Apple Developer ID 签名和公证，因此首次打开会出现安全提醒。请只从本仓库的 Releases 页面下载安装包，并可使用一同提供的 `SHA256SUMS.txt` 核对文件。

## 使用说明

- 菜单栏显示 5 小时与周额度的精确剩余百分比。
- 左键点击打开完整详情。
- 右键点击可以立即刷新、打开设置或退出。
- 菜单栏空间不足时，按住 `Command` 将项目拖到右侧。
- 数据暂时中断时会保留最后一次精确百分比，并标记为旧数据。

## 隐私

应用通过本机 ChatGPT 附带的 Codex App Server 读取当前登录账户的额度。它不会读取浏览器 Cookie，不会把登录令牌、账户数据或用量数据发送给应用作者。

## 当前限制

- 仅支持 Apple 芯片，不支持 Intel Mac。
- 尚未完成 Apple Developer ID 签名与公证。
- 暂无自动更新；新版本需要从 Releases 页面重新下载。

遇到问题可以在本仓库提交 Issue，并注明 macOS 版本、Mac 芯片型号以及界面表现。请不要上传账户信息、令牌或完整诊断日志。
