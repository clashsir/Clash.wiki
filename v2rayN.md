# v2rayN 订阅导入：协议链接订阅与 Clash 订阅的区别

<img alt="v2rayN 订阅导入说明题图" src="https://github.com/user-attachments/assets/3d8754ab-eca9-459b-96ec-316b5940aff3" />

v2rayN 官方 Wiki 的订阅说明写明：订阅内容是协议链接，或 v2rayN 支持的内部格式。它和 Clash 客户端读取的“完整配置”是两回事。

## 订阅内容的两种形态

| 形态 | 内容 | 用哪类客户端 |
|---|---|---|
| 协议链接订阅 | 若干行 `vmess://`、`vless://`、`ss://` 等链接，常整体做 Base64 编码 | v2rayN、v2rayNG |
| Clash 配置订阅 | 包含节点、策略组和规则的 YAML | Clash Verge Rev 等 Mihomo 客户端 |

v2rayN 的发布包里虽然带有 mihomo 核心，但不代表把 Clash 订阅地址填进 v2rayN 的订阅分组就能用。

## 导入步骤

1. 在订阅分组设置里添加订阅地址；
2. 更新订阅，出现服务器列表后选择服务器；
3. 打开系统代理。系统代理和核心路由是两层设置，官方 Wiki 有单独说明。

## 更新后报错

官方 FAQ：“运行 core 失败”时打开 Debug 日志查看，可能是配置问题、核心不支持该协议或端口被占用，不一定是订阅本身的问题。

**截图**（8 张，展示主界面与添加订阅等步骤；截图中的订阅名和节点仅为示例，版本未逐张核对）

![v2rayN 导入步骤截图 1](https://github.com/user-attachments/assets/68edcd63-8b43-40ac-8da7-2dcc96f087c1)

![v2rayN 导入步骤截图 2](https://github.com/user-attachments/assets/3dacb375-88ad-40ca-820e-80dc298d7604)

![v2rayN 导入步骤截图 3](https://github.com/user-attachments/assets/e60e4008-c406-4c83-9f5b-fe4f52494710)

![v2rayN 导入步骤截图 4](https://github.com/user-attachments/assets/32ec23cc-27fb-4152-ba73-b166d3182322)

![v2rayN 导入步骤截图 5](https://github.com/user-attachments/assets/c4bf964b-01b3-49b7-bd65-d3b2ecdcb1fd)

![v2rayN 导入步骤截图 6](https://github.com/user-attachments/assets/b062f719-a07a-4917-a8e9-9d7a9b77d5ca)

![v2rayN 导入步骤截图 7](https://github.com/user-attachments/assets/a49c3077-ec3e-43ab-b5df-9468b6842dc8)

![v2rayN 导入步骤截图 8](https://github.com/user-attachments/assets/8ba732ff-5e71-44ac-8776-3d5bd91ca92c)

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [Android 端：v2rayNG](v2rayNG)
- [订阅是 Clash 配置时：Clash Verge Rev](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [v2rayN 项目仓库](https://github.com/2dust/v2rayN)
- [v2rayN Releases](https://github.com/2dust/v2rayN/releases)
- [v2rayN 官方 Wiki](https://github.com/2dust/v2rayN/wiki)
- [v2rayN 发布包说明](https://github.com/2dust/v2rayN/wiki/Release-files-introduction)
- [v2rayN 订阅说明](https://github.com/2dust/v2rayN/wiki/Description-of-subscription)
- [v2rayN 系统代理与路由说明](https://github.com/2dust/v2rayN/wiki/Description-of-system-proxy-routing)
- [v2rayN FAQ](https://github.com/2dust/v2rayN/wiki/Faq)

第三方站点（非项目官方）：

- [v2rayn.org：下载页](https://v2rayn.org/v2rayn-download/)
- [v2rayn.org：首页](https://v2rayn.org/?utm_source=github&utm_medium=clashsir)
