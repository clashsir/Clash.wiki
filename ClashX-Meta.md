# ClashX Meta 导入订阅：URL scheme、远程配置与本地文件

<img alt="ClashX Meta 订阅导入说明题图" src="https://github.com/user-attachments/assets/b462fb43-4055-4cfa-acd6-a74cf98eb29c" />

ClashX Meta 是 macOS 菜单栏客户端。README 说明可以通过 URL scheme 导入、在 Config 菜单中切换配置，默认配置文件位于 `~/.config/clash.meta/config.yaml`。

| 输入方式 | 说明 |
|---|---|
| URL scheme | 点击服务方提供的一键导入链接 |
| 菜单中添加远程配置 | 粘贴订阅链接 |
| 本地文件 | 把 YAML 放到 `~/.config/clash.meta/` 目录后在 Config 菜单中选择 |

## 远程配置和本地文件的区别

远程配置会按订阅地址重新下载，本地文件只在你修改时变化。用本地文件时要自己替换新内容；用远程配置时，服务方更换了节点会自动同步过来。

## 导入后无法启动或没有节点

- 端口冲突：README FAQ 说明了修改端口的方法；
- 订阅内容不是 Clash 配置：在浏览器中打开订阅链接核对；
- 配置语法错误：查看日志中第一条错误。

**截图**（8 张，展示菜单栏图标、配置和节点选择；截图中的订阅名和节点仅为示例，版本未逐张核对）

![ClashX Meta 导入步骤截图 1](https://github.com/user-attachments/assets/8cf09e5f-1a55-40c7-9acd-47fa433a32d8)

![ClashX Meta 导入步骤截图 2](https://github.com/user-attachments/assets/a6034012-a321-4127-bca1-db71a369202a)

![ClashX Meta 导入步骤截图 3](https://github.com/user-attachments/assets/4b8b4f20-dd59-4d24-b8d8-8726cb4612e6)

![ClashX Meta 导入步骤截图 4](https://github.com/user-attachments/assets/29461cdf-62f3-4571-b548-fae8a25da9fb)

![ClashX Meta 导入步骤截图 5](https://github.com/user-attachments/assets/c9d94062-31d4-4653-8613-9464d4a529a2)

![ClashX Meta 导入步骤截图 6](https://github.com/user-attachments/assets/41e6566c-edeb-4aa1-b9dc-c159a124109d)

![ClashX Meta 导入步骤截图 7](https://github.com/user-attachments/assets/bc54488a-682b-4753-bd9e-5d4326f1c248)

![ClashX Meta 导入步骤截图 8](https://github.com/user-attachments/assets/bd0b9634-6f22-494c-ab72-9ab375ab61b4)

`~/.config/clash.meta/` 下的文件可能包含订阅地址（远程配置的记录）或节点凭据。共享这个目录或上传备份时要注意。

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [从 ClashX 迁移配置](ClashX)
- [Mac 上的另一类客户端：V2rayU](V2rayU)

## 第三方订阅服务（推广）

以下是第三方付费订阅服务的推广链接，介绍文字由服务方自己提供。本 Wiki 没有测试过这些服务，不为其中的说法背书，也不保证它们的订阅能在这里介绍的客户端中使用。

- [扬帆云推广入口](https://clashsir-github.affout.com/yangfanyun/)：年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。
- [疾风云推广入口](https://clashsir-github.affout.com/jfcloud/)：年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。
- [大哥云推广入口](https://clashsir-github.affout.com/dageyun/)：年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。
- [龙猫云推广入口](https://clashsir-github.affout.com/totorocloud/)：年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。
- [肥猫云推广入口](https://clashsir-github.affout.com/fatcatcloud/)：年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。

## 依据

官方资料：

- [ClashX Meta 项目仓库](https://github.com/MetaCubeX/ClashX.Meta)
- [ClashX Meta Releases](https://github.com/MetaCubeX/ClashX.Meta/releases)
- [ClashX Meta README](https://github.com/MetaCubeX/ClashX.Meta/blob/master/README.md)

第三方站点（非项目官方）：

- [clashxmeta.org：下载页](https://clashxmeta.org/clashx-meta-download/)
- [clashxmeta.org：首页](https://clashxmeta.org/?utm_source=github&utm_medium=clashsir)
