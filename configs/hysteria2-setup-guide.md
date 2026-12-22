# Hysteria 2 / AnyTLS 协议客户端配置与连不上排查清单

狗狗加速支持 **Hysteria 2（基于 QUIC/UDP）** 与 **AnyTLS** 等新一代抗干扰协议。部分用户领取免费试用后发现“导入报错或节点全红”，通常按下面 3 步就能解决：

## 1. 客户端内核要求（旧版一定连不上）

- **Windows / macOS**：必须使用基于 **Mihomo** 内核的新版 **Clash Verge Rev** 或 **FlClash**（已停更的 Clash for Windows 与 ClashX 不支持 Hysteria 2）。
- **Android**：使用 **Clash Meta for Android** 或 **FlClash**。
- **iOS**：使用官方推荐 iOS 客户端，或升级至最新版 **Shadowrocket / Stash**。

## 2. 遇到 UDP 限速（QoS）怎么处理

- 部分地区宽带或校园网会在晚高峰对 UDP 流量限速，导致 Hysteria 2 速率骤降或断流；
- 解决思路：在节点列表中切换同地区的 **AnyTLS / 常规 TCP 协议节点**，或关闭系统里同时开启的其他代理软件后重测。

## 3. 试用流量测什么最有价值

- 不要只点一下“测延迟”。用 3 天免费试用期间重点跑 3 项：晚上 21:00 打开 YouTube 1080P/4K 拖动进度条、登录平时常用的 ChatGPT/网页工具、在手机和电脑各连一次观察切换顺不顺手。
