# Clash Verge Rev 订阅导入：三种远程方式、本地配置与 client error(Connect)

<img alt="Clash Verge Rev 订阅导入说明题图" src="https://github.com/user-attachments/assets/b0739ab6-d236-4611-a6e6-32656ce8af9f" />

Clash Verge Rev 的官方订阅文档把导入分成“远程订阅”和“本地配置”两类。本页说明每种方式适合什么输入，以及导入报错时该先查订阅内容还是换导入方式。

| 输入方式 | 说明 |
|---|---|
| 订阅链接导入 | 粘贴订阅 URL 后点导入，最常用 |
| 订阅链接配置 | 以配置方式添加订阅 URL，可设置更多选项；文档建议在前一种报 `client error(Connect)` 时改用 |
| URL Schemes | 点击服务方的一键导入链接；文档写明 2.0 版以后 macOS 也支持，Windows 失效时有专门的解决文档 |
| 新建配置文件 | 可选择本地文件，文件会被复制到 profiles 目录，原文件移动或删除不影响 |
| 拖拽配置文件 | 把 YAML 拖进窗口，要求 v1.6.2 及以上 |

## 导入前先确认链接返回的是什么

Clash Verge Rev 需要的是完整的 Clash/Mihomo 配置（包含节点、策略组和规则）。URL 里带不带 `clash` 字样、结尾是不是 `.yaml`，都不能证明返回的内容就是 Clash 配置。服务方后台通常把不同客户端的链接分开列出，复制标着 Clash 或 Mihomo 的那一条。

## 报错时的顺序

1. 订阅链接导入报 `client error(Connect)`：按官方文档换“订阅链接配置”方式；
2. 文档里还有“允许无效证书（危险）”选项。它会跳过 TLS 证书校验，订阅链接里含有你的访问凭据，跳过校验意味着无法确认数据发给了谁，本页不建议用它来解决导入问题，应先联系服务方确认地址；
3. 导入成功但没有节点：用浏览器打开链接看返回内容，可能是网页、空内容或非 Clash 格式。

**截图**（5 张，依次是主界面、订阅导入、配置启用、选节点和系统代理；截图中的订阅名和节点仅为示例，版本未逐张核对）

![Clash Verge Rev 导入步骤截图 1](https://github.com/user-attachments/assets/b8604ddf-4868-43cd-9e1e-b3745f56204e)

![Clash Verge Rev 导入步骤截图 2](https://github.com/user-attachments/assets/314ae482-4812-4aa6-850f-696be8ab4eca)

![Clash Verge Rev 导入步骤截图 3](https://github.com/user-attachments/assets/2af5f2c6-29c6-4296-a944-a54215e7d3cd)

![Clash Verge Rev 导入步骤截图 4](https://github.com/user-attachments/assets/2eb731e8-d09c-4616-8879-b62c40c4ba64)

![Clash Verge Rev 导入步骤截图 5](https://github.com/user-attachments/assets/53bef2ba-a643-47a6-b871-2ef69f5d36bd)

## 订阅链接就是凭据

订阅卡片上的 URL 通常带有你的账户令牌，任何拿到它的人都能使用你的流量。截图求助时遮住它；怀疑泄露时到服务方后台重置订阅链接，再在 Clash Verge Rev 里更新为新链接。

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [FlClash 的订阅链接与一键导入](FlClash)
- [手机上导入同一订阅：Clash Meta for Android](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [Clash Verge Rev 项目仓库](https://github.com/clash-verge-rev/clash-verge-rev)
- [Clash Verge Rev Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases)
- [Clash Verge Rev 官方文档](https://www.clashverge.dev/)
- [Clash Verge Rev 快速入门](https://www.clashverge.dev/guide/quickstart.html)
- [Clash Verge Rev 订阅导入文档](https://www.clashverge.dev/guide/profile.html)
- [Clash Verge Rev Windows 常见问题](https://clash-verge-rev.github.io/faq/windows.html)

第三方站点（非项目官方）：

- [clashvergerev.org：下载页](https://clashvergerev.org/clash-verge-rev-download/)
- [clashvergerev.org：首页](https://clashvergerev.org/?utm_source=github&utm_medium=clashsir)
