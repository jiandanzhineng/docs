---
slug: /developer/npm/cli
title: 用命令行查设备和游戏
sidebar_label: 命令行工具
sidebar_position: 1
description: 查询状态，编写自动化脚本
---

# 用命令行查设备和游戏

想在脚本里判断「控制中心开了吗？设备连上了吗？现在运行的是哪款游戏？」用 [undersilicon-cli](https://www.npmjs.com/package/undersilicon-cli)。它和**这台电脑上正在运行的硅基之下控制中心**通信，不需要安装 AI 助手。

## 第一次用，先查状态

安装 [Node.js](https://nodejs.org/) 18 或更高版本，打开 PC 客户端，然后在终端运行：

```bash
npx undersilicon-cli@latest status
```

首次运行如果询问是否下载，核对包名后输入 `y`。能看到客户端状态、运行模式和当前游戏信息，就说明已连通。即使没有设备，也可以先做这一步。

下载慢时可只为这次运行指定国内镜像：

```bash
npx --registry=https://registry.npmmirror.com undersilicon-cli@latest status
```

## 经常用，装成短命令

```bash
npm install -g undersilicon-cli
```

安装包叫 `undersilicon-cli`，装好后的命令叫 **`undersilicon`**。下面这些命令只读取信息，不启动游戏，也不改变设备输出。

| 想知道什么 | 运行 |
| --- | --- |
| 客户端识别了哪些设备？ | `undersilicon devices` |
| 哪些游戏可以运行？ | `undersilicon games` |
| 游戏当前是什么状态？ | `undersilicon game:status` |
| 怎样把设备列表交给脚本解析？ | `undersilicon devices --json` |

## 结果不符合预期？

- **找不到 `undersilicon`**：用 `npx` 临时运行不会安装全局命令。运行上面的全局安装命令，或继续用 `npx undersilicon-cli@latest devices`。
- **连接失败**：先确认 PC 客户端在这台电脑上运行。默认接口是 `http://127.0.0.1:5278/api`，打开游戏站网页不能替代客户端。
- **设备列表为空**：先在客户端确认设备连接，再重新查询。

CLI 也能直接控制真实设备。执行写入命令前，请先阅读[命令行手册里的限幅和急停说明](../命令行工具.md)。想用聊天操作客户端，见 [DeepSeek Harness 插件](./dsh-plugin-undersilicon.md)。
