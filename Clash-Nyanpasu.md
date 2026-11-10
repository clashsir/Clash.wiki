# Clash Nyanpasu 订阅导入：Remote、Local、Linked file 与 User-Agent

<img alt="Clash Nyanpasu 订阅导入说明题图" src="https://github.com/user-attachments/assets/f2a7e53e-78a8-4b4b-b642-92244f92ea5e" />

Clash Nyanpasu 的官方文档把配置来源分成三类，并在排障文档中提到订阅“无可用节点”可能与 User-Agent 有关。

| 输入方式 | 说明 |
|---|---|
| Remote | 订阅链接，客户端定期下载 |
| Local | 导入本地配置文件 |
| Linked file | 链接到本机某个文件，文件变化时读取新内容 |

## 订阅导入后没有节点

官方排障文档的思路：

1. 先确认当前激活的是这份配置，核心正在运行；
2. 看日志里的第一条错误；
3. 确认配置与所选核心兼容（Clash Nyanpasu 可以切换核心）；
4. 订阅显示无可用节点时，可能是服务方根据 User-Agent 返回了不同内容，按文档检查请求的 User-Agent。

## 求助时保护订阅链接

官方文档明确要求不要公开完整的订阅 URL。贴日志或截图前，把链接中的令牌部分删掉或打码。

**截图**（5 张，展示主界面、导入、启用配置、节点和系统代理；截图中的订阅名和节点仅为示例，版本未逐张核对）

![Clash Nyanpasu 导入步骤截图 1](https://github.com/user-attachments/assets/b706520d-f423-4a5b-970c-2f20c808f5ca)

![Clash Nyanpasu 导入步骤截图 2](https://github.com/user-attachments/assets/68df54e3-8474-4e9a-aa3a-a0cd1587c410)

![Clash Nyanpasu 导入步骤截图 3](https://github.com/user-attachments/assets/07c9a359-0854-4ab3-8c7d-388918e971ff)

![Clash Nyanpasu 导入步骤截图 4](https://github.com/user-attachments/assets/92430664-b61e-42b9-938a-d4ea853dac49)

![Clash Nyanpasu 导入步骤截图 5](https://github.com/user-attachments/assets/ef46bc42-09f4-45af-8539-e25ff47d25a4)

1.6.x 及更早版本已归档、不受支持；网上 1.x 的导入截图与 2.0 界面不同，按 2.0 文档操作。

## 相关页面

- [返回订阅导入与格式排错首页](Home)
- [同类桌面客户端：Sparkle](Sparkle)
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

- [Clash Nyanpasu 项目仓库](https://github.com/libnyanpasu/clash-nyanpasu)
- [Clash Nyanpasu Releases](https://github.com/libnyanpasu/clash-nyanpasu/releases)
- [Clash Nyanpasu 官方文档](https://nyanpasu.org)
- [Clash Nyanpasu 安装文档](https://nyanpasu.org/tutorial/install)
- [Clash Nyanpasu 配置与订阅文档](https://nyanpasu.org/tutorial/profiles-and-subscriptions/)
- [Clash Nyanpasu 故障排查文档](https://nyanpasu.org/tutorial/troubleshooting/)

第三方站点（非项目官方）：

- [clashnyanpasu.org：下载页](https://clashnyanpasu.org/clash-nyanpasu-download/)
- [clashnyanpasu.org：首页](https://clashnyanpasu.org/?utm_source=github&utm_medium=clashsir)
