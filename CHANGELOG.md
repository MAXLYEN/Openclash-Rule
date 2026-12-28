# 更新记录

规则内容的更新与 [Openclash-Config](https://github.com/MAXLYEN/Openclash-Config) 模板的更新相互独立。

设计约定见 [docs/design-notes.md](docs/design-notes.md)，排查记录见 [docs/troubleshooting.md](docs/troubleshooting.md)。

---

## 2026-12-28

- Stripe 与 Kiro 改走新加坡出口（用户指定：现用新加坡卡和账单地址付款，支付出口与之一致；由 server-inventory 会话转达）。`SG_Domain` 排在 `US_Domain` 之前，Config 不用改
  - 从 `US_Domain` 迁入 `SG_Domain`：Stripe 与 Link by Stripe（`stripe.com`、`stripe.network`、`stripecdn.com`、`link.com`、`link.co`）、`kiro.dev`；`US_Domain` 原处留迁移说明
  - 按 [Kiro 官方防火墙域名](https://kiro.dev/docs/privacy-and-security/firewalls) 补 Kiro 专用主机：`DOMAIN-SUFFIX,kiro.aws.dev`（遥测）、`DOMAIN,kiro-prod-us-east-1.auth.us-east-1.amazoncognito.com`（Kiro Web 登录）。与其他 AWS 服务共用的 `q.*.amazonaws.com`、`desktop-release.q.us-east-1.amazonaws.com`、`cognito-identity.us-east-1.amazonaws.com`、`*.awswaf.com`、`*.signin.aws`、`*.awsapps.com`、SSO / OIDC、CloudWatch RUM、`a0.awsstatic.com`、`*.shortbread.aws.dev` 不迁，仍走 USNet
  - `stripe.uk` 留在 `UK_Domain`：它是 Stripe 英国站，原属用户英国金融分节（curve、monzo 同段）；结账与付款接口在 `stripe.com` 下，已随本次迁到新加坡
- `docs/ai-coding-routing.md` 把 Kiro 拆成单独一行；`docs/design-notes.md`「有意保留的例外」补记 Stripe / Kiro

## 2026-12-07

- GCash 主站与接口从 `PH_Domain` 移回 `JP_Domain`（用户确认）：`DOMAIN-SUFFIX,gcash.com`、`DOMAIN-KEYWORD,mynt`，`PH_Domain` 中的原条目以 `[已停用-分组冲突]` 注释停用
  - 依据：GCash App 登录超时；经 PH-SOCKS-1 访问 `mynt.xyz`、`www.mynt.xyz`、`mgs-gw.paas.mynt.xyz` 的 443 端口反复超时，同节点的 `www.gcash.com`、`coins.ph`、`www.maya.ph` 正常；PHNet 临时切到日本节点后接口有响应，App 能登录。推断是住宅代理上游屏蔽了 `mynt.xyz`，尚未向服务商确认
  - `DOMAIN,m-gcash-com.s3.ap-southeast-1.amazonaws.com` 留在 `PH_Domain`：移到 `JP_Domain` 会先被 `US_Domain` 的 `amazonaws.com` 截走，且经 PH 节点能连通。Coins.ph、Maya、OwnBank、globe 仍走 PHNet
- `docs/design-notes.md`：「有意保留的例外」补记 GCash，更正 `maya` / `globe` 所在文件，统计更新为 91 个平台、186 个文件、60 个占位空文件

## 2026-12-05（二）

- 菲律宾规则迁移第二步：Openclash-Config v2.32（`5e1eb72`）已把 `PH_Domain` 排在 `SG_Domain` 之后、`US_Domain` / `JP_Domain` 之前，`JP_Domain` 删除已迁到 `PH_Domain` 的 11 条菲律宾条目及其注释
- 按线上 V2 规则链模拟：11 条全部首命中 `PH_Domain`（PHNet），包括原先被 `US_Domain` `amazonaws.com` 截走的 GCash S3 主机；`mexc`、`csftr`、`tokenpocket` 等留在 JP 的条目仍走 JPNet
- 用户确认 `csftr`、`split`、`vbank`、`nextbank`、`tpwallet`、`tokenpocket`、`pst.net` 留在 `JP_Domain`，`.ph` 通用后缀不加

## 2026-12-05

- 新建 `PH_Domain` / `PH_IP`（后者为构建自动补的空占位），供 Openclash-Config 新增的菲律宾出口组（菲律宾住宅 SOCKS5 落地）引用，须排在 `JP_Domain` 之前。由 server-inventory 会话转达用户要求：菲律宾分流改走新的 PH 节点
  - 从 `JP_Domain` 复制 11 条菲律宾条目：Coins.ph（`coins.ph`、`coins.xyz`、`coinsapp.net`、`coinsph.zendesk.com`、关键字 `k0eilw`）、Maya（关键字 `maya`）、OwnBank（关键字 `ownbank`）、GCash / Mynt（`gcash.com`、`DOMAIN,m-gcash-com.s3.ap-southeast-1.amazonaws.com`、关键字 `mynt`）、菲律宾运营商（关键字 `globe`）；宽关键字与原注释照搬，语义不变
  - 分两步迁移：本次 `JP_Domain` 中的原条目先保留（只加说明注释，yaml 不变），避免 Config 接入前这些域名落到兜底；Config 把 `PH_Domain` 排在 `JP_Domain` 之前后，再从 `JP_Domain` 移除
  - 来源不明、未确认属于菲律宾的 `csftr`、`split`、`vbank`、`nextbank`、`tpwallet`、`tokenpocket`、`pst.net` 仍留在 `JP_Domain`；`.ph` / `com.ph` 通用后缀未加入（`telegra.ph`、`archive.ph` 等非菲律宾服务共用该顶级域）
  - 按 V2 规则链模拟：`m-gcash-com.s3.ap-southeast-1.amazonaws.com` 自 11-27 起已被更早的 `US_Domain` `amazonaws.com` 截走（现走 USNet），`PH_Domain` 须排在 `US_Domain` 之前才能命中
- `docs/design-notes.md` 刷新统计：规则集 176 → 184 个，平台 86 → 90 个，占位空文件 57 → 59 个
- 核对 V2 未引用的非空 / 带标记规则集，均为已知项，规则与 Config 均不改动：`UKNet_Domain`、`UKNet_IP`、`Others_Domain` 是冻结 v1 仍在引用的兼容文件；`Steam_CDN_Domain`、`Supercell_Domain` 已全部停用，v1 / V2 均已摘除。设计文档补记后两者不受 `dedupe.py` 管理，解释其「已停用且仍冗余」统计（699）与全库 `[已停用-冗余]` 标记数（703）的差额

## 2026-11-27

- `US_Domain` 补齐 AWS 全球官方域名规则（参考 `v2fly/domain-list-community` `data/aws`，排除中国区 `aws-cn` / `amazonaws-china.com`），统一走 `USNet`：
  - 新增 `.aws` 品牌顶级域（`DOMAIN-SUFFIX,aws`，覆盖 `signin.aws`、`api.aws`、`repost.aws` 等）、`amazonaws.com/.net/.org/.biz/.co.uk/.info/.tv`、`amazonwebservices.com`、`awsapps.com`、`awsstatic.com`、`aws.amazon.com`、`aws.a2z.com`、`aws.com`、`aws.dev`、`amazoncognito.com`、`amazonses.com`、`amazonworkdocs.com`、`amplifyapp.com`、`amplifyframework.com`、`awsapprunner.com`、`awsglobalaccelerator.com`、`awstrack.me`、`awswaf.com`、`cloudfront.com/.net`、`elasticbeanstalk.com`、`amzndns.*` 等 50 条精确 `DOMAIN-SUFFIX`
  - 原 `US_Domain` 中 12 条 Amazon Q Developer 专用端点由 `dedupe.py --apply` 自动标为 `[已停用-冗余]`（已由上方的 `amazonaws.com` / `amazonwebservices.com` / `aws` 同组覆盖）

## 2026-11-19

- 扩充 `US_Domain` 的支付中转、金融基础设施及美国主流金融机构规则（均走 `USNet`）：
  - **支付中转 / 网关 / 一键支付 / 收单**：新增 Stripe & Link by Stripe（`stripe.com`、`stripe.network`、`stripecdn.com`、`link.com`、`link.co`；`stripe.uk` 保留在 `UK_Domain`）、Square（`squareup.com`、`square.site`）、Paddle（`paddle.com`）、Lemon Squeezy（`lemonsqueezy.com`）、FastSpring（`fastspring.com`、`onfastspring.com`）、Gumroad（`gumroad.com`）、Authorize.Net（`authorize.net`）、Adyen（`adyen.com`）、Chargebee（`chargebee.com`）、Recurly（`recurly.com`）、BlueSnap（`bluesnap.com`）、2Checkout（`2checkout.com`），并补齐 Cash App 官方主域 `cash.app`
  - **BNPL / 跨境汇款 / 薪酬打款与银行连接基础设施**：新增 Affirm（`affirm.com`）、Remitly（`remitly.com`）、MoneyGram（`moneygram.com`）、Deel（`deel.com`）、Tipalti（`tipalti.com`）、Bill（`bill.com`），以及 Plaid（`plaid.com`）、Finicity（`finicity.com`）、MX（`mx.com`）、Yodlee（`yodlee.com`）、Dwolla（`dwolla.com`）、Privacy（`privacy.com`）、Lithic（`lithic.com`）、Marqeta（`marqeta.com`）
  - **美国主流银行与信用卡**：新增 Amex（`americanexpress.com`、`aexp-static.com`）、Citi（`citi.com`）、J.P. Morgan（`jpmorgan.com`、`jpmorganchase.com`）、U.S. Bank（`usbank.com`）、PNC（`pnc.com`）、Discover（`discover.com`、`discovercard.com`）、Ally（`ally.com`）、Goldman Sachs / Marcus（`marcus.com`、`goldmansachs.com`）、Morgan Stanley（`morganstanley.com`）、TD Bank（`tdbank.com`）、Truist（`truist.com`）、Bilt（`biltrewards.com`）、Synchrony（`synchrony.com`、`mysynchrony.com`）、USAA（`usaa.com`）、Navy Federal（`navyfederal.org`）
  - **美国主流券商 / 投资 / 合规稳定币与托管**：新增 Fidelity（`fidelity.com`）、Vanguard（`vanguard.com`）、E\*TRADE（`etrade.com`）、Betterment（`betterment.com`）、Tastytrade（`tastytrade.com`）、TradeStation（`tradestation.com`）、M1（`m1.com`）、Acorns（`acorns.com`）、Empower（`empower.com`）、Circle（`circle.com`）、Paxos（`paxos.com`）、BitGo（`bitgo.com`）、Bridge（`bridge.xyz`）

## 2026-11-13

- 为 Custom-Made 补充 115 网盘和下载客户端规则。将 `DOMAIN-KEYWORD,115` 改为有来源的域名后缀，覆盖官网、分享、文件与安装包下载，并加入 115 专用的 OSS 下载主机。
- 加入比特彗星、µTorrent、qBittorrent、迅雷极速版、闪电下载、eMule 和 aria2 的专用域名与适用的 BT 引导端点。记录比特精灵旧官网、下载站和闪电下载历史端点的当前状态。
- `Custom-Made_IP` 新增 115、µTorrent 更新、迅雷登录和公共 BT 引导节点的单地址规则。V2 模板需引用该 IP provider 后才能匹配纯 IP 连接。动态 CDN、P2P 对等节点和共享发布主机仍按现有规则分流。

## 2026-11-02（二）

- 封堵 `www.google-analytics.com` 等 Google 统计 / 遥测 / 验证域名走香港出口（用户指定）：
  - `Custom_Proxy_Domain`（③ 区强制代理，归 `Proxy` 组，默认香港池）中的 `DOMAIN-SUFFIX,google-analytics.com`、`DOMAIN-SUFFIX,googleanalytics.com`、`DOMAIN-SUFFIX,ssl-google-analytics.l.google.com`、`DOMAIN-SUFFIX,app-measurement.com`、`DOMAIN-SUFFIX,crashlyticsreports-pa.googleapis.com`、`DOMAIN-SUFFIX,recaptcha.net` 共 6 条以 `[已停用-分组冲突]` 注释停用，全部交由 ⑧ 区 `Google_Domain`（默认 `USNet`，不含香港与直连）走美区出口，彻底阻断向 Google 暴露香港 IP
  - 配合 Openclash-Config v2.26 将 `Bahamut_Domain` / `GEOSITE,bahamut` 改挂 `HKNet`（香港本地出口），运行 `dedupe.py --apply` 自动恢复 `GlobalMedia_Domain` 中 4 条巴哈姆特条目与 `ProxyGFWlist_Domain_2` 的 `recaptcha.net`（均仍被前置专用规则集提前命中，实际出口不变）

## 2026-11-02

- 封堵 Google 系域名直连暴露中国大陆 IP（用户指定：解决 Google 账号关联地区被判为 China）：
  - `Direct_Domain` 停用 `DOMAIN,clientservices.googleapis.com` 与 `DOMAIN,update.googleapis.com`（原 `[已停用-冗余] DOMAIN,dl.google.com` / `dl.l.google.com` 改标 `[已停用-分组冲突]` 防止自动恢复），全部交还 `Google_Domain` 走代理
  - `GoogleCN_Domain` 剩余 16 条规则全部以 `[已停用-分组冲突]` 注释停用（`265.com`、`2mdn.net`、`cache.pack.google.com`、`clickserve.dartsearch.net`、`crl.pki.goog`、`dl.google.com`、`dl.l.google.com`、`googletagmanager.com`、`googletagservices.com`、`gtm.oasisfeng.com`、`ocsp.pki.goog`、`recaptcha.net`、`safebrowsing-cache.google.com`、`toolbarqueries.google.com`、`tools.google.com`、`tools.l.google.com`、`www-googletagmanager.l.google.com`），不再向 Google 发出任何携带国内直连 IP 的请求

## 2026-11-01

- 按用户指定补充 Claude 规则：
  - `Claude_Domain` 新增核心、CDN / 静态资源、认证 / 内容、监控遥测与客服 widget 规则：`DOMAIN-SUFFIX`（`anthropic.com`、`sentry.io`、`statsigapi.net`、`intercom.io`、`intercomcdn.com`）、`DOMAIN`（`servd-anthropic-website.b-cdn.net`、`anthropic.com.cdn.cloudflare.net`、`anthropic.auth0.com`、`anthropic-com.ghost.io`、`browser-intake-us5-datadoghq.com`、`cdn.usefathom.com`）与 `DOMAIN-KEYWORD`（`datadog`、`sift`）；原有的 `DOMAIN-KEYWORD,anthropic` 注释停用（改由上述精确域名与后缀覆盖，避免在文件内把 `anthropic.com`、`servd-anthropic-website.b-cdn.net`、`anthropic.com.cdn.cloudflare.net`、`anthropic.auth0.com`、`anthropic-com.ghost.io` 5 条判为冗余停用）
  - `Claude_IP` 由空占位转为正式规则集，新增 Anthropic 官方 IP 段与自治系统号：`IP-CIDR,160.79.104.0/21,no-resolve`、`IP-CIDR6,2607:6bc0::/32,no-resolve`、`IP-ASN,399358,no-resolve`

## 2026-10-11

- 路由器 OpenClash 覆写规则的通用条目迁入规则库（用户决定：通用条目进规则库，冲突时以覆写为准；私有域名、IP 段、优先级覆盖类条目仍留在覆写）。覆写排在所有订阅规则之前，迁入后走向不变，Config 会话按 V2 顺序模拟过 107 个域名
  - `Custom_Direct_Domain` 新增：`apdcdn.com`、`ovscdns.com`、`nn.com`、`windows.com`、`xboxlive.cn`（不加会被更早的 `Microsoft_Domain` 截走）、`download.nvidia.com`、`iosapps.itunes.apple.com`、`crashlytics.com`、`inmobi.com`、`inner-active.mobi`、`mobilefuse.com`、`ip-api.com`，关键字 `oray`、`leigod`、`bemyeyes`、`yoomoney`、`yandex`、`2gis`、`mirconnect`
  - `Custom-Made_Domain` 新增 `uhdnow.com`、`jable.tv`、`mushroomtrack.com`、`hanime1.me`，`AU_Domain` 的同名条目停用（覆写一直送 Custom-Made；09-25 定的 mushroomtrack 走 AU 从未生效）
  - `UK-wifi-call_Domain` 新增 `gsp-ssl.ls.apple.com`（与 `gspe1-ssl` 同类）
  - 停用：`Custom_Proxy_Domain` 的 `crashlytics.com`、`US_Domain` 的 `inmobi.com` / `inner-active.mobi` / `mobilefuse.com`、`US-wifi-call_IP` 的 6 个留在覆写里直连的 IP 段
  - 与此前规则库方向相反、按覆写为准的三项：`crashlytics.com` 直连（09-25 为币安改走代理，被覆写压住未生效）、`ip-api.com` 直连（IP 查询服务中的例外）、Talkatone 广告 SDK 整域直连（`TalkatoneAds_Domain` 的 `ads.inmobi.com` 等不再拦截，有意行为）
  - 同时按 Config v2.16 / v2.17 的组合并跑 `dedupe.py --apply`：`GlobalMedia_Domain` 5 条与 `Bahamut_Domain` / `AppleTV_Domain` 同组冗余，已停用，出口不变
- 从 `US_Domain` 拆出 `Meta_Domain` / `Meta_IP`（59 条 Meta 一方域名：Facebook、Instagram、Threads、Messenger、WhatsApp、Quest / Oculus、Workplace、fbcdn 等），供 Openclash-Config v2.17 新增的 Meta 组（默认 USNet）引用，排在 `GEOSITE,meta` 之前。原先这些域名大多先被前移的 `GEOSITE,meta` 截走，留在 `US_Domain` 里基本是死规则。`meta.ai`、`muse.ai`、`llama.com`（Meta AI 类，需美国出口）留在 `US_Domain`；`auth.meta.com`、`accountscenter.meta.com` 仍在 `USAlt_Domain`。`Meta_IP` 为空占位，Meta 的 IP 由 Config 的 `GEOIP,facebook` 覆盖
- 按 Config v2.16 的组名调整跑 `dedupe.py --apply`，不改变实际出口：`HK_Domain` 改归 HKNet 后，原先与它同组冗余的 33 条 GFW 列表条目恢复（仍被更早的 `HK_Domain` 截走）；Netease / Xiaomi / Domestic TV 合并为 Domestic 后，`ChinaMedia_Domain` 里 6 条网易云音乐 / 小米条目与 `NetEaseMusic_Domain` / `XiaoMi_Domain` 同组冗余，已停用
- `Game_Domain` 的 `DOMAIN-KEYWORD,telephony` 保持不变：用户 2026-09-24 已确认在用、列为有意保留（Config 会话已撤回停用请求）
- `EUNet_Domain` 补 `DOMAIN,shortsgp.im.qcloud.com`（腾讯云 IM 国际版新加坡接入点）：Bybit EU 的连接日志里它落到 `China_Domain` 直连、暴露国内 IP，同一 IM 的 `*.my-imcloud.com` 走德国。原因是 09-24 停用了 `im.qcloud.com` 整域（国内 App 共用）；只收这一个国际版主机，国内 App 走国内接入点不受影响。直接连 IP 的那路（`43.158.111.212:9950`）落在为海外腾讯游戏保留的 `Game_IP` 大段里，IP 会轮换，不单独处理

## 2026-10-10

- Bybit Global 与 Bybit EU 分开分流（用户指定：Global 不能走欧洲出口，EU 必须走欧洲）：新增 `BybitEU_Domain` / `BybitEU_IP`，收录 EU 专用的 `bybit.eu`、EU App 的 AppsFlyer 编号 `iyzy2h`、只在 EU 日志出现的 `t1.bycsi.com`；Config 需排在 `Bybit_Domain` 之前、指向 EUNet。`Bybit_Domain` 改作 Global 专用，由 Config 改指向新建的 Bybit Global 组（只含不在 Bybit 受限名单上的 AU / BR，默认 AU；新加坡、香港、美国、日本均受限）
- `Bybit_Domain` 补 Global App 的 AppsFlyer 编号 `m3ond3`、两个 App 共用的统计 / A/B 测试主机（`ffe390….de`、`ffbbbdc6….com`，按用户决定跟 Global 走），以及腾讯图灵盾反欺诈 `turingfraud.net`（原先被 `GEOSITE,cn` 直连，把国内 IP 报给 Bybit 风控）。依据为用户 10-10 的两份连接日志
- 网关模式区分不了流量来自哪个 App：两个 App 共用的域名只能选一个出口，`bycsi.com` 除 `t1` 外的子域都跟 Global
- Config v2.15（df6a229）引用后，`EUNet_Domain` 的 `DOMAIN-KEYWORD,bybit` 不再与 `Bybit_Domain` 同组，由 `dedupe.py --apply` 恢复；它仍被更早的 `Bybit_Domain` 截走，出口不变

- Cloudflare 官网与控制台登录改走代理（用户指定）：`Custom_Proxy_Domain` 新增 `cloudflare.com`、`www.cloudflare.com`（含 `cf-assets` 静态资源）、`dash.cloudflare.com`（含 Zero Trust 的 `one.dash`）、`api.cloudflare.com`、`challenges.cloudflare.com`（登录页 Turnstile 人机验证）、`cloudflareaccess.com`（Zero Trust Access 登录）。`Custom_Direct_Domain` 原有的四条直连以 `[已停用-分组冲突]` 注明
- 仍不用 `cloudflare.com` 整个后缀：`apple-relay` / `cp4`（Apple 专用代理）继续走 USNet，`speed.cloudflare.com` 走 Speedtest，`cdnjs.cloudflare.com` 等其余主机按原有规则
- 副作用：其他网站嵌入的 Turnstile 验证也随 `challenges.cloudflare.com` 走代理；Cloudflare DDNS 通过 `api.cloudflare.com` 更新时请求体里带着 IP，走代理不影响结果

## 2026-10-06

- 新增 `USAlt_Domain` / `USAlt_IP`：「美国备用出口」名单，供 Openclash-Config 的锚点组 USAlt（RackNerd 优先，挂了退回常用美国节点）引用，排在 ③ 区末尾、早于所有平台规则和 `US_Domain`。按出口要求而非平台命名，以后其他平台遇到同样问题也加到这里
- 第一批收录 Meta AI：`DOMAIN-SUFFIX,meta.ai`、`DOMAIN,auth.meta.com`、`DOMAIN,accountscenter.meta.com`。依据：常用美国节点（AS2914 NTT America）被 Meta 降级，`api.meta.ai/v1/models` 只返回 1 个模型、`dev.meta.ai` 跳 `/unavailable?reason=geo`；RackNerd（AS36352）返回全部 8 个模型、浏览器可正常使用。两者在 ipinfo 上都是 US / Los Angeles，问题在 IP 类型或信誉
- `meta.com`、`facebook.com` 整个后缀不收，Quest、商店、Facebook 继续走 USNet；`US_Domain` 里的 `meta.ai` 保留，Config 引用后它被 USAlt_Domain 先命中，冗余分析会归为 C 类异组冲突，不自动停用
- `USAlt_IP` 为空占位（暂无可单独归属的 IP 段）
- 结论：`www.facebook.com` 不加入 `USAlt_Domain`。用户实测 USNet 用常用美国节点、只有 Meta AI 走 RackNerd 时，`dev.meta.ai` 可正常登录（Openclash-Config `docs/architecture.md` 第六节同步记录）

## 2026-09-30

- `Custom-Made_Domain` 新增 `DOMAIN,origin-a.akamaihd.net`（EA app 下载 CDN）。原先命中 ⑤ 区 `GEOSITE,category-game-platforms-download` 直连，实测只有 22～72 kB/s；Custom-Made 位于 ③ 区、默认 Global Direct，平时照旧直连，下载慢时在面板切到 Proxy。只收这个主机名，不用 `akamaihd.net` 后缀（通用 CDN）。`EA_Domain` 里的同名条目本来就被上述 GEOSITE 截走，现由 Custom-Made 先命中
- `Custom-Made_Domain` 不再是空规则集；Openclash-Config `validate_ini.py` 的 `INTENTIONALLY_EMPTY` 需相应撤掉（由 Config 会话处理）

## 2026-09-29

IP 检测站点只保留 PConline 直连（用户指定），其余一律走代理：

- `IPCheck_Domain` 新增国内 IP 检测（`ipip.net`、`cip.cc`、`ip.cn`、`ipw.cn`、`ip138.com`、`ip.3322.net`、`myip.la` 等）；本规则集排在 `China_Domain` / `GEOSITE,cn` 之前，原先这些站点直连。`China_Domain` 的 `ipip.net`、`chaipip.com` 以 `[已停用-分组冲突]` 注明
- `IPCheck_Domain` 新增 IP 质量 / 泄漏检测（`ping0.cc`、`ipcheck.ing`、`ip.skk.moe`、`ippure.com`、`browserleaks.com`、`ipleak.net`、`whoer.net`、`ipqualityscore.com` 等）和境外定位接口（`ipgeolocation.io`、`ipwho.is`、`ipregistry.co`、`maxmind.com` 等）。`browserleaks.com` 原先被 `GEOSITE,cn` 直连
- 保持直连：PConline（`whois.pconline.com.cn`）；功能性直连 `ipinfo.io`（小雅）与路由器 DDNS 取公网 IP 的地址不在此列
- `ip-api.com` 仍由更早的 `GEOSITE,talkatone` 命中进 Talkatone 组，同样走代理

## 2026-09-26（AI 编程模型与 Meta 分流）

- `US_Domain` 补充 OpenCode Zen（含免费模型接口 `opencode.ai`）、模型目录 `models.dev`、OpenRouter，以及 Replit、Lovable、Bolt、v0、Factory、Amp、Sourcegraph、Cline、Kilo、Continue、Junie、Tabnine、Kiro、Qoder 等编程平台的一方域名；Trae 国际站从 SGNet 调整至 USNet。
- 补充 Amazon Q Developer 官方专用接口与代码扫描/转换存储桶，并在 `Gemini_Domain` 中单独收录 Firebase Studio，避开对共用 AWS / Google 域名的扩大分流。
- 新增 `AI_Coding_US_Domain`，供 Config 在 GitHub 规则之前匹配 Copilot 专用域名；GitHub 共用的登录页与 API 仍按 GitHub 策略处理，避免扩大普通 GitHub 流量的影响范围。
- 按最终路由要求，撤销 `meta.ai` / `meta.com` 的 UKNet 例外，将两者及其子域改回 USNet；Meta 一方域名在本规则库目标策略组统一为 USNet。实际出口仍需核对路由器上 USNet 当前所选节点。
- `meta.com` 及其子域跟随 `meta.ai` 改走 UKNet，覆盖 Meta 英国官网与 `ai.meta.com`；Muse 继续保持 USNet。
- `meta.ai` 及其子域从 USNet 改为 UKNet：用户在原美国出口看到地区不可用提示；英国已在 Meta 公布的支持地区中。Muse 保持 USNet。
- 补齐 Meta Muse 的独立入口 `muse.ai`，连同 `auth.muse.ai` 等子域走 USNet；`meta.ai` 原已在 USNet 规则中。
- 补齐阶跃星辰 StepFun / Step Code：中国站 `stepfun.com`（含 API 和安装资源）直连，国际站 `stepfun.ai`（含 API）走 USNet；以官方中国站 / 国际站说明区分。
- `US_Domain` 收录 Meta 官方社交、模型 API、开发者与 Oculus 一方域名，以及 Devin、Windsurf、Cursor、Z.ai 和 Kimi 国际平台的站点与 API；`Game_Domain` 停用先于 US 命中的 `fbsbx` 关键字。
- 补充 OpenAI、Claude、GitHub Copilot 的独立服务域名；DeepSeek、BigModel、Kimi 国内站与 Qwen 国内入口放入早于通用 AI geosite 的直连规则。
- 阿里云百炼按官方 API 接入地域分别进入北京直连、新加坡、美国、香港、东京、法兰克福对应策略组；完整主机名、地区依据与待配合的 Meta IP 分流见 [编程模型网站与 API 分流规格](docs/ai-coding-routing.md)。
- 手工维护和提交 `rules/list` 源文件；推送后由 GitHub Actions 构建、校验并提交 `rules/yaml` 产物，不在本地手工修改或上传 YAML。

---

## 2026-09-25（十二）

币安 App 被识别为国内 IP：日志里的连接全部走代理，排查出 App 内嵌 SDK 的上报端点被规则直连——服务端按来源 IP 记录地区。

- `Custom_Proxy_Domain` 新增统计 / 崩溃上报 / 归因 SDK：`app-measurement.com`、`google-analytics.com`、`googleanalytics.com`、`ssl-google-analytics.l.google.com`（Firebase Analytics）、`crashlytics.com`、`crashlyticsreports-pa.googleapis.com`（Crashlytics）、`appsflyer.com`、`adjust.com`。原先由 `GoogleCN_Domain`、`GEOSITE,google-cn`、`Direct_Domain` 直连；`Custom_Proxy_Domain` 排在它们之前才截得住。`Direct_Domain` / `GoogleCN_Domain` 的同名直连条目以 `[已停用-分组冲突]` 注明
- `Binance_Domain` 新增 `DOMAIN-KEYWORD,addfd325e6e3`：币安在反欺诈服务 Forter 上的商户编号（日志中的 `addfd325e6e3.cdn4.forter.com` 等），原先落到 `Amazon_IP` 走香港，与主站 SG 出口不一致
- `IPCheck_Domain` 明确收录境外 IP 查询服务（`ipify.org`、`ifconfig.me`、`icanhazip.com`、`ip.sb` 等），走代理；原先大多落到 FINAL，结果相同
- 保持直连（用户指定）：`Custom_Direct_Domain` 的 `ipinfo.io` 与路由器 DDNS 取公网 IP 用的 `checkip.dyndns.org`、`ifconfig.co`、`api.myip.com`、`ipapi.co`、`ip6.seeip.org`、`members.3322.org`；国内 IP 查询（IPIP.NET、PConline、`ip.cn` 等）由 `China_Domain` / `GEOSITE,cn` 直连

## 2026-09-25（十一）

按 MEXC App 的连接日志，把 MEXC 全部连接统一到 JPNet（用户要求必须走亚洲出口）：

- `EUNet_Domain` 停用 `mexc`、`greentreeone`、`mocortexh` 三个关键字（`[已停用-分组冲突]`），移入 `JP_Domain` 的 `#mexc` 段。日志中 `tracking.mexc.cg`、`www` / `otc` / `affiliates.greentreeone.com` 走的是 EUNet（德国），而同一 App 的 `mocortech.com`、`payapptoday.com`、`gotoda.co` 早已在 `JP_Domain`——`EUNet_Domain` 排在 `JP_Domain` 之前，关键字先命中。`mocortexh` 疑为 `mocortech` 的笔误，随同迁移，保证不会再有 MEXC 相关域名落到欧洲
- 未处理：App 内 Google 登录的 `oauth2.googleapis.com` 属于 Google 通用接口，仍走 Google 组；`EUNet_Domain` 的交易所通用 SDK 关键字（`pushsdk`、`mixpanel`、`onesignal` 等）被多家交易所共用，按域名无法区分 App，保持 EUNet

## 2026-09-25（十）

Openclash-Config v2.10 撤除内联内容规则（规则内容一律放本仓库）后，把归属在规则内容层面恢复，并处理同日覆盖复查的两项：

- 新增成对的 `CryptoCom_Domain` / `CryptoCom_IP`（IP 侧为占位）：`crypto.com` 原靠 Config 的内联 `[]DOMAIN-SUFFIX,crypto.com` 归 Cryptocurrency 组，撤除后首命中落到 `SG_Domain`（SGNet），切换 Cryptocurrency 组时不跟随。`SG_Domain` 的 `crypto.com` 以 `[已停用-分组冲突]` 停用。单独成集而不放进 `OKX_Domain` / `Binance_Domain`，避免串味。**需要 Config 在 `OKX_Domain` 之前引用、挂 Cryptocurrency 组**；引用前由 ⑨ 之后的 `GEOSITE,category-cryptocurrency` 兜底，同样落在 Cryptocurrency 组
- `Netflix_Domain` 停用 `DOMAIN-KEYWORD,netflix`（`[已停用-范围过宽]`）：它排在 `Emby_Domain` 之前，截走了 Emby 服 `notnetflix.cos.cat`。上游 v2fly、MetaCubeX geosite:netflix、blackmatrix7 Netflix 列表都没有这个关键字，其后缀本文件已全部收录，Netflix 实际域名不受影响。被它判为冗余的 `netflixdnstest` 关键字由 `dedupe.py` 恢复。`GlobalMedia_Domain` 的 `dashasiafox.akamaized.netflix` 随之由 Global TV 接管。不需要改 Config
- 新增成对的 `HuluJP_Domain` / `HuluJP_IP`（IP 侧为占位）：`hulu.jp`、`happyon.jp`、`hjholdings.jp`、`streaks.jp`、`yb.uncn.jp`（与 blackmatrix7 HuluJP 列表一致）和 HJ Holdings 的 `prod.hjholdings.tv`。日本 Hulu 需要日本 IP，原在 `Hulu_Domain` 跟着 Hulu 组走 USNet；按「仅共用地区节点的归锚点组」归 JPNet（先例 `AppleAI_Domain` → USNet）。`Hulu_Domain` 的这 6 条以 `[已停用-分组冲突]` 停用；`GlobalMedia_Domain` 的同名条目本就是异组冲突，不动。**需要 Config 在 `Hulu_Domain` 之前引用、挂 JPNet**——geosite:disney 含 `+.hulu.jp`，也必须排在 `GEOSITE,disney` 之前。引用前 `hulu.jp` 落到 Disney+、其余 5 个落到 `GlobalMedia_Domain`（Global TV），都不是日本出口
- `Direct_Domain` 补 14 个国内游戏站：`Game_Domain` 的 `pubg`、`roblox`、`supercell`、`brawlstars` 关键字把它们带进 Game Platform。其中 `brawlstars.cn`、`pubghelper.com`、`pubgno1.cn`、`pubgtool.com`、`roblox.cn`、`roblox.qq.com`、`robloxdev.cn`、`supercellcommunity.cn`、`supercellsupport.cn` 在 v2fly category-games-cn（但不在 Config ⑦ 引用的 `category-games@cn` 里），`cnpubg.com`、`pubg.plus`、`pubg8x.com`、`pubgkam.com`、`pubgzh-cn.vip` 在 geosite:cn。关键字不收窄：上游 pubg 列表只有 `pubg.com`、`playbattlegrounds.com`、`kraftonde.com`，收窄会断 `pubgmobile.com` 等
- 未处理：`igamecj`、`gpubgm`、`amsoveasea`、`onezapp`、`tdatamaster`、`vasdgame`、`wetest*`、`supercell.com`、`clashroyaleapp.com`、`proximabeta`、`anticheatexpert`、`hk/nagcloudcs` 虽在 geosite:cn，实为海外游戏基础设施或已列入有意保留

## 2026-09-25（九）

按连接日志修正 LINE 日本版与 Yahoo 的分流：

- `GlobalMedia_Domain` 停用 `line-cdn.net`、`line-scdn.net`（`[已停用-分组冲突]`）：LINE 全站通用的静态资源 CDN 排在 `JP_Domain` 之前，LINE 的图片、贴图、动态、新闻一直走 Global TV（HK），只有 `line.me` / `line-apps.com` 走 JPNet。现由 `JP_Domain` 接管；LINE TV 台湾版的 `linetv.tw` 仍留在 GlobalMedia
- `GlobalMedia_Domain` 停用 `s.yimg.jp`（原为已停服的 GYAO!），由 `JP_Domain` 的 `yimg.jp` 接管
- `JP_Domain` 补 `line-home.flvcdn.net`（LINE 首页视频，日志中落到 FINAL；`flvcdn.net` 用途不明，只收这个子域）和上游 geosite:line 的其余域名（`lin.ee`、`linegame.jp`、`linemobile.com` 等）
- Yahoo 全球主站与公共资源定到 JPNet（用户指定）：`JP_Domain` 补 `yahoo.com`、`yahoo.net`、`yimg.com`、`yahoodns.net`、`yahooinc.com`、`yusercontent.com`、`ymail.com`，原先走 GFW 列表（Proxy=HK）。各国分站（`yahoo.com.hk`、`yahoo.com.sg`、`yahoo.co.uk` 等）仍归各自地区

## 2026-09-25（八）

规则覆盖复查（首次把链上 GEOSITE 按 MetaCubeX 文本版展开做首命中模拟），并与另外两份独立分析交叉核对：

- `dedupe.py` 判定修正：首命中改取**链上最早**的覆盖项，而不是最具体的后缀；ini 里的内联域名规则（`[]DOMAIN-SUFFIX,crypto.com`）参与遮蔽判定。旧逻辑把 `User_Domain` 的 `u2.dmhy.org` 判成撞上 `PrivateTracker_Domain` 的同名条目（异组），实际先被同组 `Custom_Proxy_Domain` 的 `dmhy.org` 命中——现已停用；`ProxyGFWlist_Domain_1` 的 `google.eu` / `.hk` / `.us` 实际被 `Google_Domain` 先命中（异组），不属冗余，已恢复（出口不变）
- `ChinaMedia_IP` 的 29 条 `IP-CIDR6,::ffff:<IPv4>/128` 永远不会命中：内核把 IPv4 目标按 4 字节地址比较，IPv4 不匹配 IPv6 前缀。26 条转为 `IP-CIDR,<IPv4>/32`；3 条 `198.18.*` 是 fake-IP 虚拟地址（从连接日志误抄），停用而不转换。`build.py` 对这两类写法告警（`198.18.0.0/15` 整段作保留地址直连不告警）
- `tmall.hk`、`jd.hk`、`xiumi.us` 加入 `Direct_Domain`：`China_Domain` 里的同名直连规则排在 `ProxyGFWlist_Domain_1` 的 `.hk` / `.us` 顶级域后缀之后，从未命中，天猫国际、京东国际一直走代理
- 过宽关键字收窄（依据：上游 v2fly 列表或官方域名）：`JP_Domain` 的 `gcash` → `gcash.com` + `m-gcash-com.s3.ap-southeast-1.amazonaws.com`（原先截走 `BR_Domain` 的 `ngcash`）；`US_Domain` 的 `tubi` → `tubi.io` / `tubi.tv` / `tubi.video` / `tubitv.com`，`chime` → `chime.com` / `chimebank.com`（原先命中长隆 `chimelong.com`）；`BR_Domain` 的 `neon` 停用，`neon.com.br` 已由同文件的 `com.br` 覆盖
- `HK_Domain` 的 `mushroomtrack` 关键字停用，由 `AU_Domain` 的 `mushroomtrack.com` 接管（走 AUNet）
- `HK_Domain` 的 `biya`（BiyaPay）没有 App 实际域名依据，保留关键字；被它误伤的必要商城 `biyao.com` 加入 `Direct_Domain`
- 按上游 geosite 补漏：`Gemini_Domain` +30（Gemini CLI / Code Assist、NotebookLM、Antigravity、Jules、Flow、`ai.studio` 等，原先被 `Google_Domain` 截进 Google 组）；`Snap_Domain` +3（`sc-static.net`、`sc-gw.com`，原先落到 FINAL）；`Telegram_Domain` +3（Fragment、TON）；`Nvidia_Domain` +1
- 未处理：交易所类关键字（`htx`、`bwb`、`bingx`、`blockchain`、`okx`）误伤少量冷门国内站点，按「交易所出口一致」的约定保留；`SG_IP` 唯一的 `43.128.0.0/16` 被 `Game_IP` 的腾讯云段覆盖，是保留海外腾讯游戏大段的代价
- Openclash-Config 侧另行处理：Hulu 被前面的 `GEOSITE,disney`（含全部 Hulu 域名）截进 Disney+；`category-entertainment` 先于 `category-games`，游戏兜底大半落到 Global TV；`category-games` 把 4399 等国内游戏站带进代理；Emby 的 `notnetflix.cos.cat` 被 `netflix` 关键字截走

## 2026-09-25（七）

来自 Openclash-Config 会话的交叉检查，逐条核实后处理：

- `dedupe.yml`：`config-updated` 带来的提交号先校验格式（7–40 位十六进制）再拼进 URL；`--ini` 参数改用数组传递，不经分词；加 `pipefail`，拉取配置失败时运行变红，而不是带着空报告通过
- 新增 `check-token.yml`：每周一检查 `DISPATCH_TOKEN` 是否仍能访问 Openclash-Config、剩余有效期是否不足 14 天。通知步骤是 `continue-on-error`，token 过期后运行仍是绿的，对方也只是「收不到通知」，以前没有任何地方能发现。反方向由 Config 的 `build-ini.yml` 检查
- `validate.py` 增加规则类型白名单（`DOMAIN-SUFIX` 这类拼写错误会被 classical provider 跳过、静默失效）；IP 规则检查 CIDR 可解析、ASN 为数字、带 `no-resolve`。主机位与地址族不符仍只由 `build.py` 告警——规则照样生效，不值得阻断发布
- 收窄过宽关键字：`EUNet_Domain` 的 `n26` → `DOMAIN-SUFFIX,n26.com`（原写法命中 `cdn26`、`sn26` 等编号主机名，同段已有 `number26`、`tech26.de`）；`China_Domain` 的 `moke` 停用，恢复被它顶掉的 `DOMAIN-SUFFIX,moke.com`（原写法命中 `smoke`）
- `HBO_Domain` 停用 `braze`、`branch`：通用推送 / 归因 SDK，所有 App 的这类流量都会被带进 HBO 组；`branch` 还是常见词。与 `UK_Domain` 已停用 `braze.com`、`branch.io` 的处理一致
- `docs/design-notes.md`：合并同源表改为 `UK_Domain` / `UK_IP`，注明 `UKNet_*`、`Others_Domain` 是 v1 兼容文件；写明 dedupe 只按 V2 顺序判断、对冻结的 v1 可能误停
- 未处理：`BR_Domain` 的 `neon`（意图应是巴西 Neon 银行，会误中 `neon.tech`），需要该 App 实际连接的域名才能收窄；`UKNet_Domain` 的 `argent` 只被冻结的 v1 引用，不动

## 2026-09-25（六）

- `dedupe.py` 新增【D IP 覆盖】报告：按规则链做 IP-CIDR 的首命中模拟，列出被更早的段完整包含的条目（分异组 / 同组）与遮蔽最多的段。**只报告不处理**——链上夹着看不到的 GEOIP 行，且大量重叠来自官方段之间，是否处理需要人工判断。首命中取链上最早的包含段；与逐条两两比较的实现核对结果完全一致（当前异组 228 条、同组 119 条），耗时约 0.3 秒
- 当前报告中遮蔽最多的是 `Apple_IP` 的 `17.0.0.0/8`（覆盖 `China_IP_1` 里 56 段 Apple 中国机房）；同组覆盖主要是 `ChinaCompany_IP` 被 `China_IP` 完整包含（93 条）
- GEOSITE / GEOIP 仍不展开：路由器实际使用的 geodata（Loyalsoldier / MetaCubeX）与 v2fly 不完全一致，展开后的结论可能与真实行为不符

## 2026-09-25（五）

- `build.yml` / `dedupe.yml` 运行环境由 `ubuntu-latest` 固定为 `ubuntu-24.04`：GitHub 自 2026-10-19 起将 `ubuntu-latest` 迁移到 Ubuntu 26，固定版本避免运行环境在无改动的情况下变化。Openclash-Config 同步处理

## 2026-09-25（四）

与 Openclash-Config 联合复查：两个仓库的自动化衔接。

- `build.yml` 通知 Openclash-Config 时改传**含产物的 bot 提交号**（原为触发构建的源提交，其上 `rules/yaml` 还是旧的）；配合对方改为按提交号校验，推送后立即触发的校验不再读到自建镜像约 5 分钟前的旧内容
- `dedupe.yml` 接入反向通知：收到 `config-updated` 时按对方提交号读取 V2 规则链，只出报告；有待停用 / 恢复项或引用缺失时打 `::warning::`，不再只躺在 Summary 里。发送端在 Openclash-Config，需要其配置 `RULE_DISPATCH_TOKEN`
- `build.yml` / `dedupe.yml` 推送产物失败时 rebase 后重试（最多 3 次，冲突即中止），与 Openclash-Config 对齐——只改 README / docs 的推送不触发构建、不受 concurrency 保护，会与 bot 推送撞车
- README：配套仓库链接由已不存在的 `Custom_OpenClash_Rules` 改为 `Openclash-Config`；删除「时效敏感规则直接用 raw 地址」的建议（OpenClash 会改写 raw 地址致缓存刷新失效，Openclash-Config 的校验已将其判为错误）
- `docs/design-notes.md`「与 Openclash-Config 的边界」补充双向通知与密钥说明
- `build.yml` 刷新 jsdelivr 缓存改为按本次运行前后远端 main 上的 `rules/yaml` 变化决定：此前只看 bot 提交，本地生成 yaml 一起推送时 bot 无可提交，一个都不刷（如 `b57c37a` 改了 5 个 yaml，CI 打印「无 yaml 变动」）。与 Openclash-Config 的同类修复一致
- `dedupe.yml` 以 apply 模式推送后补做刷新 jsdelivr 缓存与通知 Openclash-Config（`rules-updated`，携带推送后的 HEAD）：它用 `GITHUB_TOKEN` 推送，不会触发 `build.yml`，此前这两步都不执行，规则集被清空只能等对方每周一的定时校验发现

## 2026-09-25（三）

构建校验补强与文档同步。

- `build.py` 新增告警：IP-CIDR 含主机位 / 无法解析 / 与地址族不符（本次修正的 `/16` 误写即此类，内核按掩码截断不会报错）；单文件超过 2500 条分片上限（`China_IP_1` / `_2` 已满，新增请加到 `_3`）
- `validate.py` 改为 list 与 yaml **逐条比对内容与顺序**，不再只比条数——两边各错一条时条数相同，原先会漏掉
- `docs/design-notes.md`：现状数字更新（172 个文件 / 84 个平台 / 55 个占位）；章节重新编号、去掉重复分隔线；新增「停用标记与有意保留」一节，写明 `[已停用-冗余]` 仅限 `dedupe.py` 使用，以及复查时不必再报的有意保留项
- `docs/troubleshooting.md` 章节重新编号；README 的告警与校验说明同步
- 下方 2026-08-05 的遗留事项逐条标注当前状态

## 2026-09-25（二）

全面复查的 IP 规则项（均为 `no-resolve`，只影响按 IP 直连的流量：游戏对战、语音、P2P 等）。依据 AWS 官方 `ip-ranges.json` 的区域字段。

- `Amazon_IP` 停用 44 段 AWS 中国区（cn-north-1 / cn-northwest-1）：排在 `China_IP` 之前，国内按 IP 访问 AWS 北京 / 宁夏的服务会走 Proxy；现由 `China_IP` 直连
- `Netflix_IP` / `GlobalMedia_IP` 各停用 29 段 ≤/16 的 AWS 整区大段（us-east-1 / us-west-2 / eu-west-1 等，每个文件约 520 万地址）：排在游戏与 Amazon 之前，截走了 `Supercell_IP` 与 `Game_IP` 的服务器段。Netflix 自有 CDN 段不受影响
- 修正 5 段带主机位的 CIDR：`ProxyGFWlist_IP` 的 `108.168.174.0` / `174.37.243.0` / `75.126.150.0` / `69.171.235.0` 由 `/16` 改为 `/24`（相邻条目均为 /27、/30 精确段，/16 为误写，实际生效范围是整个 /16）；`China_IP_1` 的 `185.188.32.1/28` 规范为 `185.188.32.0/28`（效果不变）
- 保留：`Game_IP` 的 68 个云厂商 /16（海外游戏服务器）、`EUNet_IP` 的 12 个 /16（交易所）

## 2026-09-25

全链路复查的低风险项。

- 停用 5 个宽泛 / 无效 keyword：`US_Domain` 的 `claude`（`Claude_Domain` 已同组完整收录）与 `backpack`（同文件已有 `backpack.app` / `backpack.exchange`）、`HK_Domain` 的 `backpack`、`UK_Domain` 的 `argent`（未在使用，命中 argentina）、`Direct_Domain` 的 `wb_ad`（含下划线恒不命中）
- B 站 / 爱奇艺国际版改走 Global TV：`ChinaMedia_Domain` 停用 7 条国际版条目（`bilibili.tv`、`biliintl.co/.com`、bstar 静态与 CDN），缺的补进 `GlobalMedia_Domain`；`GlobalMedia_Domain` 停用 `v.smtcdns.com/.net`（腾讯视频国内外共用）。**需配合 Openclash-Config 把 `ChinaMedia_Domain` 移到 `GlobalMedia_Domain` 之后**，否则 `ChinaMedia` 的 `bilibili` / `qiyi` keyword 与 `iqiyi.com` 后缀仍会先命中国际版；模拟确认调整后只有 9 个国际版域名改变去向
- **有意保留**（在用）：`JP_Domain` 的 `maya` / `globe` / `split`，`HK_Domain` 的 `chie` / `wechat`，`Game_Domain` 的 `telephony` / `fbsbx`
- 不改（设计取舍）：FINAL 走代理、官方来源的大 IP 段、`HDOBOXAds_Domain` 的 `doubleclick.net`、`Custom_Direct_Domain` 的 `jsdelivr.net`

## 2026-09-24（五）

- `Game_Domain`：`gcloudcs` 会同时命中国服腾讯游戏云 `gcloudcs.com`，收窄为海外端点 `hkgcloudcs.com` / `nagcloudcs.com`（依据 v2fly `tencent-games`）；国内端点交由 `GEOSITE,cn`（经 `geolocation-cn` → `tencent`）直连
- `Game_Domain`：`anticheatexpert` **有意保留** —— 国服与海外腾讯游戏共用该域名、无法区分，需要海外游戏可用。代价：国服游戏的反作弊流量也进 Game Platform 分组
- `PT_Domain` 停用 `sjtu.edu.cn` / `xauat6.edu.cn` 两条整域后缀：PT 分组切到代理时会把交大 jAccount / 邮箱 / VPN 等一并带走；PT 站本身已由 `pt.sjtu.edu.cn` / `pt.xauat6.edu.cn` 精确收录

## 2026-09-24（四）

全链路复查的中风险项，以及对（三）的部分回滚。

- 回滚（三）中的两处，恢复原状：`SG_Domain` 的 `cloudauth-device`（收窄依据是推测，没有抓包）；`EUNet_Domain` 的 `pushsdk` / `pushcloud` / `qq-os` / `we-api`。**约定：交易所 App 的推送、统计等 SDK 流量随 EUNet 走，保持出口一致，不按「跨平台共享服务」拆出**
- `EUNet_Domain` 停用 7 个常见词 keyword：`ether`（together / whether / netherlands）、`engage`、`coca`、`pave`、`tuyo`（途游 tuyoo.com）、`ramp`、`exactly`；后两个收窄为 `ramp.network`、`exact.ly`
- `Microsoft_Domain` 停用 `edgesuite.net`：Akamai 通用 CDN，非微软专属，截走了 `netflix.com.edgesuite.net`。Azure 系（`azureedge.net` 等）保留 —— 上游 `GEOSITE,microsoft` 已收录且同组，停用不改变行为
- `YouTube_Domain` 停用 `gvt1.com` / `gvt2.com`：Google 通用下载 / 更新 CDN，由 `GEOSITE,google` 交还 Google 分组

## 2026-09-24（三）

全链路复查的高风险项：排在 `China_Domain` / `GEOSITE,cn` 之前的列表把国内流量送去了海外节点。

- `TikTok_Domain` / `GlobalMedia_Domain` 停用 `snssdk.com`：字节国内域名（抖音 / 头条 / 西瓜），v2fly 上游归在 bytedance 而非 tiktok；TikTok 分组没有直连选项，国内 App 全走美国节点。现由 `ChinaMedia_Domain` 接管，国际版仍由 `isnssdk.com` 命中
- `EUNet_Domain` 停用 4 条国内基础设施：`volces`（火山引擎）、`tobsnssdk`（字节 toB SDK）、`log.aliyuncs.com`（阿里云日志）、`im.qcloud.com`（腾讯云 IM）。交易所主域名不受影响
- `Game_Domain` 停用 `DOMAIN-KEYWORD,adjust`：全体 App 共用的归因 SDK，且命中境内端点 `adjust.cn`；与 `UK_Domain` 的「跨平台共享服务」处理一致

## 2026-09-24（二）

清理 PT 相关的异组冲突（按 V2 规则链：`PT_Domain`[PT] → `PrivateTracker_Domain` / `Direct_Domain`[Global Direct]）。异组冲突 1657 → 1459。

- 停用 `PrivateTracker_Domain` 102 条、`Direct_Domain` 88 条与 `PT_Domain` 完全重复的 PT 站点：排在 PT 之后永不命中，PT 站点统一由 PT 分组管理，行为不变
- 停用 `PrivateTracker_Domain` 的 `DOMAIN-KEYWORD,torrent`：常见单词，把 `torrentkitty.tv` 等被墙站点截到直连
- `Direct_Domain` 停用 4 条外部列表收录、压过专属分组的规则：`blog.google` / `googletraveladservices.com` 交还 Google，`trip.com` 交还 HK_Domain（「旅行」），`icloud.com` 交还 Apple 分组
- `China_Domain` 的 `trip.com` 由 dedupe 恢复（不再与 Direct 同组冗余，仍被 HK_Domain 先命中，行为不变）
- 遗留：`Direct_Domain` 的 `ls.apple.com` 仍截走 `UK-wifi-call_Domain` 的地区检测端点 `gspe1-ssl.ls.apple.com`，需在 Openclash-Config 把 UK-wifi-call_Domain 移到 Direct_Domain 之前

## 2026-09-24

修复 `scripts/dedupe.py` 覆盖判定错误，并按 V2 规则链重新评估冗余。

- 判定修正：`DOMAIN-SUFFIX` 不再被同名 `DOMAIN` 判为已覆盖（盖不住子域）；`DOMAIN-KEYWORD` 只由更短的 keyword 覆盖，不再被同名 suffix 判为已覆盖
- 恢复被误停用的 12 条：`Apple_Domain` 推送 4 条（`push.apple.com` 等）、`Microsoft_Domain` 的 `microsoft`、`YouTube_Domain` 的 `youtube`、`Netflix_Domain` 的 `netflix.com.edgesuite.net`、`TikTok_Domain` 的 `musical.ly`、`Emby_Domain` 的 `emby.wtf`、`PT_Domain` 的 `tjupt.org`，以及 `ProxyGFWlist_Domain_1/3` 各 1 条（`Custom_Proxy_Domain` 已不再收录）
- 新停用 5 条：`JP_Domain` 4 条文件内冗余，`Direct_Domain` 的 `hdsky.me`（已被 `PrivateTracker_Domain` 同组命中）
- `--apply` 改为循环到不动点：恢复一条规则会重新遮蔽链上靠后的同名规则，单轮应用不一定收敛
- `SG_Domain` 的 `phantom` 是人工停用，改用 `# [已停用]` 标记 —— 借用脚本的 `# [已停用-冗余]` 会被自动恢复，且原因前只有一个空格，恢复时会把说明一起写进规则行

## 2026-09-12

配合模板把「地区专属」名单块上移到「泛分类 GeoSite」之前，宽泛 keyword 的误伤面随之扩大，逐条收敛为精确域名。

- `UKNet_Domain`：`osl` / `adjust` / `pusher` / `yuh` / `bitsa` / `pendo` 六条 DOMAIN-KEYWORD 换成对应 DOMAIN-SUFFIX
  - Adjust 补齐区域端点 `adjust.world` / `adjust.net.in` 与短链域 `adj.st`；`adjust.cn` 为境内端点，不收
  - Pusher 补 `pusherapp.com`（mt1 主集群的默认 host），只钉 `pusher.com` 会漏
- `SG_Domain`：`trae` → `trae.ai`（`trae.com.cn` 为国内站，不收）；`plasma` → `plasma.to`
- `SG_Domain`：停用 `keystone` / `keyst` / `ledger` / `phantom` 四条冗余 keyword，同文件已有对应 suffix
- `SG_Domain`：停用 `onelink` —— `onelink.me` 是 AppsFlyer 全体客户共用的深链域名，与 OneKey 无关

## 2026-09-05

- 构建脚本修复 yaml 注释归位：注释不再被抽到 `payload:` 之前，回到各自规则上方（97 个文件受影响）
- 构建 workflow 末尾新增 `repository_dispatch`，完成后通知 Openclash-Config 跑联网校验，防止改文件名或目录结构导致对方静默断链
- GitHub Actions 升级到 Node 24 运行时（`checkout@v6` / `setup-python@v6`）
- 新增 `scripts/dedupe.py`：读取配置仓库的产物 ini 还原规则链，做首命中模拟，识别冗余规则
- 变更记录改名为 `CHANGELOG.md`，长期约定拆分到 `docs/`
- 补充 `LICENSE`（MIT）与 `.gitignore`

## 2026-08-05 —— 规则库整理

规模：166 个规则集 / 81 个平台 / 26452 条规则。

- **修复规则集完全不生效**：配置引用的是纯文本 `.list`，而带更新间隔的 ruleset 会生成 rule-provider，`classical` behavior 要求 payload 是 YAML 数组。166 个 provider 全部加载为 0 条规则，长期被 GeoSite 兜底掩盖。新增 `rules/yaml/` 自动生成目录
- 修复 CRLF 换行（11 个文件）、逗号后多余空格（7 个文件）、IP 规则缺 `no-resolve`
- `GoogleVoice.list` 内容与文件名不符，已修正
- 停用 124 条规则（均保留为注释可恢复）：PROCESS-NAME 81 条、恒不生效 8 条、范围过宽 35 条
- 文件组织：合并同源文件，域名与 IP 强制成对，超长文件按 2500 条分片，统一命名规范与 header 格式
- 新增 `scripts/build.py` 与 `scripts/validate.py`，接入 GitHub Actions 自动构建

---

### 遗留事项（状态更新于 2026-09-25）

1. ~~**`AU_Domain` / `AU_IP` / `BR_Domain` / `BR_IP`** 为占位文件（0 条规则），待补充。~~ 部分完成：`AU_Domain` 7 条、`BR_Domain` 15 条；`AU_IP` / `BR_IP` 仍为占位。
2. ~~**`Others.list` 的 `DOMAIN-KEYWORD,ipinfo` 与 `Custom_Direct` 的 `ipinfo.io` 冲突**~~ 已结论：`ipinfo.io` 直连为**有意保留**（需要真实出口）。`Others_Domain` 的 keyword 已改为精确后缀，IP 查询服务由新增的 `IPCheck_Domain` 承接。
3. **`Download_Domain`** 停用 PROCESS-NAME 后仅剩 6 条域名关键词，可考虑补充下载站域名或停止引用。——仍有效
4. **IP 合并未执行**——`Amazon_IP`、`China_IP`（6894）为官方发布的精确段，做 /24→/16 合并会吞掉大量不属于它们的地址（AWS 的段尤其碎）。该策略适用于零散收集的 IP，不适用于官方段。——仍有效，作为长期约定

---
