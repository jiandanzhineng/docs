# 心率带设备说明书（飞书任务「心率传感器BLE接入」）

日期：2026-12-16　分支：`docs/heart-rate-strap`

## 背景

本人 2026-12-16 回复：「目前就差商品上架和视频推广了 还差个docs的说明书」。
核实现状：商城已有 `heart-rate-strap`（蓝牙心率带，胸带）和 `heart-rate-trainer`（运动心率电击提醒套装）两个商品页，
文档站已有玩法教程 `/docs/player/heart-rate-trainer`，缺的是「设备介绍 & 购买」下的心率带设备页。

## 改动

- 新增 `content/device/蓝牙心率带.md`（网址 `/docs/device/heart-rate-strap`，`products: [heart-rate-strap]`）：
  特性、参数、相关玩法、佩戴、连接客户端、注意事项、购买。写法照同目录「简单智能距离感应终端」。
- 玩法页 `运动心率电击提醒.md`：心率传感器一行链到设备页；`products` 加 `heart-rate-strap`。
- 状态文案「未接触」「无数据」取自 control-panel `frontend/src/i18n/locales/zh.ts` 的 `hrStatusNoContact/hrStatusStale`。
- 暂定：「主机贴到皮肤自动开始广播」「不用时取下主机」按常见胸带写，本人确认实物后可改。

## 测试

- `npm run check:doc-links`：280 文件 810 引用，死链 0。
- `npm run check:shop-products`：商品 slug 全部存在。
- `docusaurus build --locale zh-CN`：成功，生成 `docs/device/heart-rate-strap/index.html`，含「本页用到的设备」卡片。
- 截图：本轮预览服务器启动未获允许，没有截图。

## 审核研判（Sol 一轮）

1. 电极贴位置只写避开胸口心脏，和《单人游玩必读》「禁止心脏、头部、躯干」不一致 → **已改**为只贴大腿内侧。
2. 正文手写商城链接不符 ADR → **不改**：ADR 原文是「已有手写链接保留」，没有禁止新加；设备页惯例都有「购买」小节。

## 以后做

- 玩法页「运动心率电击提醒」安全提示写的是「严禁贴在胸口、心脏附近、头颈部」，同样没提躯干，和安全须知不一致，建议另改。
- 非中文副本没有同步（按仓库规则，未要求不处理多语言）。
