# V2rayU 订阅导入：按版本区分可用方式

<img alt="V2rayU 订阅导入说明题图" src="https://github.com/user-attachments/assets/0e62769f-93c7-42f2-9da4-3bcb49c4ad7e" />

V2rayU 的旧 README 和 v5.4.0 发布说明写的导入方式不同。先在“关于”里确认版本，再选导入方式。

## 两代导入方式

| 版本 | 官方资料列出的方式 |
|---|---|
| 早期版本（README） | 订阅、二维码、剪贴板、文件导入 |
| v5.4.0（发布说明） | 另外支持 `clash://`、`sing-box://`、`v2rayu://` 一键导入，并会弹出确认 |

一键导入时的确认提示值得认真看：确认链接指向的域名是你的服务方，再同意导入。

## `clash://` 能导入，不等于 Clash 配置全部可用

接收 `clash://` 链接说明 V2rayU 可以识别这种导入请求；配置里的协议和字段能否全部使用，取决于该版本的内核与实现。导入后节点不全或连接失败，查看应用内日志（v5.4.0 分 Core、TUN、App 三类）。

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [同类客户端：v2rayN 的订阅说明](v2rayN)
- [Mac 上读取 Clash 配置：ClashX Meta](ClashX-Meta)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [V2rayU 项目仓库](https://github.com/yanue/V2rayU)
- [V2rayU Releases](https://github.com/yanue/V2rayU/releases)
- [V2rayU README](https://github.com/yanue/V2rayU/blob/master/README.md)

第三方站点（非项目官方）：

- [v2rayu.org：下载页](https://v2rayu.org/v2rayu-download/)
- [v2rayu.org：首页](https://v2rayu.org/?utm_source=github&utm_medium=clashsir)
