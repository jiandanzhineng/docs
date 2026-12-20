---
slug: /developer
---

# 开发者使用说明

## 重要

- [本地调试游戏：电脑打开文件夹，手机扫码试玩](本地调试游戏.md)
- [开源代码与最佳实践](开源代码&最佳实践.md)

## [npm 工具](/docs/developer/npm)

按用途选一个即可，不需要把三个包都装上。

| 我想做什么 | 选哪个包 |
| --- | --- |
| 在终端查设备、查游戏，或写自动化脚本 | [undersilicon-cli](npm/undersilicon-cli.md) |
| 在 DeepSeek Harness 里用聊天操作客户端 | [dsh-plugin-undersilicon](npm/dsh-plugin-undersilicon.md) |
| 用 Codex 或 Claude Code 开发、调试和打包新游戏 | [undersilicon-game-dev-skill](npm/undersilicon-game-dev-skill.md) |

## 详细手册与其他工具

- [命令行工具（CLI）](命令行工具.md)
- [DeepSeek Harness 插件（AI 控制）](DeepSeek-Harness插件.md)
- [用Python控制跳蛋](用python控制跳蛋.md)
- [通过Termux运行手机客户端](通过Termux运行手机客户端.md)
- [合作低价大模型调用渠道](合作低价大模型调用渠道.md)
- [已知问题](已知问题.md)

## 其他使用说明

- [硬件固件烧录说明](/docs/other/firmware-flash)

> **注意：设备的 BLE（蓝牙）连接和 WiFi 连接是二选一的，不能同时使用。** 设备配网成功连接 WiFi 后会自动关闭蓝牙；如需使用蓝牙直连控制设备，需切换到 BLE 模式（此时 WiFi 会断开）。详见下方配网文档中的说明。

### 设备连接wifi（配网）

- [通过APP将设备连接到wifi](/docs/other/wifi-config/app)
- [通过小程序将设备连接到wifi](/docs/other/wifi-config/miniprogram)
- [通过电脑客户端配网（需要电脑支持蓝牙）](/docs/other/wifi-config/pc-bluetooth)
- [检测路由器是否支持mdns](/docs/other/check-mdns)
- [常见报错解决](/docs/other/faq)

## [玩法共享计划&产品体验计划](/docs/sharing-plan)
