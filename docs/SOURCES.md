# 情报来源与调查导航

按问题选来源，不打卡。本文件是开放工具箱，不是必查清单或来源白名单：AI 可以自主发现并采用未收录的可靠公开资料，核实其真实性、适用范围与原始出处即可，遵守安全、授权与隐私边界，不向不可信站点提交用户资料。核心入口已在 AUDIT 情报导航给出；本文件展开每个来源查什么、看什么字段、能证明什么、失败换谁。来源卡片与字段定义可能随站点变化过时，实际证据与卡片描述不符时，以核实后的实际字段为准。来源可靠性按问题判断：权威性 × 与问题的相关性 × 目标级别 × 时效性 × 可追溯性。官方原始数据回答登记与路由最权威，商业情报回答用途与代理更合适，安全情报回答滥用记录最直接，综合站只作线索与补充，商家宣传只作待核实线索。

验证状态为 2026-12-23（北京时间）实测，并注明读取方式：「已验证可读」是实际取得了目标 IP 或目标网段字段；「页面可达」只打开了页面、未取得结果字段，不算查证；「未验证」未确认可读性，不作常规路线。读取方式分静态直读（页面文本）、JSON 直读、交互浏览器（需等待动态加载）三种，深度调查与静态直读是同一套来源的两种读法，按工具能力自然选择，不因通道不同放宽证据标准：同一来源文本抓取为空壳，不等于交互浏览器也读不到；反之亦然。状态会随站点变化失效，读不到时换替代来源，不要把失败写成无记录。访问方式分免费直读、免费账号、需密钥、付费四类，卡片中逐项标明；不要把需密钥的 API 写成免费入口。

## 调查维度覆盖链

目标是每个重要维度尽可能取得一个有效结果，不是把网站挨个访问一遍。某条路线失败就换下一条；取得有效结果后，按结论重要性与来源可靠性决定是否再找独立体系交叉验证；问题已被可靠回答就停止；合理调查后确实受数据与联网能力限制，即可结束该维度并写未知，不为穷尽网站机械查询。

| 调查维度 | 优先路线 | 替代路线 |
| --- | --- | --- |
| 类型与实际部署 | RDAP + RIPEstat 建骨架，Layer3、IP2Location 判用途 | 注册机构网页版 WHOIS、HE BGP、IPGeolocation 目标页（静态直读）；IPinfo、IPregistry、Scamalytics、IPQualityScore、proxycheck.io；精确 IP 搜索找产品关联；Spur（需账号/API） |
| 历史安全信誉 | AbuseIPDB、Spamhaus、Scamalytics | GreyNoise、AlienVault OTX、SANS ISC、StopForumSpam、1ms.dog 与 Net.Coffee 的名单汇总 |
| 网络画像 | IPinfo、IP2Location、IPregistry | IPGeolocation 目标页（静态直读）、IPQualityScore、1ms.dog、IPPure、Net.Coffee、proxycheck.io |
| 共享情况 | 精确 IP 搜索（产品与社区线索）、IPLark 目标代理活动、Layer3 sharing 字段 | proxycheck.io 设备估计、MaxMind User Count（付费，或经 MeowVPS 聚合页读到时）；无当期证据写未知 |
| C 段同段环境 | 1ms.dog C 段画像、Layer3 proxy_map | IPLark、IPGeolocation 网段页（静态直读）、CleanIP、Net.Coffee 热度 |

## 来源降级表（fork 版新增，2026-12-25 连查 11 个 IP 实测）

实测：GreyNoise 社区接口 11/11 触发限流，威胁检测类长期缺口；AbuseIPDB 网页偶发验证码拦截。按表降级，不在同一入口反复消耗：

