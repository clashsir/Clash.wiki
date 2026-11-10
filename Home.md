# Clash 订阅导入与格式排错指南：链接、返回内容与 User-Agent

订阅导入失败，最常见的原因不是客户端，而是“客户端拿到的内容不是它能读的格式”。本 Wiki 按这个思路组织：先弄清订阅链接返回了什么，再选能读这种内容的客户端，最后按报错类型处理。各客户端页面说明了它接受哪些输入方式，以及官方文档给出的排错方法。

## 1. 订阅链接和订阅内容是两回事

订阅链接只是一个地址，客户端真正读取的是它返回的内容。常见的几种内容：

| 返回内容 | 特征 | 能读它的客户端 |
|---|---|---|
| Clash/Mihomo 完整配置 | YAML，含 `proxies:`、`proxy-groups:`、`rules:` | [Clash Verge Rev](Clash-Verge-Rev)、[Clash Meta for Android](Clash-Meta-For-Android)、[Clash Mi](Clash-Mi) 等 |
| 协议分享链接列表 | 逐行的 `vmess://`、`ss://` 等，常整体 Base64 编码 | [v2rayN](v2rayN)、[v2rayNG](v2rayNG) |
| Surge 格式配置 | 首行常有 `#!MANAGED-CONFIG` | [Surfboard](Surfboard) |
| 网页（HTML） | 登录页、错误页或介绍页 | 都读不了，说明链接不对或已失效 |

URL 里带 `clash` 字样、以 `.yaml` 结尾，都不能证明返回的就是 Clash 配置。判断格式要看返回的内容本身。[Karing](Karing) 兼容 Clash 配置和多种订阅格式，但不保证支持所有 Mihomo 扩展字段。

## 2. 完整订阅、proxy-provider 地址和短链接不要混用

- **完整客户端订阅**：返回一份可以直接运行的配置，包含节点、策略组和规则。
- **proxy-provider 节点列表**：Mihomo 文档里的 `proxy-providers` 引用的是节点集合，用在你自己写的配置中；它本身不含策略组和规则，不能当成“一键导入的完整订阅”。
- **短链接**：会跳转到真正的地址。客户端最终读到的是跳转后的内容，短链和它指向的完整订阅不是同一个东西；导入异常时，回服务方后台复制完整地址。

## 3. User-Agent：同一条链接，不同客户端可能拿到不同内容

很多服务方根据请求的 User-Agent 判断你用的是什么客户端，再下发对应格式。所以浏览器里看到的内容，和客户端拿到的不一定一样。

- Clash Mi 官方 FAQ：服务方需要时，在“应用设置 → UserAgent”中设置合适的值；
- Clash Nyanpasu 排障文档：订阅无可用节点可能与 User-Agent 有关；
- Karing 官方 FAQ：返回为空时检查 User-Agent；
- Mihomo 文档：`proxy-providers` 和 `rule-providers` 支持自定义请求头（包括 User-Agent），外部资源下载的默认 UA 由 `global-ua` 设置，默认 `clash.meta`。

## 4. 按状态排错

| 现象 | 先查 |
|---|---|
| HTTP 403 / 404 | 链接是否过期、套餐是否到期，回服务方后台重新复制 |
| 导入成功但 0 个节点 | 返回的是网页、空内容，或不是该客户端能读的格式 |
| 订阅返回空白 | User-Agent；部分服务方还要求 X-HWID 等设备标识 |
| 有节点但连不上 | 已经不是订阅格式问题，转查代理模式、端口占用或节点协议支持 |
| 报 `client error(Connect)`（Clash Verge Rev） | 按官方文档换一种导入方式 |

## 5. 订阅链接是凭据，不是普通网址

订阅地址里通常带着你的账户令牌，拿到它的人可以直接使用你的套餐流量，有的还能看到剩余流量和到期时间。

- 截图、录屏、贴日志求助前，遮住或删掉令牌部分；Clash Nyanpasu 官方文档也明确要求不要公开完整订阅 URL；
- 不要通过群聊或公开的笔记分享给自己；在新设备上登录服务方后台重新复制更安全；
- 不要用“允许无效证书”之类跳过 TLS 校验的选项来解决导入问题，那样无法确认凭据发给了谁；
- 怀疑泄露时，到服务方后台重置订阅链接，再在各客户端里换成新链接。

## 6. 一键导入链接

`clash://install-config?url=` 是常见的一键导入格式，Clash Meta for Android 和 FlClash 的 README 都列出了它（还有 `clashmeta://`、`flclash://` 等前缀）。它只是把订阅地址交给客户端下载，下载回来的内容仍须是该客户端能读的格式。点击前确认 `url=` 后面是你的服务方域名。

## 从旧客户端找回订阅

[Clash for Windows](Clash-for-Windows)、[Clash Verge](Clash-Verge)、[Clash for Android](Clash-for-Android)、[ClashX](ClashX) 的页面说明了在旧界面里哪里能找到订阅链接，以及在新客户端中对应的导入方式。

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。
