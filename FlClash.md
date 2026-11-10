# FlClash 订阅导入：链接、文件与三种一键导入前缀

<img alt="FlClash 订阅导入说明题图" src="https://github.com/user-attachments/assets/7b58fd10-627f-4852-8461-257265d24cf4" />

FlClash 的 README 写明配置可以来自订阅链接或文件，并支持通过链接一键导入。它读取的是 Mihomo（原 Clash Meta）配置。

| 输入方式 | 说明 |
|---|---|
| 订阅链接 | 在配置页添加，导入后更新 |
| 本地文件 | 导入设备上的 YAML |
| `clash://install-config?url=<编码后的订阅地址>` | README 给出的一键导入格式 |
| `clashmeta://`、`flclash://` | README 说明与上面的 `clash://` 用法相同 |
| 分享链接 | FlClash 官网更新日志 0.9.0 列有“Share link import”；能导入哪些分享链接以你所用版本为准 |

## 一键导入前看一眼链接

一键导入链接里的 `url=` 参数是订阅地址经过 URL 编码后的结果。点击服务方页面的按钮之前，可以把鼠标悬停（桌面）或长按（手机）查看链接，确认 `url=` 后面是你的服务方域名。

## 更新后节点为空

1. 在浏览器里打开订阅地址，看返回的是不是 Clash/Mihomo YAML；
2. 返回 HTML 页面：链接不完整或已失效；
3. 返回一长串 Base64 文本：多半是分享链接列表，不是 Clash 配置，回服务方后台复制 Clash 专用链接。

**截图**（6 张，依次是主界面、导入订阅、订阅确认、节点、代理模式和启用代理；截图中的订阅名和节点仅为示例，版本未逐张核对）

![FlClash 导入步骤截图 1](https://github.com/user-attachments/assets/d4e9c1b6-b93f-4b7c-9843-568fc4ed0d6f)

![FlClash 导入步骤截图 2](https://github.com/user-attachments/assets/2851cd2e-c74e-4fd0-b6e4-a11a9497c723)

![FlClash 导入步骤截图 3](https://github.com/user-attachments/assets/933cb12a-ead3-4caf-8048-ab483aeaabba)

![FlClash 导入步骤截图 4](https://github.com/user-attachments/assets/5a2db7bb-7730-4f20-9135-0f47b2ae349b)

![FlClash 导入步骤截图 5](https://github.com/user-attachments/assets/79f052be-678c-4578-91ab-d04754660583)

![FlClash 导入步骤截图 6](https://github.com/user-attachments/assets/502c0468-23bf-48fc-9912-54565868b15b)

FlClash 首次启动要先接受免责声明，内核才会运行。未接受时，导入成功也无法连接。

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [桌面上的 Clash Verge Rev 订阅导入](Clash-Verge-Rev)
- [Android 上的 Clash Meta for Android 订阅导入](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [FlClash 项目仓库](https://github.com/chen08209/FlClash)
- [FlClash Releases](https://github.com/chen08209/FlClash/releases)
- [FlClash 官方网站（项目 GitHub Pages）](https://chen08209.github.io/FlClash)
- [FlClash README](https://github.com/chen08209/FlClash/blob/main/README.md)

第三方站点（非项目官方）：

- [getflclash.org：下载页](https://getflclash.org/flclash-download/)
- [getflclash.org：首页](https://getflclash.org/?utm_source=github&utm_medium=clashsir)