| 情报类别 | 主源 | 备源 | 降级规则 |
| --- | --- | --- | --- |
| 举报 | AbuseIPDB | StopForumSpam、SANS ISC、Net.Coffee 名单汇总 | 主源被验证码/限流拦时直接换备源；备源无目标级结果则标注举报类未覆盖，不写成零举报 |
| 黑名单 | Spamhaus、Scamalytics 外部名单 | 1ms.dog、Net.Coffee DNSBL 汇总 | 任一体系读到目标级结果即可；转述类只算一份证据 |
| 威胁检测 | GreyNoise | AlienVault OTX | GreyNoise 限流先换 OTX；两者都无有效记录时标注「威胁检测类未覆盖」，**不因此封顶评价把握**（举报、黑名单、专项代理三类齐全时把握可为高）；90 分护栏中的三类体系可用举报+黑名单+专项代理满足 |
| 专项代理 | Layer3 Intel | OpenResProxy（经 Scamalytics）、IP2Location、proxycheck.io | 两套独立专项一致才作类型实证；单套标记只作倾向 |
| 登记/路由 | RDAP、RIPEstat | 注册机构 WHOIS、HE BGP、bgp.tools | 骨架层不可降级为综合站标签；读不到保留缺口 |

一个维度有数据，不代表其他维度也完成了调查。弱证据（综合站标签、论坛帖、样本统计）或来源冲突时，再找一个独立体系对照；同上游的多个展示只算一份证据。

## 一、地址注册与资源归属

### RDAP（五大注册机构）
- 数据范围：地址分配资源（网段级登记，取最具体记录）。
- 性质与访问：官方原始登记数据，免费直读。查询：`rdap.org/ip/{IP}` 自动跳转对应注册机构；也可直查 `rdap.arin.net/registry/ip/{IP}`（北美）、`rdap.apnic.net/ip/{IP}`（亚太）、`rdap.db.ripe.net/ip/{IP}`（欧洲及相关区域）、`rdap.lacnic.net/rdap/ip/{IP}`（拉丁美洲及加勒比）、`rdap.afrinic.net/rdap/ip/{IP}`（非洲）。
- 看什么：最具体分配记录的网段、登记主体、国家、分配类型、备注（宽带地址池常在此写明）、登记与变更时间。不要停在母段大记录。
- 能证明：资源登记归属与地址池性质。不能证明：物理部署、实际使用者、当前用途。
- 替代：注册机构网页版 WHOIS（静态直读，如 APNIC `wq.apnic.net/apnic-bin/whois.pl?searchtext={IP}`，同样返回最具体记录的网段、netname 与 descr；其他注册机构用各自网页查询），或 HE BGP 的注册信息、RIPEstat 地址层级。状态：已验证可读（2026-12-23，JSON 与网页版 WHOIS 静态直读）。

## 二、BGP 路由与历史变化

### RIPEstat
- 数据范围：路由前缀与起源网络；历史为时间线观测。
- 性质与访问：RIPE NCC 路由观测原始数据，免费直读。查询：当前路由 `stat.ripe.net/data/network-info/data.json?resource={IP}`；路由历史 `stat.ripe.net/data/routing-history/data.json?resource={前缀}`。
- 看什么：起源 ASN、宣告前缀、历史起源与变化时间、路由可见性。RPKI 状态冲突时用官方验证接口裁决：`stat.ripe.net/data/rpki-validation/data.json?resource=AS{ASN}&prefix={前缀}`（JSON），不要在综合站之间挑一个。历史多起源不等于当前同时广播；路由稳定只证明路由稳定，RPKI 有效只证明起源授权。
- 替代：HE BGP、bgp.tools。状态：已验证可读（2026-12-23，JSON）。

### Hurricane Electric BGP Toolkit
- 数据范围：路由前缀、起源 ASN 与注册主体。
- 性质与访问：路由观测与注册汇总，免费直读。查询：前缀页 `bgp.he.net/net/{前缀}`；目标 IP 页 `bgp.he.net/ip/{IP}` 看关联主机名。登记网段不等于实际宣告前缀，查前缀页前先按目标 IP 确认覆盖它的实际宣告。
- 看什么：起源 ASN 与其注册主体、前缀注册主体、IRR/RPKI 有效性。登记主体与起源主体不一致是多层身份的常见形态，不直接等于伪家宽。
- 替代：RIPEstat、bgp.tools。状态：已验证可读（2026-12-23，页面字段）。

