# Clash Meta for Android 订阅导入：URL、一键导入链接与内容核对

<img alt="Clash Meta for Android 订阅导入说明题图" src="https://github.com/user-attachments/assets/09925f78-f74c-46c7-89c9-69bb0849b7ce" />

Clash Meta for Android 读取的是 Clash/Mihomo 配置。项目 README 给出了两种一键导入链接格式，手机上最省事的方式是让服务方页面直接拉起应用。

| 输入方式 | 说明 |
|---|---|
| 从 URL 新建配置 | 粘贴完整订阅链接，保存后更新 |
| `clash://install-config?url=` | README 列出的一键导入格式，`url=` 后面是经过 URL 编码的订阅地址 |
| `clashmeta://install-config?url=` | 同上，README 同样列出 |
| 本地文件 | 导入手机上已有的 YAML 文件 |

## 一键导入不是“任何链接都能导”

一键导入只是把 `url=` 后面的地址交给应用去下载，下载回来的内容仍须是 Clash 配置。服务方如果把 v2ray 分享链接列表塞进这个地址，应用也一样读不了。

## 导入后没有节点

- 在手机浏览器里打开同一条订阅链接，看返回的是不是 YAML 文本；
- 返回的是网页（比如登录页）时，说明链接不完整或已失效，回服务方后台重新复制；
- 服务方可能根据请求的 User-Agent 返回不同格式；浏览器里看到的内容和客户端拿到的不一定相同，客户端里仍然为空时，联系服务方确认它对该客户端下发的格式。

**截图**（9 张，依次是主界面与新建配置、导入步骤；截图中的订阅名和节点仅为示例，版本未逐张核对）

![Clash Meta for Android 导入步骤截图 1](https://github.com/user-attachments/assets/58a0c5fe-65c0-434d-acd5-3af725d4b2e8)

![Clash Meta for Android 导入步骤截图 2](https://github.com/user-attachments/assets/758c6b43-2d6f-442c-9252-6858b3b91409)

![Clash Meta for Android 导入步骤截图 3](https://github.com/user-attachments/assets/dcfb1c19-0a6c-4a86-9d70-8baba78fe365)

![Clash Meta for Android 导入步骤截图 4](https://github.com/user-attachments/assets/fad5a1fc-0131-4a82-a15f-0fc8eb82c58d)

![Clash Meta for Android 导入步骤截图 5](https://github.com/user-attachments/assets/d9044ff1-696c-4df0-b483-98cd44be0521)

![Clash Meta for Android 导入步骤截图 6](https://github.com/user-attachments/assets/c4950d7e-76c9-4d1c-9c17-1abfc4a143c3)

![Clash Meta for Android 导入步骤截图 7](https://github.com/user-attachments/assets/23dedbd4-fc9f-41af-a9fe-b584622f6e66)

![Clash Meta for Android 导入步骤截图 8](https://github.com/user-attachments/assets/008e247e-31bc-4f8e-9d45-efc9b68df350)

![Clash Meta for Android 导入步骤截图 9](https://github.com/user-attachments/assets/55ab3d0c-2614-4587-b5b7-4825c908f1f6)

不要把订阅链接发到群聊或公开的问题反馈里：链接通常含账户令牌，等同于密码。

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [从 Clash for Android 找回订阅链接](Clash-for-Android)
- [订阅是分享链接列表时：v2rayNG](v2rayNG)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [Clash Meta for Android 项目仓库](https://github.com/MetaCubeX/ClashMetaForAndroid)
- [Clash Meta for Android Releases](https://github.com/MetaCubeX/ClashMetaForAndroid/releases)
- [Clash Meta for Android README](https://github.com/MetaCubeX/ClashMetaForAndroid/blob/main/README.md)

第三方站点（非项目官方）：

- [clashmetaforandroid.org：下载页](https://clashmetaforandroid.org/clash-meta-for-android-download/)
- [clashmetaforandroid.org：首页](https://clashmetaforandroid.org/?utm_source=github&utm_medium=clashsir)
