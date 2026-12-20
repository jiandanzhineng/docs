---
slug: /developer/npm/dsh-plugin
title: 在 DeepSeek Harness 里查看设备
sidebar_label: DeepSeek 插件
sidebar_position: 2
description: 在聊天中操作 PC 客户端
---

# 在 DeepSeek Harness 里查看设备

想直接问 AI「现在连了哪些设备？」用 [dsh-plugin-undersilicon](https://www.npmjs.com/package/dsh-plugin-undersilicon)。它给 **DeepSeek Harness（dsh）** 增加一个硅基之下控制面板，让 AI 能读取本机客户端状态，也能在授权范围内操作设备和游戏。

这个插件装在 **dsh 的插件页**。普通的 DeepSeek 聊天网页不能加载它，也不需要先安装命令行工具。

## 用 npm 包名安装

1. 在同一台电脑上打开硅基之下控制中心 PC 客户端（1.0.42 或以上）和已配置模型的 DeepSeek Harness。建议使用兼容的 dsh 0.2.x 正式版（从 0.2.1 起）。自行搭建运行环境时，插件要求 Node.js 22 或以上。
2. 在 dsh 左侧打开 **插件 → 添加插件**，将下面一行填入安装来源，点 **安装**。这里填包名，不要加 `npm install` 或 `npx`。

   ```text
   dsh-plugin-undersilicon
   ```

   <img src={require('../img/ai-control/dsh-install.png').default} width="560" alt="在 dsh 添加插件窗口输入 npm 包名" />

3. 点 **立即启用**，完全退出并重新打开 dsh。只刷新页面不会加载新插件。

## 先试一次只读查询

在新会话中发送：

> 请通过硅基之下插件列出当前连接的设备和正在运行的游戏。只查询，不改变输出，不启动或停止游戏。

点会话标题旁的 **硅基之下** 按钮。右侧应出现设备卡、设置和急停按钮。把 AI 的回答与客户端设备列表对照；没有连接设备时，返回空列表也是正常结果。

如果没有按钮，先确认已发过第一条消息，再检查插件是否启用、dsh 是否已完全重启。如果能看到面板但查询失败，检查 PC 客户端是否在同一台电脑上运行。

:::warning 准备让 AI 控制真实设备？
先在面板中确认输出上限和急停位置。插件的限制不覆盖 AI 通过其他终端或脚本发出的命令。具体设置见[插件手册](../DeepSeek-Harness插件.md)。
:::

如果你想让 AI **写一款新游戏**，请看[游戏开发 Skill](./undersilicon-game-dev-skill.md)。