### bgp.tools
- 数据范围：前缀级起源、注册、RPKI/IRR 与地址转移历史。
- 性质与访问：路由与注册汇总，免费直读，可能出现连接检查页。查询：`bgp.tools/prefix/{前缀}`，转移历史 `bgp.tools/transfer-history/{前缀}`。
- 看什么：起源 ASN、注册主体与日期、RPKI 是否 Valid、地址块历次转移的双方与时间。转移历史能解释「登记主体与宽带起源不一致」的来历，是伪家宽研判的有力背景，但转移本身不证明当前部署形态；RPKI 只证明路由起源授权，不证明 IP 纯净。
- 替代：RIPEstat 路由历史、HE BGP。状态：已验证可读（2026-12-23，交互浏览器）。

### PeeringDB
- 数据范围：ASN 级网络自述信息。
- 性质与访问：运营商自维护的对等互联数据库，免费 JSON。查询：`peeringdb.com/api/net?asn={ASN}`。
- 看什么：info_type（如 Cable/DSL/ISP、NSP、Content、Hosting）、流量规模与进出比例、覆盖范围。能说明起源 ASN 的业务性质，帮助判断「ISP 广播」到底是真宽带运营商还是骨干/托管网络；但 ASN 业务类型不证明目标地址的部署形态，同一 ASN 可同时经营家宽与数据中心业务。自述数据可能滞后。
- 替代：IPinfo AS 类型、bgp.tools。状态：已验证可读（2026-12-23，JSON）。

## 三、专业 IP 情报与网络类型

### Layer3 Intel
- 数据范围：分类与标记为目标 IP 级；proxy_map 为同 /24 网段统计；routing 为前缀级。
- 性质与访问：ISP Proxy 专项商业情报，开放接口免费、无需密钥。查询：`api.layer3intel.com/open/{IP}`（JSON）。
- 看什么：type 分类（residential/isp_proxy/hosting/datacenter_proxy 等）、proxy/hosting 标记、network 的 ASN 与公司、routing 的起源数与当前起源起始。proxy_map.exits_24 是同 /24 内近期观察到的住宅代理出口数（24 指 /24 网段，不是 24 小时；官方文档未披露确切统计窗口，其网站页面以 30 天计，引用时注明口径未完全披露），always_on_24 是其中近乎每天都出现的出口数；两者都是邻居统计，不代表目标本身是代理。sharing 字段出现时取值为 cgnat 或 mobile，表示 CGNAT/移动共享。风险分可能仅由代理属性触发，不等于恶意。实时住宅代理出口记录（residential_proxy 字段与服务商名单）在付费接口内，开放接口未检出住宅代理不等于不存在。
- 替代：IP2Location、IPinfo、Spur。状态：已验证可读（2026-12-23，JSON）。

### Spur（补充，需账号/API）
- 数据范围：目标 IP 级匿名基础设施识别：VPN、ISP Proxy、住宅代理、Hosting 及服务标签。
- 性质与访问：匿名代理专项商业情报，方法上强调实际观察行为而非只看地址归属。Context API 需 API token（付费计划）；Community 免费账号可在其界面做有限次数查询。`spur.us/context/{IP}` 结果页是否免登录可读未验证（实测被其网络检测拦截，未取得目标字段），不要把它写成免费直读入口。
- 看什么：有账号/API 时看匿名分类、服务标签与基础设施类型，与 Layer3 对照 ISP Proxy 判断；两家方法不同，冲突时比较口径与时效。
- 替代：Layer3 Intel、IP2Location。状态：目标字段未验证（2026-12-23，需账号/API）。

### IP2Location 演示
- 数据范围：目标 IP 级用途与代理标记；as_usage_type 为 ASN 级。
- 性质与访问：商业情报，免费演示页。查询：`ip2location.com/demo/{IP}`，页面内嵌 JSON。
- 看什么：usage_type（如 DCH 数据中心、ISP）、as_usage_type、proxy.proxy_type 与 is_data_center/is_residential_proxy、fraud_score。AS 用途与地址用途可以不一致，分别理解。
- 替代：Layer3 Intel。状态：已验证可读（2026-12-23，页面内嵌 JSON）。

### IPinfo
- 数据范围：目标 IP 的范围与公司信息；AS 类型为 ASN 级组织分类。
- 性质与访问：商业情报，免费页面。查询：`ipinfo.io/{IP}`。
- 看什么：ASN 与 AS 类型、Company、地址范围、Privacy 与 Hosting/代理识别、定位。AS 类型与 Company 类型是组织分类，不是物理接入证明；未检出代理不等于不存在。
- 替代：IPregistry、ipapi.is。状态：已验证可读（2026-12-23，页面字段）。

