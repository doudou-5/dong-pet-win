# dong桌宠 · 电量版

一只住在桌面上的宠物。透明无边框、始终置顶，可以拖动到屏幕任意位置，单击会有反应，还能看电量。

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D4)
[![最新版本](https://img.shields.io/github/v/release/doudou-5/dong-pet-win)](https://github.com/doudou-5/dong-pet-win/releases/latest)

## 下载

| 版本 | 适合 | 下载 |
| --- | --- | --- |
| **安装版** `.exe` | 想装完就有桌面/开始菜单快捷方式，能在「设置 → 应用」里卸载 | [下载](https://github.com/doudou-5/dong-pet-win/releases/latest/download/dong-pet-win-v1.0.0-setup.exe) |
| **免安装版** `.zip` | 解压就能跑，不写注册表，整个文件夹拷走即可 | [下载](https://github.com/doudou-5/dong-pet-win/releases/latest/download/dong-pet-win-v1.0.0-portable.zip) |

全部版本：[Releases](https://github.com/doudou-5/dong-pet-win/releases)

**系统要求**：Windows 10 / 11（64 位）

## 首次运行

程序没有做数字签名，第一次打开 Windows 会弹「Windows 已保护你的电脑」：

> 点 **更多信息** → **仍要运行**

这是未签名程序的正常提示，不是病毒告警。部分杀软可能误报，加信任即可。

## 功能

- **透明无边框**、始终置顶，鼠标左键按住可拖动，位置自动记住
- **单击互动**：跳跃 / 压扁回弹 / 左右抖动，并冒出中文对话气泡
- **右键菜单**：陪我聊聊天、摸摸头、喂吃的、让她走路、让她睡觉、跟随鼠标、调整大小、置顶开关、退出
- **电量面板**：连击角色三下打开
- **滚轮缩放**：鼠标滚轮直接调整大小

## 使用提示

- 退出程序在右键菜单里，也可以从任务栏托盘图标退出。
- 设置（位置、大小、置顶状态等）会自动保存，下次打开还在原处。
- 免安装版必须**整个文件夹一起移动**，不能只拷 exe。

## 文件校验

下载后可用 PowerShell 核对：

```powershell
Get-FileHash .\dong-pet-win-v1.0.0-setup.exe -Algorithm SHA256
