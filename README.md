# Mac 和 iPhone 共用一个静态 IP 出口

Mac 用 Clash Verge Rev，iPhone 用 Shadowrocket（小火箭）。两端各用自己的订阅节点做前置，再连接同一个静态 SOCKS5 出口。换前置可以改善连接质量，目标网站看到的出口 IP 仍由最后一跳决定。

```text
设备 → 前置线路（从已有订阅选）→ 静态 SOCKS5 代理 → 目标网站
```

准备静态代理的地址、端口、用户名和密码，以及两端各自能正常连接的订阅节点。Mac 模板使用订阅配置 `proxies` 中的独立节点。只有 `proxy-providers`、没有独立节点的订阅，需要先换用包含 `proxies` 的订阅或配置。两端的订阅节点名称可以不同。

| 设备 | 配置模板 | 在哪里切换前置 |
| --- | --- | --- |
| Mac | [Clash Verge Rev 扩展脚本](templates/clash-verge-static-ip.example.js) | 「静态出口手动选择」组，或在 `GLOBAL` 中直接选某条静态链路 |
| iPhone | [Shadowrocket 配置文件](templates/shadowrocket-static-ip.example.conf) | 「代理分组 → 前置线路」 |

## 购买建议

只需要 Mac 和 iPhone 共用一个固定出口时，先按 **1 个新加坡静态 ISP IP、SOCKS5、用户名和密码认证** 选购。已有能用的前置订阅可以继续用。静态代理购买页通常有多种产品，选 `Static Residential` 或 `ISP Proxies`，跳过 `Rotating Residential`。希望续费后保留同一地址时，确认保留规则，并关闭自动换 IP 选项。