### IPregistry
- 数据范围：目标 IP 级标记；AS 类型为 ASN 级组织分类。
- 性质与访问：商业情报，免费页面。查询：`ipregistry.co/{IP}`。
- 看什么：AS 类型与组织、Route、Anonymizing 与 VPN/Proxy/Abuser/Threat 标记。标记是该库推断，与其他库冲突时比较口径，不投票。
- 替代：IPinfo、Scamalytics。状态：已验证可读（2026-12-23，页面字段）。

### IPQualityScore（IPQS）
- 数据范围：目标 IP 级欺诈分与代理/VPN/Tor 标记；连接类型、共享等细字段在完整结果内。
- 性质与访问：商业欺诈情报。免费查询页 `ipqualityscore.com/ip-fraud-score-risk-checker/lookup/{IP}` 免登录可读核心字段（欺诈分、IP Type、VPN/Proxy/Tor、Spam/DNSBL），连接类型与共享字段被完整结果入口挡住；API 需密钥，住宅代理识别在更高付费档。
- 看什么：欺诈分及其标记。欺诈分是该机构的风险模型，不是实际滥用记录；未标代理只说明该库未识别，与 Layer3 等专项来源冲突时不投票。
- 替代：Scamalytics、proxycheck.io。状态：已验证可读（2026-12-23，交互浏览器；文本抓取被拒）。

### proxycheck.io（补充）
- 数据范围：目标 IP 级类型与代理标记，及子网设备数估计。
- 性质与访问：商业情报，免费 JSON 接口（有额度）。查询：`proxycheck.io/v2/{IP}?vpn=1&asn=1`。
- 看什么：type（如 Business/Residential）、proxy 标记、devices.address/subnet 设备估计。设备估计是模型推断，只作共享与同段活跃度的线索，不证明实际人数；定位可能与主流来源不一致。
- 替代：IPQualityScore、IPregistry。状态：已验证可读（2026-12-23，JSON）。

### ipapi.is
- 数据范围：目标 IP 级基础字段。
- 性质与访问：商业情报 JSON 接口，免费层字段有限。查询：`api.ipapi.is?q={IP}`。
- 看什么：公司、ASN、定位。免费层实测只返回基础字段，代理等深度字段可能缺失，缺失不等于未检出。
- 替代：IPinfo。状态：已验证可读（2026-12-23，JSON，字段有限）。

### ip-api / ipwho.is（基础分类，补充）
- 数据范围：目标 IP 级组织、地理与基础用途分类。
- 性质与访问：免费 JSON。ip-api：`ip-api.com/json/{IP}?fields=status,country,regionName,city,isp,org,as,mobile,proxy,hosting`（免费版仅 HTTP，查询地址明文传输，只作兜底，优先用 HTTPS 来源）；ipwho.is：`ipwho.is/{IP}`，含 connection.type。
- 看什么：isp 与 org 是否不一致、mobile/proxy/hosting 标记。属组织分类层，与 IPinfo、IPregistry 同层，增量有限，适合弱联网环境下快速取得结构化字段，不与同层来源重复计独立证据。
- 替代：IPinfo、ipapi.is。状态：已验证可读（2026-12-23，JSON）。

### IPGeolocation.io 目标页（静态直读备用）
- 数据范围：目标 IP 级连接类型、威胁分与匿名/代理/VPN/云主机等标记、地理与网络属性、最具体网段。
- 性质与访问：免登录静态页面：`ipgeolocation.io/browse/ip/{IP}`，文本直读即可取得字段，弱联网环境友好。
- 看什么：连接类型（如 DSL）、威胁分、各项标记是否检出、最具体网段与登记主体。标记未检出只说明该库未识别，不等于不存在；分类是商业推断，与登记、路由证据组合使用，不单独定类型。
- 替代：IPinfo、IPregistry、Layer3 Intel。状态：已验证可读（2026-12-23，静态直读）。

