# Clash Mi 订阅导入：只收 Clash YAML，User-Agent 与 X-HWID 怎么设

<img alt="Clash Mi 订阅导入说明题图" src="https://github.com/user-attachments/assets/46b6d591-ac2f-409f-a1f7-73fa89da4488" />

Clash Mi 官方 FAQ 写得很明确：它只支持 Clash 订阅（扩展名 .yml 或 .yaml），不支持 sing-box、v2ray 等格式。导入失败时，User-Agent 和 X-HWID 是两个最常见的原因。

| 输入方式 | 说明 |
|---|---|
| Clash 订阅链接 | 唯一支持的订阅类型 |
| 订阅链接加参数 `overwrite=false` | FAQ 给出的写法，用于添加订阅时关闭应用默认覆写 |
| `clash://connect` 等链接 | FAQ 列出的是连接、断开、重连的外部调用，不是订阅导入 |

## 订阅添加失败时（按官方 FAQ）

1. 订阅来自 GitHub 等公开地址：先在浏览器里确认链接有效；
2. 订阅来自服务方：可能要在“应用设置 → UserAgent”设置合适的 User-Agent，服务方才会下发 Clash 格式的配置；
3. 订阅所在域名被拦截：FAQ 建议先用其他代理软件连接后再添加；
4. 有的服务方下载订阅时需要 X-HWID（设备标识），需要手动开启才会发送给服务方。Clash Mi 的 X-HWID 由算法生成、与硬件无关，部分系统上删除应用后会被清除，重装会生成新的。

## 连接报错含 `yaml:line`

FAQ 说明这类错误来自配置本身，修正配置（可能需要重新更新订阅）后再连接。

**截图**（8 张，展示主界面与添加订阅、设置步骤；截图中的订阅名和节点仅为示例，版本未逐张核对）

![Clash Mi 导入步骤截图 1](https://github.com/user-attachments/assets/313e605e-0511-4634-88ed-14e8f07b0294)

![Clash Mi 导入步骤截图 2](https://github.com/user-attachments/assets/9f76a2e0-e988-45f1-a5d7-48fe395715da)

![Clash Mi 导入步骤截图 3](https://github.com/user-attachments/assets/0203e8b9-5682-4d80-902b-fddbea549339)

![Clash Mi 导入步骤截图 4](https://github.com/user-attachments/assets/0cd95d22-e253-4989-9350-9f3fbd3e2167)

![Clash Mi 导入步骤截图 5](https://github.com/user-attachments/assets/23814e9a-d6bb-4f7d-81a2-ff8ed805373c)

![Clash Mi 导入步骤截图 6](https://github.com/user-attachments/assets/2f95796d-515d-4601-805e-e5b4c12d53f0)

![Clash Mi 导入步骤截图 7](https://github.com/user-attachments/assets/fe82fb69-bf2c-433d-a66a-6a8df7025841)

![Clash Mi 导入步骤截图 8](https://github.com/user-attachments/assets/ed8668b4-db3a-4d7a-a847-56d82a3856c3)

开启 X-HWID 等于向服务方提供一个设备标识，是否开启取决于服务方是否要求。

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [同团队、支持更多订阅格式的 Karing](Karing)
- [Android 上的 Clash Meta for Android](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [Clash Mi 项目仓库](https://github.com/KaringX/clashmi)
- [Clash Mi Releases](https://github.com/KaringX/clashmi/releases)
- [Clash Mi 官网（README 写明的唯一官网）](https://clashmi.app)
- [Clash Mi 官方下载页](https://clashmi.app/download)
- [Clash Mi 官方 FAQ](https://clashmi.app/guide/faq)

第三方站点（非项目官方）：

- [clash-mi.org：下载页](https://clash-mi.org/clash-mi-download/)
- [clash-mi.org：首页](https://clash-mi.org/?utm_source=github&utm_medium=clashsir)