| 需求 | 建议 |
| --- | --- |
| 想复现本文用过的服务商 | 看 **Webshare 的 Static Residential**，下单时确认新加坡库存、起购量和总价。本文用 Webshare 的一条新加坡 SOCKS5 线路做了前置切换实测。其 Premium 和 Private 档有共享，要求独享时选 Dedicated。Dedicated 公开价目当前展示的最小档为 20 个 IP，个人只用一个时先核对实际起购量。 [新加坡产品页](https://www.webshare.io/proxy-locations/sg) · [套餐区别](https://help.webshare.io/en/articles/8625115-what-types-of-static-residential-proxies-do-you-have) · [Dedicated 价目](https://www.webshare.io/dedicated-static-residential-proxy) |
| 想先短期试用 | 看 **IPRoyal 的 ISP Proxies**，结算时先选 Singapore、数量 1 和 24 小时档，确认库存和总价。官方支持 SOCKS5 和用户名密码认证。两台设备要同时在线时，核对订单的 `multi-device access` 选项。这个备选依据官网规格列出，本文尚未做实机验证。 [新加坡产品页](https://iproyal.com/proxies-by-location/asia/singapore/singapore/) · [ISP 价目](https://iproyal.com/isp-proxies/) · [购买与认证说明](https://help.iproyal.com/en/articles/7955587-how-to-use-isp-proxies) |

如果还要买**前置订阅**，先选能短期试用、同时提供 Clash/Mihomo 和 Shadowrocket 格式的服务。确认桌面订阅含 `proxies` 节点，在手机上也能导入候选节点。从实际常用的网络选两条前置，分别测试完整链路，再决定是否续费。

购买前还要按实际用途核对目标域名，尤其是支付页会跨域加载的情况。供应商可能限制部分网站。试用期内用两台设备各打开实际要用的页面，再做一次下文的出口 IP 对照。 [Webshare 受限网站说明](https://help.webshare.io/en/articles/8375298-are-there-any-blocked-websites-from-your-end)

## Mac · Clash Verge Rev

原先的桌面方案为每条订阅节点生成一条静态链路，并用「静态出口自动选择」测速。每条链路的 `dialer-proxy` 指向不同的前置节点，出口地址、端口和凭据共用。公开模板沿用这套结构，增加「静态出口手动选择」，并把 IPPure 加入静态分流。原有订阅规则继续参与匹配，脚本会在它们之前插入静态域名和 YouTube 规则，并保留订阅已有的直连或拒绝兜底。 [上游项目](https://github.com/dingxiaopi/clash-verge-static-ip) · [Mihomo 的 dialer-proxy 文档](https://wiki.metacubex.one/config/proxies/dialer-proxy/)

### 安装脚本

1. 在 Clash Verge Rev 的「订阅」页导入订阅并设为当前配置。先确认至少一条原始订阅节点能连通。
2. 下载 `.example.js`，复制为 `clash-verge-static-ip.local.js`。在副本顶部的 `staticProxy` 中填入 `server`、`port`、`username` 和 `password`。`port` 填数字。本文实测用 SOCKS5，只有服务商提供 HTTP 代理入口时才将 `type` 改成 `http`。
3. 在「订阅」页打开「全局扩展脚本」，把本地填好的脚本粘贴进去并保存。已有自定义脚本时，先保存副本。只需要对一个订阅应用时，可使用该订阅的扩展脚本入口。 [Clash Verge Rev 自定义脚本文档](https://www.clashverge.dev/guide/script.html)
4. 回到「代理」页，确认出现「静态出口自动选择」「静态出口手动选择」，以及 `静态链路 · <前置节点>`。打开系统代理或 TUN，使要测试的应用流量进入 Clash Verge Rev。系统代理适用于遵循 macOS 代理设置的应用。 [Clash Verge Rev 快速入门](https://www.clashverge.dev/guide/quickstart.html)

### 全局模式与规则模式

**希望浏览器统一走静态出口时**，把代理模式切到「全局」，在 `GLOBAL` 里选「静态出口手动选择」，再进该组按延迟选一条 `静态链路 · <前置节点>`。也可以在 `GLOBAL` 里直接选一条静态链路，或选「静态出口自动选择」让客户端测速。此时 `GLOBAL` 的选择决定进入内核的请求走哪条线路。如果选中原始订阅节点，比如未带 `静态链路 ·` 前缀的日本节点，网站看到的就是原始节点的出口。切换订阅或模式后，可以在 `GLOBAL` 回看实际选中项。 [Mihomo 运行模式](https://wiki.metacubex.one/config/general/#运行模式)

**希望按域名分流时**，选「规则」。模板把 Claude、ChatGPT、X、IPPure 和 IP Coffee 等域名交给「静态出口自动选择」，YouTube 交给「普通自动选择」。如果希望这些静态域名也跟随手选前置，可把 `domainRules(staticDomains, staticExact, staticGroup)` 改为 `domainRules(staticDomains, staticExact, manualGroup)`，同时将静态域名对应的两处 `doh(staticGroup)` 改为 `doh(manualGroup)`，让静态域名的 DNS 使用同一个组。保存后再到「连接」页确认命中的规则与链路。

## iPhone · Shadowrocket

1. 在小火箭里先导入已有订阅。到首页确认能看到前置节点。
2. 把 `.example.conf` 复制为 `shadowrocket-static-ip.local.conf`。在 `[Proxy]` 下的「新加坡静态出口」一行依次替换地址、端口、用户名和密码。如果实际出口在其他地区，可保留这个节点名，或同步修改 `[Proxy]`、`[Proxy Group]` 的排除表达式和 `[Rule]` 的节点名。含逗号等分隔字符的凭据可通过客户端节点编辑器填写，保存后核对「代理通过」仍是「前置线路」。
3. 将本地文件传到 iPhone，通过系统分享菜单选择 Shadowrocket 并确认导入。到小火箭「配置」页点选这份 `.conf`，确认出现启用标记。
4. 在首页把「全局路由」设为「配置」。点击节点列表上方的路标图标，进入「代理分组 → 前置线路」。点击「测试」查看延迟，再手动选一个能连通的前置节点。
5. 返回首页，确认「新加坡静态出口」下面显示 `SOCKS5 > 前置线路`，打开 VPN。以后换前置仍从「前置线路」组进入。测试时可以重连 VPN，再用 Safari 刷新检测页，避免沿用上一条连接。

`policy-regex-filter` 会列出已有节点，并排除静态出口自身，避免循环。`FINAL` 把进入小火箭且走这份规则的请求交给静态出口。模板为 TCP 型 SOCKS5 出口关闭 UDP，拒绝代理不支持的 UDP，并设置 `close-if-proxy-chain-missing` 以避免缺少前置时跳过这一跳。 [Shadowrocket 的 App Store 页面](https://apps.apple.com/app/shadowrocket/id932747118)

## 验证出口有没有变

1. 在目标设备的浏览器打开 IPPure，读取自动检测的「My IP」并对照静态代理服务商给出的出口地址。不要在搜索框手工输入 IP 来做这一步。 [IPPure](https://ippure.com/)
2. 打开 IP Coffee 的 Claude 检测页，查看「Claude AI 出口 IP」及「Cloudflare 出口 IP」。记下完整 IPv4。 [IP Coffee](https://ip.net.coffee/claude/)
3. 换一条前置后刷新检测页，再比较完整 IPv4。也可以刷新 Claude 的诊断页，查看 `ip=` 和 `ts=`。新时间戳可以确认收到的是新一轮响应。 [Claude 诊断页](https://claude.ai/cdn-cgi/trace)

实际在 iPhone 上从香港前置切到新加坡前置并重连后，Safari 两次访问 Claude 诊断页都返回了同一个新加坡静态 IPv4。两家检测网站也都能从手机打开，自动检测值与静态出口一致。Mac 公开模板使用 Clash Verge Rev 2.5.10 随附的 Mihomo 1.19.33 做配置和 `GLOBAL` 选项检查。出口 IP 一致是对测试请求的核验，支付表单和其他目标网站要单独验证。

## 常见问题

| 现象 | 从哪里排查 |
| --- | --- |
| Mac 一切到全局就出现某条日本节点 | 看 `GLOBAL` 当前选中的是原始节点还是静态链路。选择「静态出口手动选择」或一条带前缀的静态链路，再刷新检测页。 |
| 两个检测页的 IP 不一致 | 在 Mac「连接」页查看两个请求的实际链路。确认客户端模式是「全局」还是「规则」，并检查检测页是否已完成自动查询。 |
| 能加载网页，检测结果一直空白 | 页面和检测请求可能经过不同域名。先等页面完成自动查询，再检查日志中的失败域名、目标规则及代理组。 |
| 只有某一条前置失败 | 先换另一条前置再测。订阅节点的测速结果和完整链路的可用性需要分别验证。 |
| 所有前置都失败 | 核对出口代理的协议、端口、认证和服务状态。先分别验证前置节点、静态代理，再排查完整链路。 |

## 来源与许可证

桌面脚本改编自 [dingxiaopi/clash-verge-static-ip](https://github.com/dingxiaopi/clash-verge-static-ip)，保留上游版权声明。本文和模板按 [MIT 许可证](LICENSE) 发布。填写过的 `.local.js`、`.local.conf`、订阅链接和含凭据的截图请留在自用设备。