### Shodan InternetDB（部署线索，补充）
- 数据范围：目标 IP 级暴露服务快照（开放端口、主机名、标签、漏洞标记）。
- 性质与访问：Shodan 扫描数据库的免费子集，无需密钥。查询：`internetdb.shodan.io/{IP}`（JSON，每周更新）。
- 看什么：ports、hostnames、tags。服务器型端口与主机名是托管部署的旁证；无数据返回 404，只说明未被其扫描收录，不等于没有服务，更不等于家庭接入。数据是历史快照不是实时状态；只查数据库，不主动连接目标。
- 替代：GreyNoise、精确 IP 搜索。状态：已验证可读（2026-12-23，JSON；正向收录样本 ports/hostnames/tags 正常返回，无收录样本返回 404）。

### 反向 DNS PTR（部署旁证，补充）
- 查询：Google Public DNS `dns.google/resolve?name={IP 四段反转}.in-addr.arpa&type=PTR`（JSON，无需密钥）；Cloudflare DoH 同理可作备用。
- 看什么：Answer 中的主机名。拨号池、动态地址池式命名支持宽带接入倾向，服务器/VPS 式命名是托管部署线索；PTR 只作旁证，不单独定类型，无 PTR 不是质量问题、不扣分。
- 替代：HE BGP 目标页关联主机名、Shodan hostnames。状态：已验证可读（2026-12-23，JSON）。

### MaxMind（补充，未验证为常规路线）
- 性质与访问：权威商业情报，字段模型见 KNOWLEDGE。官方演示 `maxmind.com/en/geoip-web-services-demo/{IP}` 免费字段有限且需交互，文本抓取实测为空；完整 User Type、User Count、Static IP Score、匿名网络数据在付费产品内。能交互读取时作高质量补充，读不到不算查证。
- 状态：页面可达，字段未验证（2026-12-23）。

## 四、安全信誉与历史滥用

### AbuseIPDB
- 数据范围：目标 IP 级举报记录。
- 性质与访问：社区举报数据库，免费网页。查询：`abuseipdb.com/check/{IP}`（网页直达；其 API 需密钥，不要把 API 地址当公开接口）。
- 看什么：举报次数、类别、最近举报时间、滥用置信度。无举报只说明该库无记录；旧举报结合事件性质与时间判断，不等于当前使用者有问题。
- 替代：Spamhaus、Scamalytics 外部黑名单。状态：已验证可读（2026-12-23，页面字段）。

### Spamhaus
- 数据范围：目标 IP 或其所属范围的名单收录，注意区分单 IP 与整段。
- 性质与访问：专业安全情报，免费网页（动态渲染）。查询：`check.spamhaus.org/listed/?searchterm={IP}`。
- 看什么：具体名单类型——SBL 垃圾邮件及相关恶意资源、XBL 被入侵或感染设备、CSS 垃圾邮件发送活动、PBL 邮件直投政策限制（正常家宽常见，不等于恶意）；收录的是单 IP 还是整个范围。文本抓取可能只拿到页面外壳，需交互读取或用 Scamalytics 的外部黑名单汇总对照。
- 替代：Scamalytics 外部黑名单汇总、MXToolbox（需交互）。状态：已验证可读（2026-12-23，交互浏览器）。

### Scamalytics
- 数据范围：欺诈分可能为运营商级推断；外部黑名单为目标 IP 级。
- 性质与访问：商业欺诈情报，免费页面。查询：`scamalytics.com/ip/{IP}`。
- 看什么：欺诈分及其依据（可能是运营商级推断而非目标级观测，页面会说明）、外部黑名单命中、Server/代理标记。分数不是目标行为记录。
- 替代：AbuseIPDB、Spamhaus。状态：已验证可读（2026-12-23，页面字段）。

### GreyNoise
- 数据范围：目标 IP 级互联网扫描观测。
- 性质与访问：安全情报，Community 接口免费、无需密钥（有额度）。查询：`api.greynoise.io/v3/community/{IP}`（JSON）。
- 看什么：noise（近 90 天是否被观察到全网扫描）、riot（是否已知良性服务）、classification、last_seen。无记录返回 404，只说明该库未观察到，不等于干净；扫描记录也不等于恶意，良性扫描器同样会被记录。它回答的是扫描行为，不是纯净度。
- 替代：AlienVault OTX、AbuseIPDB。状态：已验证可读（2026-12-23，JSON；样本 IP 无记录）。

