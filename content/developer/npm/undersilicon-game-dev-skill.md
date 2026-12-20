---
slug: /developer/npm/game-dev-skill
title: 用 AI 开发和调试游戏
sidebar_label: 游戏开发 Skill
sidebar_position: 3
description: 让 AI 写游戏，电脑手机试玩
---

# 用 AI 开发和调试游戏

[undersilicon-game-dev-skill](https://www.npmjs.com/package/undersilicon-game-dev-skill) 是给 **Codex 和 Claude Code** 用的安装器。它把开发说明、两套游戏模板、虚拟设备测试场景和 ZIP 打包脚本装到 AI 助手里。游戏保存在独立文件夹，不需要修改控制中心源码，也不需要先投稿。

如果你已经有游戏文件夹，只想在电脑或手机上试跑，可以跳过安装，直接看[本地调试游戏](../本地调试游戏.md)。

## 1. 安装到 AI 助手

电脑需要 [Node.js](https://nodejs.org/) 18 或以上。打开终端，以下两条命令选一条运行即可。

**国内镜像**，仅这次使用，不修改全局 npm 配置：

```bash
npx --registry=https://registry.npmmirror.com undersilicon-game-dev-skill@latest
```

**npm 官方源**，镜像还没同步新版本时也可以用：

```bash
npx --registry=https://registry.npmjs.org undersilicon-game-dev-skill@latest
```

首次下载时核对包名，按提示输入 `y`。选择 **1（Codex）** 或 **2（Claude Code）**，看到「已安装」和目标路径后，新开一个 AI 会话。安装包已包含所需文件，不需要再从 GitHub 拉取源码。

## 2. 让 AI 生成一个距离计数游戏

在一个空的项目文件夹打开 AI 助手，发送下面这段话。注意：安装包名以 `-skill` 结尾，装好的技能名是 `undersilicon-game-dev`。

> 使用 undersilicon-game-dev 技能，在当前项目新建 lab-counter 文件夹。用原版 page 模板生成「距离计数」，保留默认参数，做严格检查。告诉我包含 index.html 的文件夹在哪里。不要连接真实设备，不要发布。

在 Codex 中也可以输入 `$undersilicon-game-dev` 直接指定技能。已有游戏时，告诉助手实际目录，要求它检查和调试现有文件，不要重新生成模板。

## 3. 核对第一次计数

在支持本地开发的 Windows 客户端打开 **游戏库 → 本地开发 → 打开文件夹**，选择 `lab-counter`，点 **运行**。在右侧虚拟设备的 **距离 (mm)** 输入框依次输入下列数值，每次按 Tab 提交。

| 输入 | 页面读数 | 完成进度 |
| --- | --- | --- |
| `400` | 40 cm | 0 / 20 |
| `150` | 15 cm | 0 / 20 |
| `350` | 35 cm | 1 / 20 |

![距离计数模板在虚拟设备上完成一次动作，读数 35 cm，进度 1 / 20](./img/distance-counter.png)

这套模板读取距离数值，请用输入框。看到最后一行结果后，就可以让 AI 修改界面或玩法。保存后点 **重载新版**，不用每次打包。想看手机上的触控和排版，跟着[安卓扫码试玩图解](../本地调试游戏.md)操作。

## 只装到项目或更新旧版

默认安装到当前用户。只想在一个项目里使用时，先进入项目目录，再按工具选择一条：

```bash
npx undersilicon-game-dev-skill@latest --codex --project
```

```bash
npx undersilicon-game-dev-skill@latest --claude --project
```

再次运行不会自动覆盖旧版。更新时在原安装命令末尾加 `--update`，保持相同的工具和安装范围。安装器会先备份旧目录并打印备份位置。自定义改动需要手动合并。

不能使用 `npx` 时，也可以[下载 Skill ZIP 手动安装](https://github.com/jiandanzhineng/undersilicon-game-dev-skill#安装)。安装 Skill 不会自动运行游戏或控制真实设备。
