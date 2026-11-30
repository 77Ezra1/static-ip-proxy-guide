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

Mac 和 iPhone 共用的最后一跳只需要 **1 个新加坡静态 ISP IP**。两端填写同一个 SOCKS5 地址、端口、用户名和密码。购买时找 `Static Residential` 或 `ISP Proxies`，跳过 `Rotating Residential`。已有能用的前置订阅可以继续用。

截至 2026 年 11 月 30 日，以下是官网公开展示的美元起价。新加坡库存、税费、加购和最终扣款金额须登录后看订单摘要。两家的未登录购买入口都先要求注册或登录，本次核对到入口和公开价目。

| 服务商 | 下单选项 | 公开最低展示价 |
| --- | --- | --- |
| Webshare | `Static Residential` → `Shared`（Premium）→ 20 个 IP → 月付。在国家分配里指定 `Singapore`，至少分配 1 个。 | **US$6/月**，20 个共享静态 ISP IP。[产品价目和 Buy Now 入口](https://www.webshare.io/static-residential-proxy) |
| Webshare 独享 | 有独享要求时选 `Dedicated Static Residential` → 20 个 IP → 月付，再指定 `Singapore`。 | **US$42/月**，20 个独享静态 ISP IP。[独享产品价目和 Buy Now 入口](https://www.webshare.io/dedicated-static-residential-proxy) |
| IPRoyal | `ISP` → `Create a new order` → `Singapore` → `Quantity 1` → `24 Hours`。 | **US$1.80/24 小时起**，1 个 IP 的基础档。30 天公开价 **US$2.70/IP 起**。[ISP 价目](https://iproyal.com/isp-proxies/) · [进入购买后台](https://dashboard.iproyal.com/products/static-residential-proxies/) |

### Webshare 怎么下单

1. 在 `Static Residential` 产品页找到 `20` 和 `$6.00/mo` 那行，点 `Buy Now`。购买入口预选的是 20 个共享 ISP IP，国家仍需选择。已有账号时，从后台进入 `Plans & Pricing`，选 `Static Residential`。 [20 个共享 ISP IP 的官方结算入口](https://dashboard.webshare.io/express-checkout?autoRefreshFrequency=0&bandwidth=250&countries=%7B%7D&customAutomaticRefreshFrequencyPeriod=%22h%22&customProxyCount=100&customSubuserCount=3&is2xProxies=false&isCustomAutoRefreshFrequency=false&isCustomOnDemandRefreshes=false&isCustomProxyReplacements=false&isCustomSubuserCount=false&isHighConcurrency=false&isHighPriorityNetwork=false&isUnlimitedIpAuthorizations=false&isYearly=false&onDemandRefreshes=0&proxyCount=20&proxyReplacements=10&proxySubtype=%22isp%22&proxyType=%22shared%22&siteChecks=%5B%5D&source=static_resi_table_buy&subuserCount=3)
2. 到 `Choose Proxy locations` 搜索 `Singapore`。点 `Add`，在 `Selected locations` 填数量，再看订单摘要。没有 `Singapore` 时，按当前套餐和库存处理。需要保留地址时，把自动更换功能关掉。 [国家分配说明](https://help.webshare.io/en/articles/17577830-which-locations-are-available-on-each-plan) · [共享与独享说明](https://help.webshare.io/en/articles/8625115-what-types-of-static-residential-proxies-do-you-have)
3. 开通后从 `Proxy List` 复制分配到的静态代理地址、端口和认证信息。两端都选 SOCKS5 并使用同一条记录。 [Webshare 代理测试与凭据说明](https://help.webshare.io/en/articles/17731882-how-can-i-test-my-proxies-with-the-proxy-tester)

### IPRoyal 怎么下单

1. 打开 ISP 购买后台，登录后点 `ISP → Create a new order`。先选 `24 Hours`、`Singapore` 和 `Quantity 1`。在订单摘要确认实际报价。开通后到 `Proxy details` 选择 `SOCKS5`，复制地址、端口、用户名和密码。 [新加坡 ISP 产品](https://iproyal.com/proxies-by-location/asia/singapore/singapore/) · [下单与认证说明](https://help.iproyal.com/en/articles/7955587-how-to-use-isp-proxies)
2. 两台设备要**同时**使用且走不同前置时，要按静态服务商看到的来源 IP 算。不同前置即使来自同一个家用 Wi-Fi，也可能让 IPRoyal 看到两个来源。ISP 基础档每个代理同一时间支持一个来源 IP。需要同时接入两个来源时选 `Multi-device access`，核对加购总价后再下单。表中的 US$1.80 起价对应基础档。 [IPRoyal 同时在线设备规则](https://help.iproyal.com/en/articles/7222115-how-many-devices-can-i-simultaneously-use-with-isp-proxies)
3. 只试 24 小时，可在 `Order details` 关闭 `Subscription`，避免自动续订。准备续用同一个 IP 时，在订单到期前续费，并保持 `Fresh IPs every renewal` 关闭。 [续订说明](https://help.iproyal.com/en/articles/7827110-how-to-turn-on-subscription-for-isp-proxies) · [关闭订阅说明](https://help.iproyal.com/en/articles/10638146-how-to-cancel-isp-proxies-subscription)

如果还要买**前置订阅**，先选能短期试用、同时提供 Clash/Mihomo 和 Shadowrocket 格式的服务。确认桌面订阅含 `proxies` 节点，在手机上也能导入候选节点。从实际常用的网络选两条前置，分别测试完整链路，再决定是否续费。

购买前还要按实际用途核对目标域名，尤其是支付页会跨域加载的情况。供应商可能限制部分网站。本次在 Webshare 结算入口看到了安全支付组件加载失败的提示，未完成下单。试用期内用两台设备各打开实际要用的页面，再做一次出口 IP 对照。 [Webshare 受限网站说明](https://help.webshare.io/en/articles/8375298-are-there-any-blocked-websites-from-your-end)

## Mac · Clash Verge Rev

原先的桌面方案为每条订阅节点生成一条静态链路，并用「静态出口自动选择」测速。每条链路的 `dialer-proxy` 指向不同的前置节点，出口地址、端口和凭据共用。公开模板沿用这套结构，增加「静态出口手动选择」，并把 IPPure 加入静态分流。原有订阅规则继续参与匹配，脚本会在它们之前插入静态域名和 YouTube 规则，并保留订阅已有的直连或拒绝兜底。 [上游项目](https://github.com/dingxiaopi/clash-verge-static-ip) · [Mihomo 的 dialer-proxy 文档](https://wiki.metacubex.one/config/proxies/dialer-proxy/)

### 安装脚本

1. 在 Clash Verge Rev 的「订阅」页导入订阅并设为当前配置。先确认至少一条原始订阅节点能连通。
2. 下载 `.example.js`，复制为 `clash-verge-static-ip.local.js`。在副本顶部的 `staticProxy` 中填入 `server`、`port`、`username` 和 `password`。`port` 填数字。本文实测用 SOCKS5，只有服务商提供 HTTP 代理入口时才将 `type` 改成 `http`。
3. 在「订阅」页打开「全局扩展脚本」，把本地填好的脚本粘贴进去并保存。已有自定义脚本时，先保存副本。只需要对一个订阅应用时，可使用该订阅的扩展脚本入口。 [Clash Verge Rev 自定义脚本文档](https://www.clashverge.dev/guide/script.html)
4. 回到「代理」页，确认出现「静态出口自动选择」「静态出口手动选择」，以及 `静态链路 · <前置节点>`。打开系统代理或 TUN，使要测试的应用流量进入 Clash Verge Rev。系统代理适用于遵循 macOS 代理设置的应用。 [Clash Verge Rev 快速入门](https://www.clashverge.dev/guide/quickstart.html)

已安装旧版脚本时，从 `main` 重新下载模板，在本地副本填回原有静态代理信息，替换旧脚本。在「订阅」页点「重新激活订阅」，再到「代理」页对静态出口组重新测速。新版通过 `proxy-server-nameserver: [system]` 解析前置节点的服务器域名。Claude、IPPure 和 IP Coffee 等目标域名仍按各自规则和 DNS 策略分流。 [Mihomo DNS 配置说明](https://wiki.metacubex.one/config/dns/#proxy-server-nameserver)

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

### 可行性实测

- **iPhone 小火箭**已用原有 Webshare 静态出口切换两条前置。从香港前置切到新加坡前置并重连后，Safari 向 Claude 发出的两次请求显示同一个新加坡静态 IPv4。IPPure 和 IP Coffee 在手机上也都打开并自动显示同一地址。
- **Mac 现用 Clash Verge Rev**更换前置节点 DNS 后，静态组从 49 条中仅 1 条可用恢复到 39 条。规则模式下访问 Claude、IPPure 和 IP Coffee 的诊断地址均返回 HTTP 200，完整 IPv4 与 iPhone 上测到的静态出口一致。
- **Mac 公开模板**通过 Mihomo 1.19.33 配置校验、`GLOBAL` 手动组选项检查和 IPPure 规则优先级检查。独立测试实例的两条真实线路连接仍未通过，真实联网结果来自上面已部署的配置。
- **IPRoyal** 的官方规格支持这套配置所用的 SOCKS5 和用户名密码认证。IPRoyal 实机连通、两端同时走不同前置、支付表单，均未验收。能查到相同出口只能确认测试请求的路由。 [IPRoyal ISP 配置说明](https://help.iproyal.com/en/articles/7955587-how-to-use-isp-proxies)

## 常见问题

| 现象 | 从哪里排查 |
| --- | --- |
| Mac 一切到全局就出现某条日本节点 | 看 `GLOBAL` 当前选中的是原始节点还是静态链路。选择「静态出口手动选择」或一条带前缀的静态链路，再刷新检测页。 |
| 静态出口组大面积显示 `Error` | 先确认正在运行新版脚本，再重新激活订阅。旧版会把前置节点的解析交给一个固定的 DoH 端点，该端点不可达时，多个节点会一起失败。若新版仍有个别节点失败，单独测对应的原始前置，再测完整静态链路。 |
| 规则模式下 IPPure 显示前置节点的出口 | 检查 `DOMAIN-SUFFIX,ippure.com` 命中的第一条规则。新版将它和 `+.ippure.com` 的 DNS 策略都指向「静态出口自动选择」，并把对应路由放在订阅已有规则之前。保存并重新激活订阅后，查看 IPPure 的「My IP」。 |
| 两个检测页的 IP 不一致 | 在 Mac「连接」页查看两个请求的实际链路。确认客户端模式是「全局」还是「规则」，并检查检测页是否已完成自动查询。 |
| 能加载网页，检测结果一直空白 | 页面和检测请求可能经过不同域名。先等页面完成自动查询，再检查日志中的失败域名、目标规则及代理组。 |
| 只有某一条前置失败 | 先换另一条前置再测。订阅节点的测速结果和完整链路的可用性需要分别验证。 |
| 所有前置都失败 | 核对出口代理的协议、端口、认证和服务状态。先分别验证前置节点、静态代理，再排查完整链路。 |

## 来源与许可证

桌面脚本改编自 [dingxiaopi/clash-verge-static-ip](https://github.com/dingxiaopi/clash-verge-static-ip)，保留上游版权声明。本文和模板按 [MIT 许可证](LICENSE) 发布。填写过的 `.local.js`、`.local.conf`、订阅链接和含凭据的截图请留在自用设备。