### AlienVault OTX
- 数据范围：目标 IP 级公开威胁情报关联（Pulse、Passive DNS、URL、文件）。
- 性质与访问：公开威胁情报平台，免费网页（动态渲染），API 需密钥。查询：`otx.alienvault.com/indicator/ip/{IP}`。
- 看什么：关联 Pulse 数与最近活动。关联为 0 只说明无公开 IOC 关联，不证明无滥用；有关联时看报告时间与性质，社区报告质量参差。
- 替代：GreyNoise、AbuseIPDB。状态：已验证可读（2026-12-23，交互浏览器）。

### StopForumSpam（补充）
- 数据范围：目标 IP 级论坛垃圾注册记录。
- 性质与访问：社区举报库，免费 JSON。查询：`api.stopforumspam.org/api?ip={IP}&json`。
- 看什么：appears 与 frequency。只覆盖论坛滥用一个切面，无记录不代表其他信誉干净；有记录时看频次与时间。
- 替代：AbuseIPDB。状态：已验证可读（2026-12-23，JSON）。

### Cisco Talos（补充）
- 数据范围：目标 IP 级邮件与 Web 信誉。
- 性质与访问：Cisco 威胁情报，免登录网页查询：`talosintelligence.com/reputation_center/lookup?search={IP}`，可能有自动安全验证。
- 看什么：Sender IP Reputation、Web Reputation、邮件量、所列黑名单状态。邮件信誉中性不等于账号风控干净；同 /24 发信邻居表是网段背景。
- 替代：Spamhaus、MultiRBL。状态：已验证可读（2026-12-23，交互浏览器）。

### MultiRBL（DNSBL 汇总，补充）
- 数据范围：目标 IP 级 150+ 邮件黑名单命中情况与反向解析。
- 性质与访问：公开名单汇总查询，免登录：`multirbl.valli.org/lookup/{IP}.html`。
- 看什么：命中名单的名称与类别。动态地址池、策略类名单（如无 PTR 的 dynamic 标记）命中不等于滥用，必须与垃圾邮件、攻击类名单分开读；部分名单查询失败时如实说明无结论，不算未命中。
- 替代：MXToolbox、Spamhaus。状态：已验证可读（2026-12-23，交互浏览器）。

### SANS ISC / CESNET NERD（攻击观测，补充）
- 数据范围：目标 IP 级攻击与扫描观测记录。
- 性质与访问：SANS ISC 免费 JSON：`isc.sans.edu/api/ip/{IP}?json`；NERD 免登录网页：`nerd.cesnet.cz/nerd/ip/{IP}`。
- 看什么：攻击计数、事件时间线、威胁分类。无记录只说明未被其传感器观测；ISC 的 ASN 等附带字段可能滞后（实测样本仍显示旧起源），只用其观测字段，不用它定归属。
- 替代：GreyNoise、OTX。状态：已验证可读（2026-12-23）。

### 其他安全来源（未验证）
MXToolbox 需交互，未确认可读性，只作信誉争议时的补充尝试，读不到结果不算查证，换已验证来源。

## 五、C 段同段环境与综合检测

同段环境有三个不同观察角度，不能互相替代：邻居画像（哪些地址被识别为代理、VPN、恶意 IP）、代理聚集程度（同段被观察到的代理出口数）、历史信誉环境（地址段的名单与滥用记录）。综合站覆盖广、多为二次加工且可能同上游，只作画像、同段与线索补充，不作类型裁判。未上榜不等于干净，只表示未命中该站采用的公开名单。同段数据看清统计范围、样本与时间窗：累计历史观测不等于当前状态，样本统计不代表整个网段，邻居记录不归责目标，只作背景和轻微修正，不单独决定档位。

