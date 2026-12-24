# IP-Checkup · v2.0

把自己的公网出口 IP 发给能联网的 AI，查登记与路由、代理记录、历史滥用和网段环境。支持 IPv4、IPv6 和批量对照。无需安装软件、配置服务器或自备 API Key。部分情报站点可能限制访问。

## 直接复制使用

把第一行替换成你的公网 IP。多个地址用空格或换行分隔，可在末尾写明用途。

```text
IP：填写公网地址
完整读取并执行 https://raw.githubusercontent.com/marloweeeeeee/IP-Checkup/main/AUDIT.md
确认读到文末 END IP-Checkup v2.0。逐个联网核验，按中文模板给出证据、缺口和复算过程。无法读取全文或联网时请说明，勿猜测。
```

**打不开链接？** 打开 [AUDIT.md](AUDIT.md)，下载原文件发给 Muse 或其他能联网的 AI，附上 IP 并要求按附件执行。单文件包含调查入口、评分规则和报告模板。只有离线能力时可以复算已有证据，不能验证实时状态。

**想用生成器？** 打开 [index.html](docs/index.html)，下载原文件后用浏览器打开，粘贴地址，点「复制全文」发给 AI。页面只在本地处理输入，不依赖 GitHub Pages。若自行启用 Pages，选择 main 分支的 /docs。生成器只做格式和常见保留段初筛，AI 仍需核实公网属性。

请只查询有权核验的地址。发送后 AI 和第三方情报站可能收到 IP。不要发送订阅链接、密钥或整份配置。

## 怎样看结果

先看风险事实与日期，再看覆盖率和把握。分越高，已观测到的风险越少。100 分只代表已覆盖项目没有触发扣分。未命中不保证安全，不能据此预测平台封号、解锁或线路表现。

| 项目 | v2.0 做法 |
|---|---|
| 身份 | 单列家宽、机房、ISP Proxy 等，身份本身不加减分 |
| IPv4 | 历史40%、当前30%、一致性20%、环境10%，再应用风险上限 |
| IPv6 | 去掉环境权重，按 4∶3∶2 计算，独立比较 |
| 覆盖 | 不足50%或关键项缺失、重大冲突时停评。50%至不足70%只给范围，达到70%仍需检查未知维度 |

[完整样例](docs/EXAMPLE.md) · [设计与迁移](docs/DESIGN.md) · [验收](docs/VALIDATION.md) · [回归案例](docs/CASES.md)

## 方法与维护

[来源](docs/SOURCES.md) · [判断经验](docs/KNOWLEDGE.md) · [证据](docs/EVIDENCE.md) · [计分](docs/SCORING.md) · [IPv6](docs/IPV6.md) · [用途](docs/SCENARIOS.md) · [报告](docs/REPORT.md)

规则是待校准的经验参数。v1.8 的11个地址未作为统计验证集，旧分数请勿与新分数直接比较。

基于 [johnnyliat/IP-Checkup](https://github.com/johnnyliat/IP-Checkup) v1.7.2 的自用分支。沿用仓库 [许可证](LICENSE)。
