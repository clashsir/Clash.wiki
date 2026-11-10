# Clash for Android 的订阅迁出：找到链接后导入 Clash Meta for Android

<img alt="Clash for Android 订阅导入说明题图" src="https://github.com/user-attachments/assets/09bc29d9-2862-4ca7-8cf6-ede4131b76c3" />

Clash for Android 原项目地址在 2026-11-06 核对时返回 404。迁移时只需要把订阅链接带走，配置内容会由新客户端重新下载。

## 步骤

1. 在 Clash for Android 的配置列表中编辑每条订阅，复制 URL；
2. 在 Clash Meta for Android 中从 URL 新建配置，或使用服务方页面的 `clash://install-config?url=` 一键导入；
3. 新客户端连接正常后再卸载旧客户端。两者不要同时启动，Android 上每个用户同一时间只有一个 VPN 服务生效。

## 复制链接时

不要通过公开渠道把链接传到新设备上。在新设备上登录服务方后台重新复制最稳妥。

**截图**（8 张，是 Clash for Android 的旧界面；截图中的订阅名和节点仅为示例，版本未逐张核对）

![Clash for Android 导入步骤截图 1](https://github.com/user-attachments/assets/b0f90c18-a471-4181-a86b-28b5327b824c)

![Clash for Android 导入步骤截图 2](https://github.com/user-attachments/assets/f252c2e2-1825-42dd-964e-a8a5a019cf92)

![Clash for Android 导入步骤截图 3](https://github.com/user-attachments/assets/4d2f4adf-b636-4885-a5c3-8acf0d3bc839)

![Clash for Android 导入步骤截图 4](https://github.com/user-attachments/assets/d98aa73c-54db-4bee-9c77-6d5c6ce35dd9)

![Clash for Android 导入步骤截图 5](https://github.com/user-attachments/assets/6a37d107-35d4-4382-825a-17099b5b95e4)

![Clash for Android 导入步骤截图 6](https://github.com/user-attachments/assets/eaf2e39f-76ad-45f1-b177-b63d7ed9b705)

![Clash for Android 导入步骤截图 7](https://github.com/user-attachments/assets/137526ba-ab9f-4fee-8b9a-9a640e2e5687)

![Clash for Android 导入步骤截图 8](https://github.com/user-attachments/assets/6221dcf7-211c-4554-b71f-6e8b344febcb)

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [Clash Meta for Android 订阅导入](Clash-Meta-For-Android)
- [iPhone 端的 Clash Mi](Clash-Mi)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [Android 开发者文档：VPN（每个用户同一时间一个 VPN 服务）](https://developer.android.com/develop/connectivity/vpn)

第三方站点（非项目官方）：

- [clashforandroid.org：标注为“GitHub 下载”的页面（实际不在 github.com）](https://clashforandroid.org/clash-for-android-github/)
- [clashforandroid.org：下载页](https://clashforandroid.org/clash-for-android-download/)
- [clashforandroid.org：首页](https://clashforandroid.org/?utm_source=github&utm_medium=clashsir)