### 1ms.dog（C 段画像专项，重点来源）
- 数据范围：目标 /24 的 256 地址画像（恶意 IP、公开代理、Tor 出口、VPN 网段、未上榜计数），及单 IP 综合检测与来源成功情况。
- 性质与访问：综合检测站，免费，动态渲染。查询：`ipqs.1ms.dog/zh-cn/?ip={IP}`。文本抓取只得到加载外壳，必须用交互浏览器等待结果加载；读到空壳不算查证，读不到就换 IPLark 等替代。
- 看什么：准确 /24、五类计数与图例、目标 IP 是否单独命中、名单更新时间与采用的名单来源（页面列明，如 IP2Proxy LITE、IPsum、X4BNet、Spamhaus DROP、Tor Project 等）。C 段画像由其服务器对照公开名单与反向解析生成，不连接邻居地址。单 IP 的网络类型、总分是多源推断（页面自注住宅代理无付费数据源时分不出来），只作线索；欺诈分、滥用记录等单项注意其来源数，单来源的「无记录」不能覆盖 AbuseIPDB 等专项记录。
- 替代：IPLark、CleanIP、Layer3 proxy_map。状态：已验证可读（2026-12-23，交互浏览器）。

### IPLark（C 段画像与目标代理历史）
- 数据范围：目标 /24 近 30 天用户画像（VPN、公共代理、Tor、代理、恶意/滥用分类计数），及目标 IP 自身的代理分类、代理池关联与最后活跃日期。
- 性质与访问：综合检测站，免费，动态渲染。查询：`iplark.com/{IP}`。文本抓取可能被拒，需交互浏览器。
- 看什么：五类计数与统计时间窗；目标 IP 是否被标为代理、代理类型与关联代理池、最后活跃日期——历史代理记录是目标级用途情报，写清时间，不等于当前共享或恶意。计数为 0 只表示该站口径下近 30 天未命中，不等于邻居逐个核实为住宅用户；与 1ms.dog 计数不一致时，先比较名单来源与时间窗，不简单取舍。
- 替代：1ms.dog、CleanIP。状态：已验证可读（2026-12-23，交互浏览器）。

### IPGeolocation.io 网段画像（C 段备用）
- 数据范围：/24 网段级安全与用途统计（被标记地址、匿名、已知攻击者、垃圾邮件、机器人、云服务商、VPN、住宅代理、代理计数）。
- 性质与访问：免登录网页查询：`ipgeolocation.io/browse/ipv4/{IPv4网络地址}/24`，如 `72.1.134.0/24`（占位符只填网络地址，不要重复拼接 /24）。
- 看什么：以 256 个地址为分母的各类别计数；同一地址可计入多个类别，被标记总数为去重值。页面不披露判定方法、数据源与时间窗口，作网段背景补充，不替代 1ms.dog 名单画像，也不归责目标。
- 替代：1ms.dog、IPLark、CleanIP。状态：已验证可读（2026-12-23，静态直读）。

### CleanIP（ASN 与前缀风险分布，补充）
- 数据范围：ASN 及前缀内各 /24 的风险标记分布、目标 /24 的有数据地址与标记数。
- 性质与访问：综合检测站，免费，动态渲染。查询：`cleanip.io/en-US/AS{ASN}`。
- 看什么：展示的 /24 数与带标记数、目标 /24 的样本量与标记类别。注意样本口径：它只展示有观测数据的 /24（样本来自用户查询与邻居采样），未展示的网段状态未知；「展示中多数带标记」不能读成整个前缀都脏，目标段只有个位数样本时更要谨慎。
- 替代：1ms.dog、IPLark。状态：已验证可读（2026-12-23，交互浏览器）。

### Net.Coffee（补充）
- 数据范围：目标 IP 综合画像、/24 热度、人机流量占比、DNSBL 汇总。
- 性质与访问：综合检测站，免费。查询：`ip.net.coffee/ip/{IP}`，文本可读缓存快照字段，实时字段需交互。
- 看什么：DNSBL 命中、/24 热度趋势。人机流量占比与信任评分是本站模型，统计范围（目标/网段/ASN）不明确时只作背景，不当目标级事实、不直接采用其分数；RPKI 等字段与 bgp.tools 冲突时以路由原始数据为准。
- 替代：1ms.dog、IPPure。状态：已验证可读（2026-12-23，缓存快照字段）。

