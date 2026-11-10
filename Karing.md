# Karing 订阅导入：多种格式、HTTP 状态码与 User-Agent

<img alt="Karing 订阅导入说明题图" src="https://github.com/user-attachments/assets/09949d26-7066-42ba-b2f1-990d9cb6d307" />

Karing 使用 sing-box 分支内核，官方说明它兼容 Clash 配置、部分 clash.meta 字段以及多种订阅格式。所以在 Karing 里，订阅格式问题比 Clash Mi 宽松，但官方 FAQ 仍把导入失败分成几类不同原因。

## 导入方式

官方快速入门的顺序：添加配置（填入订阅链接）→ 选择服务器 → 连接。订阅可以是 Clash 配置，也可以是 Karing 支持的其他订阅格式。Clash 配置里使用了 Mihomo 专有字段时，Karing 不保证全部支持。

## 按错误类型处理（官方 FAQ）

| 现象 | 可能原因 | 处理 |
|---|---|---|
| HTTP 403 / 404 | 链接失效、套餐到期或服务方拒绝 | 回服务方后台确认并重新复制 |
| 返回为空 | 服务方按 User-Agent 区分客户端 | 按 FAQ 调整 User-Agent，或询问服务方 |
| 域名解析失败 | 订阅域名在当前网络无法解析 | 检查网络与 DNS |
| 端口被占用 | 本机已有其他代理程序 | 关闭其他代理程序后重试 |

不同错误的处理方法不同，不要一律重置链接或重装应用。

**截图**（5 张，展示界面与导入步骤；截图中的订阅名和节点仅为示例，版本未逐张核对）

![Karing 导入步骤截图 1](https://github.com/user-attachments/assets/31e8260c-f84c-4378-b9b7-8cbc8b81edcf)

![Karing 导入步骤截图 2](https://github.com/user-attachments/assets/94674b30-f68f-4278-8d33-d51198098342)

![Karing 导入步骤截图 3](https://github.com/user-attachments/assets/b2f78c8a-7a53-4b76-a0ee-6f00eb61f990)

![Karing 导入步骤截图 4](https://github.com/user-attachments/assets/fcaf0d9e-34eb-4a09-93f9-ef6131794a86)

![Karing 导入步骤截图 5](https://github.com/user-attachments/assets/b1053892-ea15-4159-aa00-d780c0828b50)

## 短链接

有些服务方给的是会跳转的短链接。客户端拿到的是跳转之后的内容，短链本身不等同于完整订阅地址；导入异常时，回服务方后台复制完整的订阅地址再试。

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [只收 Clash YAML 的 Clash Mi](Clash-Mi)
- [分享链接类订阅：v2rayN](v2rayN)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [Karing 项目仓库](https://github.com/KaringX/karing)
- [Karing Releases](https://github.com/KaringX/karing/releases)
- [Karing 官网](https://karing.app)
- [Karing 快速入门](https://karing.app/en/quickstart/)
- [Karing FAQ](https://karing.app/en/faq/)

第三方站点（非项目官方）：

- [getkaring.org：下载页](https://getkaring.org/karing-download/)
- [getkaring.org：首页](https://getkaring.org/?utm_source=github&utm_medium=clashsir)
