# v2rayNG 订阅导入：分享链接、二维码与订阅地址

<img alt="v2rayNG 订阅导入说明题图" src="https://github.com/user-attachments/assets/92e3ca0d-576f-44ed-85ca-282291d74f6f" />

v2rayNG 是 Android 上的 Xray/v2fly 客户端，导入的是协议分享链接和由它们组成的订阅，不读取 Clash YAML。

| 输入方式 | 说明 |
|---|---|
| 订阅地址 | 在订阅设置中添加，返回内容应为分享链接列表 |
| 剪贴板 | 复制单条分享链接后从剪贴板导入 |
| 二维码 | 扫描服务方提供的单节点二维码 |

## 二维码和链接的安全

单节点二维码里就是完整的节点信息（服务器地址、端口和密钥）。别人拍到你屏幕上的二维码，就能使用这个节点。订阅地址也一样，通常带有账户令牌。

## 导入失败

- 订阅返回的是 Clash YAML：v2rayNG 读不了，改用 Clash Meta for Android，或向服务方要分享链接格式；
- 返回网页：链接失效或不完整；
- 导入成功但连接失败：检查该协议是否被 Xray/v2fly 内核支持，并查看日志。

**截图**（7 张，展示界面与添加服务器、连接步骤；截图中的订阅名和节点仅为示例，版本未逐张核对）

![v2rayNG 导入步骤截图 1](https://github.com/user-attachments/assets/f56d3f04-189c-4245-9f81-763a9d08a487)

![v2rayNG 导入步骤截图 2](https://github.com/user-attachments/assets/69539fc4-a677-4c3b-a43c-2c4754b0473d)

![v2rayNG 导入步骤截图 3](https://github.com/user-attachments/assets/5ca816fd-8510-4965-bda0-d7c5d4bfc724)

![v2rayNG 导入步骤截图 4](https://github.com/user-attachments/assets/cdfe00f0-d270-4c65-a21e-e460cc8103eb)

![v2rayNG 导入步骤截图 5](https://github.com/user-attachments/assets/4e32c29d-4c2a-4b2b-852e-553f936a16ff)

![v2rayNG 导入步骤截图 6](https://github.com/user-attachments/assets/adeb6b38-5c6e-4347-9687-14e3d78f1005)

![v2rayNG 导入步骤截图 7](https://github.com/user-attachments/assets/fb18ef61-1a62-405a-b3a5-9d93ed7b4913)

安装包选择见官方 Wiki 的 Android 发布包说明，F-Droid 版本单独列出。

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [电脑端：v2rayN 的订阅说明](v2rayN)
- [订阅是 Clash 配置时：Clash Meta for Android](Clash-Meta-For-Android)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [v2rayNG 项目仓库](https://github.com/2dust/v2rayNG)
- [v2rayNG Releases](https://github.com/2dust/v2rayNG/releases)
- [v2rayNG 官方 Wiki](https://github.com/2dust/v2rayNG/wiki)
- [v2rayNG Android 发布包说明](https://github.com/2dust/v2rayNG/wiki/Release-files-introduction-for-Android)

第三方站点（非项目官方）：

- [v2rayng.org：下载页](https://v2rayng.org/v2rayng-download/)
