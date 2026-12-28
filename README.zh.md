# RockDesk（磐石远控）：人和 AI 都能用的远程桌面、远程控制

RockDesk（磐石远控）是面向多设备与 AI 智能体的跨平台远程桌面控制工具，支持 Windows、macOS（含 Mac mini）、Linux 服务器、iOS、iPadOS 和 Android，无公网 IP 也能通过 9 位 ID 双向控制。除了用手机或电脑看画面和操控桌面，RockDesk 支持让你的 AI Agent 操控这台电脑，或者让这台电脑上的 Agent 操控你的其他电脑。连接端到端加密（QUIC + TLS 1.3），能直连就点对点直连，远程海外直连慢时可一键开启强制中继。

不同于只有终端的 SSH 或只有画面的 VNC/RDP，RockDesk 同时提供高清桌面、跨设备持久化终端、文件互传、目录挂载、端口/串口/USB 转发与 AI skill/MCP 接口，适配 Claude Code、Codex、Gemini CLI、豆包、WorkBuddy、DeepSeek Harness、千问 Qwen Code、Trae、Cursor、GitHub Copilot。

English: [README.md](README.md) · 官网：<https://rockdesk.cn>（海外：<https://rockdesk.io>）

这个仓库放 RockDesk 的发布安装包和说明。RockDesk 本身是专有软件，见文末「许可」。

## 下载

两台电脑都要装：你用来控制的这台，和要被控制的那台。每台新设备有免费试用期。

| 平台 | 官网直链（始终是最新版） | GitHub |
|---|---|---|
| Windows（64 位） | <https://rockdesk.cn/download/latest/windows> | [Releases](https://github.com/rockdesk-io/rockdesk/releases/latest) |
| macOS（Apple 芯片） | <https://rockdesk.cn/download/latest/macos> | [Releases](https://github.com/rockdesk-io/rockdesk/releases/latest) |
| macOS（Intel） | <https://rockdesk.cn/download/latest/macos-x86_64> | [Releases](https://github.com/rockdesk-io/rockdesk/releases/latest) |
| Linux x86_64（.deb：Ubuntu 20.04+、Debian 12+） | <https://rockdesk.cn/download/latest/linux-amd64> | [Releases](https://github.com/rockdesk-io/rockdesk/releases/latest) |
| Linux arm64（.deb：Ubuntu 22.04+、Debian 12+，树莓派 64 位系统也行） | <https://rockdesk.cn/download/latest/linux-arm64> | [Releases](https://github.com/rockdesk-io/rockdesk/releases/latest) |
| 安卓（64 位 ARM） | <https://rockdesk.cn/download/latest/android> | [Releases](https://github.com/rockdesk-io/rockdesk/releases/latest) |
| iOS / iPadOS | App Store：[RockDesk](https://apps.apple.com/app/id6788146069)（用来控制别的设备） | — |
| 网页版 | <https://rockdesk.cn/web/>，不用安装 | — |

国内用 rockdesk.cn 的链接更快；海外把链接里的 rockdesk.cn 换成 rockdesk.io。每个 Release 都列了各个安装包的 SHA-256。

- **Windows：** 安装包还没有代码签名。如果弹出「Windows 已保护你的电脑」，点「更多信息」，再点「仍要运行」。它会装一个后台服务，所以要管理员权限。
- **macOS：** 打开 .dmg，把 RockDesk 拖进「应用程序」，打开一次；第一次被看屏幕、被控制时会请你允许「屏幕录制」和「辅助功能」。用 Homebrew：`brew tap rockdesk-io/tap && brew install --cask rockdesk`。
- **Linux：** `sudo apt install ./rockdesk-<版本>-linux-amd64.deb`，再打开 RockDesk。没有桌面的服务器：`sudo systemctl enable --now rockd`，再用 `sudo rds otp` 看一次性密码。

## 能做什么

- **远程桌面：** 电脑之间用 AV1，控制手机时用硬件 H.264，画质档位连接中随时切换。
- **终端：** 多标签交互式 shell，或执行 shell 命令拿到真实退出码；断开后会话默认保留，同账号完全信任设备可跨平台查看并一键接回。手机端（Android / iOS）支持 Claude Code、vim、tmux 弹软键盘及底部控制键栏。
- **文件：** 复制、同步，或者把远程目录挂成本地文件夹。
- **剪贴板：** 多台设备之间同步，带可搜索的历史。
- **网络：** TCP 端口转发、内网穿透、串口转发、Linux 和 Windows 之间双向 USB 转发、网络唤醒。
- **无人值守：** 装成系统服务后开机就在线，不用先登录；登录界面、锁屏、息屏都能远程看、远程输密码登录（Linux GNOME 的 Wayland / Xorg、macOS）。

## 给 AI 用

1. 在这台电脑和你的其他设备上下载并安装 RockDesk。
2. 在每台被控机器里打开「设置 → 谁能连我」，设好固定密码或密钥。
3. 告诉你的 Agent（Claude Code、Codex、Gemini CLI、豆包、WorkBuddy、DeepSeek Harness、千问 Qwen Code、Trae、Cursor、GitHub Copilot 等）安装 RockDesk skill 或接入 MCP，并把 9 位设备 ID 给它。

一个 Agent 就能像操作本地电脑一样，在所有授权机器上跑 shell 命令、传文件、端口映射、挂载目录和操作桌面应用。

- **Skill 和插件**（Claude Code、Codex、Gemini CLI、DeepSeek Harness、Trae、WorkBuddy 等）：<https://github.com/rockdesk-io/rockdesk-skill>
- **MCP 服务**（18 个工具）：`claude mcp add -s user rockdesk -- npx -y rockdesk-mcp`，或者在任何 MCP 客户端里加：

```json
{
  "mcpServers": {
    "rockdesk": {
      "command": "npx",
      "args": ["-y", "rockdesk-mcp"]
    }
  }
}
```

本机还没装 RockDesk 的话，这个 MCP 服务会先提供 `install_rockdesk` 工具：AI 先问你，你同意后它替你装好。官方 MCP Registry 里的名字是 `io.rockdesk/rockdesk`。

接好以后直接用中文说，例如：「连上 123456789，看看磁盘还剩多少，把 /var/log 里最近的错误整理给我。」

## 谁能连进来

被控的那台说了算：在它屏幕上点「允许」、一次性密码、固定密码、同一个 RockDesk 账号，或者你信任的密钥。终端、文件、桌面、剪贴板、转发、串口、USB 可以分别开关，给 AI 只开需要的。连接端到端加密（QUIC / TLS 1.3）。

## 价格

每台新设备有免费试用期，套餐见 <https://rockdesk.cn/pricing.html>（海外：<https://rockdesk.io/pricing.html>）。

## 许可

RockDesk 是专有软件，按 [RockDesk 用户条款](https://rockdesk.cn/terms.html) 使用。这个仓库放的是 RockDesk 的发布安装包和说明。RockDesk 用到的第三方组件和各自的许可证列在 <https://rockdesk.cn/open-source.html>。

## 联系

问题和反馈：support@rockdesk.io · 社区讨论：[GitHub Discussions](https://github.com/rockdesk-io/rockdesk-skill/discussions)
