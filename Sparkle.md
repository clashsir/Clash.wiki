# Sparkle 订阅导入与 Sub-Store：转换后的链接要核对什么

<img alt="Sparkle 订阅导入说明题图" src="https://github.com/user-attachments/assets/682bae1c-cbd1-437d-9546-3385d8603d18" />

Sparkle 是 Mihomo 图形客户端，README 提到可以接入 Sub-Store。Sub-Store 能把不同格式的订阅整理、转换后输出新的订阅地址，这会带来一个额外的检查点：转换后的地址指向哪里、包含什么。

## 两种导入路径

| 路径 | 适合 | 要核对的 |
|---|---|---|
| 直接导入服务方的 Clash 订阅 | 服务方已提供 Clash/Mihomo 格式 | 返回内容是否为 YAML 配置 |
| 经 Sub-Store 转换后导入 | 原订阅是其他格式，或要合并多个订阅 | 转换后的地址是否可访问、输出是否为完整配置，原订阅的凭据保存在哪里 |

Sub-Store 只负责订阅内容的处理；规则、策略组是否完整，要看它输出的结果。

## 订阅更新失败

Sparkle 的一次 Release 说明里包含订阅更新问题的修复。更新失败时，先看你的版本号和对应的 Release 说明，再在浏览器中确认订阅地址本身可用。

**截图**（5 张，展示主界面、导入订阅、选节点和开启代理；截图中的订阅名和节点仅为示例，版本未逐张核对）

![Sparkle 导入步骤截图 1](https://github.com/user-attachments/assets/ecd0ab94-d7cb-49bb-981c-bd551da26ac7)

![Sparkle 导入步骤截图 2](https://github.com/user-attachments/assets/c081645c-f146-4bf9-aa90-c5b1cee9c61e)

![Sparkle 导入步骤截图 3](https://github.com/user-attachments/assets/036f4e21-5040-46f5-a587-3fb9b272a53f)

![Sparkle 导入步骤截图 4](https://github.com/user-attachments/assets/21287198-78dd-4d9f-9cc4-440db55596e3)

![Sparkle 导入步骤截图 5](https://github.com/user-attachments/assets/40d5ca4f-fb56-477a-b56a-e66d3052ac7b)

## 凭据保管

无论直接导入还是经 Sub-Store，订阅地址里的令牌都等同于账户凭据。使用转换服务时，原始订阅地址会交给这个服务处理，选择自己可信的部署方式。

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [同类桌面客户端：Clash Nyanpasu](Clash-Nyanpasu)
- [同类桌面客户端：Clash Verge Rev](Clash-Verge-Rev)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [Sparkle 项目仓库](https://github.com/xishang0128/sparkle)
- [Sparkle Releases](https://github.com/xishang0128/sparkle/releases)
- [Sparkle README](https://github.com/xishang0128/sparkle/blob/master/README.md)

第三方站点（非项目官方）：

- [getsparkle.org：下载页](https://getsparkle.org/sparkle-download/)
- [getsparkle.org：首页](https://getsparkle.org/?utm_source=github&utm_medium=clashsir)
