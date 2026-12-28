# 设计约定

本文件是维护规则库时的查阅手册，记录长期有效的约定。
一次性的变更过程记录在 [../CHANGELOG.md](../CHANGELOG.md)，踩过的坑在 [troubleshooting.md](troubleshooting.md)。

配置侧（策略组、检索顺序、subconverter 行为）的约定在
[Openclash-Config/docs/design-notes.md](https://github.com/MAXLYEN/Openclash-Config/blob/main/docs/design-notes.md)。

---

## 一、双格式目录结构

```
rules/
├── list/     186 个 .list —— 手动维护，唯一数据源
└── yaml/     186 个 .yaml —— 自动生成，供配置引用
```

### 为什么需要 yaml 版本

**这是本次整理中最关键的一处修复。**

配置中的 ruleset 只要带了更新间隔（`,3600` / `,28800`），订阅转换就会生成 **rule-provider** 而非内联展开规则。而 Clash 的 `classical` behavior provider 要求 payload 是 **YAML 数组结构**：

```yaml
payload:
  - DOMAIN-SUFFIX,claude.ai
  - DOMAIN-KEYWORD,anthropic
```

纯文本的 `.list` 格式（每行一条、无 `payload:` 键）解析不出任何内容。表现为 provider 加载成功但**规则数为 0**，内核直接跳过，流量继续往下走到兜底规则。

实测现象：访问 `claude.ai` 时日志显示

```
match GeoSite(category-ai-!cn) using Optional
```

而非预期的 `RuleSet(Claude_Domain)`。核对后确认 **166 个 provider 全部未生效**，一直是 GeoSite 在兜底——因为兜底大多也能把流量导向正确的组，问题被长期掩盖。

`list/` 保留纯文本格式便于阅读与手动编辑，`yaml/` 由脚本自动转换，两者内容始终一致。

### mrs 格式已评估但未采用

`mrs` 是 mihomo 的二进制规则集，体积优势显著（`China_IP_1` 由 96 KB 降至 5.3 KB），但存在两处限制：

1. **只支持 `domain` 与 `ipcidr` 两种 behavior**，无法表达 `DOMAIN-KEYWORD`。而本库 43 个文件含 keyword，且集中在关键位置——`EUNet_Domain` 147/186 条是 keyword、`SG_Domain` 30/52、`Game_Domain` 22/24（2026-09 统计），转换会丢失绝大部分规则。
2. ipcidr 类规则集默认触发 DNS 解析，配置语法能否传递 `no-resolve` 未经验证，存在解析泄漏风险。

综合判断收益不足以覆盖风险，暂不生成。

---

## 二、自动化构建

```
你修改 rules/list/  →  push  →  Actions 自动运行
                                    ↓
                    规范化 list 源文件 + 生成 yaml + 校验 + 提交
```

| 文件 | 作用 |
|---|---|
| `scripts/build.py` | 规范化 list、生成 yaml、补齐配对、清理孤儿产物 |
| `scripts/validate.py` | 用 YAML 解析器校验产物，与源文件逐条比对（内容与顺序）；规则类型白名单、IP 规则可解析且带 `no-resolve` |
| `scripts/dedupe.py` | 按 Openclash-Config 的规则链做首命中模拟，停用 / 恢复冗余域名规则（手动或配置仓库触发）；IP 规则的覆盖关系只出报告。GEOSITE / GEOIP 行不展开——路由器实际使用的 geodata 版本不确定 |
| `.github/workflows/build.yml` | 监听 `rules/list/**` 变化，自动构建并提交 |
| `.github/workflows/dedupe.yml` | 冗余分析，手动或收到 `config-updated` 时运行，默认只出报告 |
| `.github/workflows/check-token.yml` | 每周一检查 `DISPATCH_TOKEN` 的有效期 |

`dedupe.py` 的首命中取**链上最早**的覆盖项（不是最具体的后缀），ini 里的内联域名规则也参与判定。
它只按 **V2**（`dist/Custom_Clash_V2.ini`）的顺序判断冗余。冻结的 v1 `Custom_Clash.ini`
引用了很多同名规则集但顺序不同，V2 下冗余而停用的规则在 v1 下可能正是生效的那条
（`Steam_CDN_Domain`、`Supercell_Domain` 就是这样被清空的，Config 已在 v1 中注释掉这几行，V2 也于 2026-09-05 摘除）。
v1 已停止维护，这是接受的代价。

### 自动修复项

以下问题在每次构建时就地修正，无需手动注意：

| 问题 | 处理 | 后果（若不修） |
|---|---|---|
| CRLF 换行 | 转为 LF | `\r` 并入域名，整个文件的规则永不命中 |
| 逗号后多余空格 | 去除 | 空格进入匹配串，规则失效 |
| IP 规则缺 `no-resolve` | 补齐 | 触发 DNS 解析，拖慢匹配并有泄漏风险 |
| `DOMAIN-KEYWORD` 含大写 | 转小写 | 域名匹配为小写，大写永不命中 |
| 文件内重复规则 | 去重 | — |
| header 统计与实际不符 | 重算 | — |
| 规则有变动 | 刷新 `UPDATED` | — |

### 告警项

以下问题无法自动修复，构建时输出到 Actions Summary，不阻断流程：

- `DOMAIN-KEYWORD` 含 `?` `=` `/` 或空格（URL 片段，恒不命中）
- `PROCESS-NAME`（网关转发场景取不到进程名，恒不生效）
- `_Domain` 混入 IP 规则 / `_IP` 混入域名规则
- 文件名不符合命名规范
- IP-CIDR 含主机位 / 无法解析 / 与地址族不符——内核按掩码截断，`108.168.174.0/16` 实际生效的是整个 `108.168.0.0/16`，多半是 `/24` 的误写
- `IP-CIDR6,::ffff:<IPv4>/128` 这类 IPv4 映射写法——内核按 4 字节比较 IPv4 目标，永远不会命中，应写成 `IP-CIDR,<IPv4>/32`
- `198.18.0.0/15`（fake-IP 地址段）内的具体地址——多半是从连接日志误抄的虚拟地址
- 单文件超过 2500 条分片上限

### 其他行为

- 平台缺少 `_Domain` 或 `_IP` 一侧时，自动创建占位空文件
- `list/` 中删除的文件，其 `yaml/` 产物自动清理
- 内容无变化的文件不重写，不产生空提交
- 校验不通过时**不提交任何内容**，`yaml/` 保持上一个正确版本
- 推送后刷新 jsdelivr 缓存，范围是本次运行前后远端 main 上有变化的 `rules/yaml/*.yaml`，不论变化来自 bot 提交还是本地跑完 `build.py` 后一起推上来的（后者 bot 无可提交，只看 bot 提交会漏刷）

---

## 三、文件组织

### 合并同源

| 结果 | 来源 |
|---|---|
| `EUNet_Domain` / `EUNet_IP` | EUNet + EUNet_1 + EUNetIP |
| `Emby_Domain` / `Emby_IP` | Emby + Emby_2 |
| `HBO_Domain` / `HBO_IP` | HBO + HBO_fix |
| `HK_Domain` / `HK_IP` | HK + HKIP |
| `UK_Domain` / `UK_IP` | UKNet + UKNetIP（v2.8 起） |
| `Amazon_Domain` / `Amazon_IP` | Amazon + AmazonIP |
| `China_Domain` / `China_IP_1/2/3` | ChinaDomain + ChinaIp（本就是同一平台的域名段与 IP 段） |

合并时保持各源文件内部原始行序，插入 `# === 以下合并自 xxx.list ===` 分界线，跨文件重复规则去重。分节中文注释与其下方规则的对应关系完整保留。

**v1 兼容文件**：`UKNet_Domain`、`UKNet_IP`（已并入 `UK_*`）与 `Others_Domain`（已由 `IPCheck_Domain` 接管）
V2 不再引用，只因冻结的 v1 配置仍在引用而保留，**不要删除**，也不必再维护。

**两个配置都不引用的空规则集**：`Steam_CDN_Domain`、`Supercell_Domain`（规则已全部停用，v1、V2 均已摘除，见上文「自动化构建」）。
文件保留、内容为注释可恢复。它们不在 V2 规则链上，`dedupe.py` 不再管理其中的 `[已停用-冗余]` 标记，
因此报告里「已停用且仍冗余」的条数会比全库 `[已停用-冗余]` 标记少这几条（2026-12 为 699 对 703），属正常。
复查「V2 未引用的规则集」时，这两个与上面的 v1 兼容文件都是已知项，不必再报。

**未合并**：`GoogleCN` 与 `GoogleCNProxyIP` 名称相近但用途相反（前者直连、后者代理）；`HK-wifi-call` 与 `UK-wifi-call`、`US-wifi-call` 成体系，保持独立。

### 域名与 IP 强制成对

**每个平台一律产出 `平台_Domain` 与 `平台_IP` 两个文件，某一侧无规则时也建立占位空文件**，共 91 个平台、186 个文件，其中 60 个为占位空文件（2026-12 统计）。

结构完全可预测：任意平台的域名规则必在 `_Domain`，IP 规则必在 `_IP`，新增规则时无需判断文件是否存在。构建脚本会自动补齐缺失的一侧。

### 超长文件分片（每片 2500 条）

- `China_IP_1` / `China_IP_2` / `China_IP_3`（2500 / 2500 / 1894，共 6894 条）
- `ProxyGFWlist_Domain_1` / `_2` / `_3`（2269 / 2224 / 1049，共 5542 条）

分片是手动的：`build.py` 只在单文件超过 2500 条时告警，不会自动拆分。`China_IP_1` / `_2` 已满，新增 IP 段请加到 `China_IP_3`。

### 命名规范

- 统一格式：`平台名_类型[_序号].list`
- PascalCase，缩写全大写：`ChinaIp` → `China`，`ChinaCompanyIp` → `ChinaCompany`
- 类型后缀：`_Domain` / `_IP`，**所有文件必带其一**
- 分片序号紧随类型之后：`China_IP_1`，而非 `ChinaIP_1`
- 去除无语义序号：`EUNet_1`、`Emby_2`

### header 统一格式

```
# NAME: <与文件名一致>
# UPDATED: <规则有变动时自动刷新>
# DOMAIN: n
# DOMAIN-SUFFIX: n
# DOMAIN-KEYWORD: n
# IP-CIDR: n
# TOTAL: n
```

移除 `AUTHOR` / `REPO` / `SOURCE`，统计数字由脚本按实际内容生成。

---

## 四、停用标记与有意保留

### 停用标记

规则一律**注释停用而非删除**，格式 `# [标记] 原规则  ← 原因`，随时可恢复。

| 标记 | 含义 |
|---|---|
| `[已停用-冗余]` | **仅限 `dedupe.py` 使用**。脚本会重新评估并自动恢复不再冗余的行——人工停用借用它会被自动恢复 |
| `[已停用]` | 通用人工停用（PROCESS-NAME、恒不生效等） |
| `[已停用-分组冲突]` | 该域名应由另一个平台 / 分组接管 |
| `[已停用-范围过宽]` | 常见词 keyword、整域后缀、大 IP 段等误伤面过大 |
| `[已停用-跨平台共享服务]` | 多个平台共用的 SDK / CDN / 基础设施，不应归入单一平台 |
| `[已停用-串味]` | 混入了属于别的平台的规则 |
| `[已停用-宽 IP 段]` / `[已停用-无法归属]` | IP 段过宽，或 IP 无法区分具体应用 |

### 有意保留的例外

复查时会反复出现、但已确认保留的项，不必再报：

- IP 检测站点（OpenClash IP 面板里的 IPIP.NET、IP.SB、IPIFY，以及 `ip.cn`、`ping0.cc`、`browserleaks.com` 等）一律经 `IPCheck_Domain`（Others 组）走代理，**只保留 PConline**（`whois.pconline.com.cn`，由 `China_Domain` 直连）显示国内出口（用户 2026-09-29 指定）。App / SDK 查自己的 IP 时不能拿到国内出口，币安曾因此判定为国内用户。新发现的 IP 检测站点加到 `IPCheck_Domain`
- `Custom_Direct_Domain` 里三类功能性直连，不算「IP 检测站点」：`ipinfo.io`（「Emby 小雅」分节，小雅需要真实出口；截走 `IPCheck_Domain` 的同名规则属预期）；路由器 DDNS 取公网 IP 的 `checkip.dyndns.org`、`checkipv6.dyndns.org`、`ifconfig.co`、`api.myip.com`、`ipapi.co`、`ip6.seeip.org` 与 DDNS 更新接口 `members.3322.org`（不能改走代理，否则 DDNS 会登记代理 IP）；`ip-api.com`（迁自路由器覆写，见下文）
- `EUNet_Domain` 中交易所 App 抓包得到的推送 / 统计 SDK keyword（`pushsdk`、`pushcloud`、`qq-os`、`we-api`、`mixpanel`、`amplitude`、`onesignal`、`zendesk`、`usertrust` 等）与 `EUNet_IP` 的大段——交易所风控看出口一致性，SDK 流量换出口可能引发异常，不按「跨平台共享服务」拆出（用户 2026-09-24 要求把停用的 `pushsdk` 等改回）。只停用明确的国内基础设施（`volces`、`tobsnssdk`、`log.aliyuncs.com`、`im.qcloud.com`）和纯常见词误伤（`ether`、`engage` 等）
- MEXC 例外：用户要求 MEXC 全部连接走亚洲出口（2026-09-25），`mexc` / `greentreeone` / `mocortexh` 关键字在 `JP_Domain`（与 `mocortech.com`、`payapptoday.com`、`gotoda.co` 同段）。新发现的 MEXC 域名归 `JP_Domain`，不要放回 EUNet
- GCash 例外：`gcash.com` 与关键字 `mynt` 在 `JP_Domain`，不随其他菲律宾条目走 `PH_Domain`——菲律宾住宅节点 PH-SOCKS-1 连不上 `mynt.xyz`，GCash 无法登录，改走日本后正常（用户 2026-12-07 确认）。GCash 的 S3 主机仍留在 `PH_Domain`，否则会被 `US_Domain` 的 `amazonaws.com` 截走。代理放行或更换后可恢复
- Stripe / Kiro 例外：`stripe.com`、`stripe.network`、`stripecdn.com`、`link.com`、`link.co` 与 Kiro 专用主机在 `SG_Domain`——用户用新加坡卡和账单地址付款，支付出口与之一致（用户 2026-12-28 指定）。`stripe.uk` 留在 `UK_Domain` 的英国金融分节；Kiro 与其他 AWS 服务共用的端点仍走 `US_Domain`
- `Game_Domain` 的 `anticheatexpert` 与 `Game_IP` 的云厂商 /16——海外腾讯游戏需要；代价是国服游戏的反作弊流量也进 Game Platform
- `HK_Domain` 的 `mixpanel` / `singular` / `braze`：与 EUNet 同类的 App SDK，走通用的 Proxy 组，影响有限
- `EUNet_Domain` 的交易所名关键字（`htx`、`bwb`、`bingx`、`blockchain`）与 `OKX_Domain` 的 `okx`：会误伤少量冷门国内站点，但交易所常换镜像域名，收窄有断连风险
- `HK_Domain` 的 `biya`（BiyaPay）：没有 App 实际域名依据，保留关键字；误伤的 `biyao.com` 在 `Direct_Domain` 里单独直连
- `SG_IP` 唯一的 `43.128.0.0/16` 被 `Game_IP` 的腾讯云段覆盖——保留 `Game_IP` 大段的代价
- 仍在使用的服务 keyword：`PH_Domain` 的 `maya` / `globe`，`JP_Domain` 的 `split`，`HK_Domain` 的 `chie` / `wechat`，`Game_Domain` 的 `telephony`（`fbsbx` 已于 2026-09-26 停用，交由 Meta 一方域名规则）

收窄某平台规则前，需要有实际域名依据（抓包或连接日志），不要凭推测改端点；没有依据时先问用户。

### 路由器覆写规则优先

用户路由器 OpenClash 的覆写（自定义）规则插在所有订阅规则最前面，命中优先。连接日志里命中显示为 `DomainSuffix` / `IPCIDR` 等而不是 `RuleSet` 的，就是覆写在起作用，规则库里的同名条目被压住、不会生效。2026-10-11 用户决定：通用条目迁入规则库（提交 `efc381f`），**覆写与规则库冲突时以覆写为准**；私有域名、IP 段、优先级覆盖类条目继续留在覆写。要改这类条目的走向需同步改覆写，先问用户。

迁入后由覆写决定、与此前规则库方向相反的几项，不要「修回去」：

- `crashlytics.com` 直连（`Custom_Direct_Domain`）；代价是 App 的崩溃上报带国内 IP
- `ip-api.com` 直连
- Talkatone 广告 SDK `inmobi.com` / `inner-active.mobi` / `mobilefuse.com` 整域直连，`TalkatoneAds_Domain` 的 `ads.inmobi.com` 等子域因此不再拦截
- `uhdnow.com`、`jable.tv`、`mushroomtrack.com`、`hanime1.me` 走 Custom-Made

覆写删掉对应条目后规则库是唯一来源，下列条目不要被冗余分析或复查停用：`Direct_Domain` 的 `agkn.com` / `cohere.com` / `kochava.com`、`SteamCN_Domain` 的 `steamcontent.com`、`EA_Domain` 的 `fifastreet.com` / `fifastreet3.com`。

---

## 五、与 Openclash-Config 的边界

- 本仓库只产出**规则内容**，不决定规则的先后顺序
- 一条规则是否冗余，取决于它在 `Openclash-Config` 的 ini 里被排在第几位 ——
  所以 `scripts/dedupe.py` 需要读取配置仓库的产物 ini 才能判断
- 改动本仓库的**文件名或目录结构**会让配置仓库的引用断链。构建 workflow 末尾
  会向 `Openclash-Config` 发 `repository_dispatch`（`rules-updated`），触发对方跑一次联网校验。
  `dedupe.yml` 以 apply 模式推送后同样会刷新缓存并发送：它用 `GITHUB_TOKEN` 推送，
  不会触发 `build.yml`，而停用冗余规则可能把规则集清空，正需要对方校验
- 双向通知都带**含产物的提交号**（`client_payload.sha`），接收方按提交号从 GitHub 读取，
  不经自建镜像（约 5 分钟同步）和 raw 的分支缓存——否则推送后立即触发的校验看到的是旧内容，
  删文件 / 改名会被放过。规则库发送的是 bot 产物提交，而非触发构建的源提交
- 反向：`Openclash-Config` 的 V2 产物变化时发 `config-updated`，本仓库 `dedupe.yml` 按那个版本的
  规则链只出报告；有待停用 / 恢复项时打告警，需手动以 apply 模式重跑。需要对方配置 `RULE_DISPATCH_TOKEN`，
  未配置时静默跳过

| 方向 | 事件 | 密钥（在发送方仓库） | 接收方行为 |
|---|---|---|---|
| Rule → Config | `rules-updated` | `DISPATCH_TOKEN`（PAT，范围 Openclash-Config） | 按提交号联网校验所有引用 |
| Config → Rule | `config-updated` | `RULE_DISPATCH_TOKEN`（PAT，范围 Openclash-Rule） | 冗余分析，只出报告 |

通知步骤都是 `continue-on-error`，token 过期后运行仍显示成功、对方只是收不到通知。
所以两边各有一个每周定时检查发送方 token 的任务：本仓库 `check-token.yml` 查 `DISPATCH_TOKEN`，
Config 的 `build-ini.yml` 查 `RULE_DISPATCH_TOKEN`；无效或剩余不足 14 天时运行变红。