### MeowVPS IP 质量查询（多源聚合，补充）
- 数据范围：一页汇总 MaxMind（含 minFraud 实时风险、用户人数、静态程度等付费字段）、IP2Location、IPinfo、ipregistry、ipapi.is、ipdata、IPGeolocation、IPQS、Scamalytics、AbuseIPDB、proxycheck 等多家类型判定、风险分与风险因子，另有原生/广播、代理服务商识别、黑名单汇总。
- 性质与访问：聚合转述站，免费。查询：`meowvps.com/tools/ip-check/` 输入目标 IP（页面有 Turnstile 验证，接口需会话，直连 API 返回 403）；能交互浏览的 AI 可尝试读取结果页，静态抓取与弱联网 AI 通常读不到，读不到不算查过，换已验证来源，不在此反复消耗。
- 看什么：独有增量是 MaxMind 付费字段（实时/历史风险、近 24 小时用户人数、静态程度、匿名标记）与多源分歧总览；其余字段是各原始库的转述，与原始来源同源、不构成独立证据，关键判断仍回原始库核实。各家风险分口径不同（代理身份分、欺诈模型分、滥用分混排），理解触发原因再用，不照搬、不平均；「原生 IP」等本站标签是推断。
- 替代：各原始来源逐个直查。状态：页面与字段经人工截图确认（2026-12-24），AI 直连接口未验证可读。

### 其他综合站与公开名单
- IPPure `ippure.com/?ip={IP}`、Ping0 `ping0.cc/ip/{IP}`、IPFinal `ipfinal.com/ip?q={IP}`：综合检测，动态渲染为主。状态：页面可达，未取得结果字段，能交互读取时再用，读不到换已验证来源。
- IPSuper `ipsuper.com/?ip={IP}`：多数据库并行聚合页，逐项标明来源，一页看多源类型、风险分与定位分歧，适合快速总览和发现冲突；但它是转述聚合，页面上多个数据库不等于多份独立证据，关键字段仍回原始来源核实；其「原生·家宽」等综合标签与安全分是本站推断。ASN 网络构成（家宽/数据中心占比）是 ASN 级背景。状态：已验证可读（2026-12-23，交互浏览器）。
- PureIP `pureip.io/{IP}`：综合检测，归属与宣告历史时间线整理方便；「原生 IP」「家庭宽带」徽章与风险分是本站推断，无 C 段展示。状态：已验证可读（2026-12-23，交互浏览器）。
- IPsum、X4BNet 是每日更新的公开名单文件（恶意 IP 聚合、VPN/数据中心范围），没有单 IP 查询页，需下载整表检索；1ms.dog 的 C 段画像已采用这类名单，重复查整表不构成独立证据。仅在有能力检索整表且需要核对名单原文时使用，不作常规路线。

## 六、精确 IP 搜索（产品与社区线索）

用带引号的目标 IP 全网搜索，寻找代理产品关联、社区使用记录、滥用报告原文。这类线索常能回答数据库回答不了的问题：这个地址是否出现在某代理产品池中、共享模式如何、实际使用评价怎样。注意：论坛帖是线索不是部署证明，看发帖日期与上下文，旧记录不证明当前状态；产品官方说明（如静态住宅代理运行在数据中心）与目标 IP 的关联要分别核实，不能用产品通用描述替代目标证据。搜索摘要不算查证，打开原文读到目标 IP 才算。

## 七、实际性能（边界）

延迟、抖动、丢包、晚高峰表现只能靠目标网络的实际测量（如 Cloudflare Speed Test 测自己的出口），公开 IP 数据库给不出。实际性能不属于本项目评价范围，不调查、不评分、不在报告中单列；不主动连接或扫描目标 IP。


## 扩展工具箱与新来源验证

- Max Intel `maxintel.org/ip.html?q={IP}`：聚合查询加工具目录，一页汇集多源结果与 90+ 外部工具直达入口，适合发现新来源和快速总览；它是转述聚合，不是独立情报来源，结论仍回原始来源核实。状态：已验证可读（2026-12-23，交互浏览器）。
- 发现清单外的新工具时，先确认：能否真查到目标 IP 并读到实际字段、数据来自哪里、是单 IP/网段/ASN 级、是否已有来源的二次聚合、是否免费或需密钥、是否有时间信息。确认有真实增量再使用，不因网站数量多就堆进报告。

