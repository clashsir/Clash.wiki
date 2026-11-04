# Clash 订阅导入时客户端怎么选

客户端花哨不花哨都次要——**节点 / 订阅进不去，一切白搭**。这页只把「导入」讲清楚，客户端你选维护中的就行；桌面我默认按 [[Clash-Verge-Rev|Clash Verge Rev]] 说，其它客户端在各自页里对照按钮名称。

## 通用五步

1. 在机场后台复制 **Clash 订阅链接**（有的叫 Proxy Provider / 一键订阅；别复制成分享短链除非客户端写明支持）。  
2. 打开客户端的「订阅 / Profiles」之类面板。  
3. 粘贴 URL → 保存 → **更新**（只保存不更新，列表经常是空的）。  
4. 选一个节点，开系统代理或 TUN。  
5. 浏览器开一个国外站点验证；失败先看客户端日志，别连着换三个客户端。

## 各客户端说明（导入细节进页内）

桌面：[[Clash-Verge-Rev|Clash Verge Rev]] · [[FlClash|FlClash]] · [[Clash-Nyanpasu|Clash Nyanpasu]] · [[Sparkle|Sparkle]] · [[Bettbox|Bettbox]] · [[v2rayN|v2rayN]]  
Mac 菜单栏：[[ClashX-Meta|ClashX Meta]] · 备份 [[ClashX|ClashX]] · [[V2rayU|V2rayU]]  
安卓：[[Clash-Meta-For-Android|Clash Meta for Android]] · [[FlClash|FlClash]] · [[Surfboard|Surfboard]] · [[v2rayNG|v2rayNG]] · 备份 [[Clash-for-Android|Clash for Android]]  
多端 / iOS：[[Clash-Mi|Clash Mi]] · [[Karing|Karing]]  
旧桌面备份：[[Clash-for-Windows|Clash for Windows]] · [[Clash-Verge|Clash Verge]]

## 导入失败时我怎么排

| 现象 | 更可能的原因 | 先做什么 |
|---|---|---|
| 更新报 404 | 链接过期 / 套餐停 | 回机场后台重新复制 |
| 更新成功但 0 节点 | 返回了 HTML 登录页或空文件 | 浏览器无痕打开订阅 URL |
| 有节点但不能上网 | 代理模式 / 端口 / 其它 VPN | 关其它代理客户端，改规则模式试 |
| 个别协议红字 | 客户端或核心太旧 | 换维护中的 Clash Meta 客户端 |

## 短链、二维码、剪贴板

机场有时给 `https://…/s/xxxx` 短链或二维码。桌面客户端多半要的是 **最终 YAML 地址**。短链可以先在浏览器打开，看是否跳到 `.yaml` / `.yml` / 带 `clash` 字样的内容类型；若是 HTML 介绍页，需要回到后台找「Clash 订阅」原始链接。

手机端用扫码导入前，确认客户端页写明支持该格式——否则扫完只有一串无法识别的文本。

## 节点 / 机场

1. **扬帆云** — 年付低至10元/月。IPLC专线机场，晚高峰不限速，解锁全球流媒体及AI工具。（[入口](https://clashsir-github.affout.com/yangfanyun/)）
2. **疾风云** — 年付低至9元/月。便宜IPLC专线机场，晚高峰不卡，能解锁ChatGPT及流媒体。（[入口](https://clashsir-github.affout.com/jfcloud/)）
3. **大哥云** — 年付低至7元/月。5年稳定老牌机场，国内中转隧道，解锁流媒体及ChatGPT工具。（[入口](https://clashsir-github.affout.com/dageyun/)）
4. **龙猫云** — 年付低至15元/月。高品质IPLC专线加密隧道，解锁流媒体及ChatGPT等各类AI。（[入口](https://clashsir-github.affout.com/totorocloud/)）
5. **肥猫云** — 年付低至6元/月。全专线中转隧道，大带宽不限设备数。高峰时段流媒体4K秒开。（[入口](https://clashsir-github.affout.com/fatcatcloud/)）
