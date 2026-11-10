# Surfboard 导入 Surge 格式配置：MANAGED-CONFIG 与更新地址

<img alt="Surfboard 订阅导入说明题图" src="https://github.com/user-attachments/assets/5f6edbd4-ab68-4990-95f1-b2c7d1e9330d" />

Surfboard 使用 Surge 配置格式，不是 Clash YAML 导入器。服务方后台通常把 Surge/Surfboard 链接和 Clash 链接分开列出，Surfboard 要用前者。

## 格式对照

| 订阅内容 | Surfboard 能否直接使用 |
|---|---|
| Surge 格式 profile | 可以，这是官方支持的格式 |
| Clash/Mihomo YAML | 不能直接当 Surfboard 配置使用 |
| 分享链接列表 | 不是 Surge profile，需要服务方或转换工具提供 Surge 格式 |

## MANAGED-CONFIG 决定更新地址

Surge 格式配置的第一行常见 `#!MANAGED-CONFIG <地址> ...`，Surfboard 按这个地址更新配置。官方 FAQ 提醒：如果配置是订阅转换工具生成的，而它写入的是本机地址，手机上更新就会失败。更新失败时先打开配置看这一行。

这一行里的地址同样带有你的订阅令牌，分享配置文件时要一并处理。

**截图**（6 张，展示界面与导入配置步骤；截图中的订阅名和节点仅为示例，版本未逐张核对）

![Surfboard 导入步骤截图 1](https://github.com/user-attachments/assets/4bb89a13-b56d-4961-bcfa-24826eeb4f9f)

![Surfboard 导入步骤截图 2](https://github.com/user-attachments/assets/2dc14c67-8ade-4d8d-a4b8-dc94bc7735e5)

![Surfboard 导入步骤截图 3](https://github.com/user-attachments/assets/237dd992-1d9b-40e6-97c3-6986a93dba22)

![Surfboard 导入步骤截图 4](https://github.com/user-attachments/assets/31760a3e-c8fe-4015-ae36-64b74d68b966)

![Surfboard 导入步骤截图 5](https://github.com/user-attachments/assets/1a9031f7-c8fb-46d7-abfe-d039b2612467)

![Surfboard 导入步骤截图 6](https://github.com/user-attachments/assets/7e15e31d-5061-4e26-939b-a246a98b56b8)

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [只有 Clash 链接时：Clash Meta for Android](Clash-Meta-For-Android)
- [只有分享链接时：v2rayNG](v2rayNG)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [Surfboard 项目仓库](https://github.com/getsurfboard/surfboard)
- [Surfboard Releases](https://github.com/getsurfboard/surfboard/releases)
- [Surfboard 官方手册](https://getsurfboard.com/)
- [Surfboard 安装说明](https://getsurfboard.com/docs/installation)
- [Surfboard 配置格式说明](https://getsurfboard.com/docs/profile-format/overview/)
- [Surfboard FAQ](https://getsurfboard.com/docs/faq)

第三方站点（非项目官方）：

- [getsurfboard.org：下载页](https://getsurfboard.org/surfboard-download/)
- [getsurfboard.org：首页](https://getsurfboard.org/?utm_source=github&utm_medium=clashsir)
