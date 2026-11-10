# Bettbox 订阅导入：多协议不等于任意格式

<img alt="Bettbox 订阅导入说明题图" src="https://github.com/user-attachments/assets/12cf81be-4fd0-48fb-955f-89483c3a5f74" />

Bettbox 使用 Mihomo 内核，支持的代理协议较多。但“支持很多协议”说的是节点类型，不是说任何格式的订阅文本都能导入。项目 README 的常见问题部分专门提到核对订阅格式。

## 导入步骤

1. 添加配置，选择 URL 方式；
2. 粘贴订阅链接，保存；
3. 启用该配置，确认出现节点后再选节点、开启代理。

## 导入后没有节点或报错

| 浏览器打开订阅链接看到的内容 | 判断 |
|---|---|
| 以 `proxies:`、`proxy-groups:` 等字段开头的 YAML | 是 Clash/Mihomo 配置，问题可能在网络或客户端，看日志 |
| HTML 网页 | 链接不完整、过期，或需要登录 |
| 一长串 Base64 或逐行的 `vmess://`、`ss://` 链接 | 分享链接列表，不是 Clash 配置，回服务方后台换 Clash 链接 |
| 空白 | 服务方可能按 User-Agent 区分，或订阅已停用 |

README 建议反馈问题时附上日志。日志里可能出现订阅地址，发出去之前删掉令牌部分。

**截图**（7 张，依次是主界面、添加配置、获取 URL、保存、启用、选节点和开系统代理；截图中的订阅名和节点仅为示例，版本未逐张核对）

![Bettbox 导入步骤截图 1](https://github.com/user-attachments/assets/1d69dcff-cfe9-42ba-9eb6-562ef53f9208)

![Bettbox 导入步骤截图 2](https://github.com/user-attachments/assets/34606b35-a3a6-4d78-b189-f27784a66556)

![Bettbox 导入步骤截图 3](https://github.com/user-attachments/assets/005e5b38-58f9-4766-9507-0d435f59ad5d)

![Bettbox 导入步骤截图 4](https://github.com/user-attachments/assets/72e7e348-9f0b-4f19-8247-a48e437c502f)

![Bettbox 导入步骤截图 5](https://github.com/user-attachments/assets/7b806859-fff0-495c-9915-9058ee54b032)

![Bettbox 导入步骤截图 6](https://github.com/user-attachments/assets/dc19b8fa-44f2-4cc4-8ed2-4a231fee4856)

![Bettbox 导入步骤截图 7](https://github.com/user-attachments/assets/a6c92a9a-0336-4942-b9f3-e7ac8a81905f)

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [另一款 Mihomo 客户端的导入说明：FlClash](FlClash)
- [订阅是分享链接时：v2rayN](v2rayN)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [Bettbox 项目仓库](https://github.com/appshubcc/Bettbox)
- [Bettbox Releases](https://github.com/appshubcc/Bettbox/releases)
- [Bettbox 官方 README](https://github.com/appshubcc/Bettbox/blob/main/README.md)

第三方站点（非项目官方）：

- [getbettbox.org：下载页](https://getbettbox.org/bettbox-download/)
- [getbettbox.org：首页](https://getbettbox.org/?utm_source=github&utm_medium=clashsir)
