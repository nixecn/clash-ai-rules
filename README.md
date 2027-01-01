# clash-ai-rules

AI 服务域名与 IP 清单，用于 Clash / Mihomo 分流规则。

## 文件

| 文件 | 条目 | 内容 |
|---|---|---|
| `clash-ai-addresses.txt` | 134 | ChatGPT/OpenAI、Gemini、xAI、Perplexity、Cursor、Copilot、Windsurf 等域名 |
| `clash-claude-addresses.txt` | 21 | Claude/Anthropic 域名 16 条 + Anthropic 官方固定网段 5 条 |
| `chatgpt-voice-ip.txt` | 859 | ChatGPT 语音/实时通话的 Azure 出口 IP |
| `clash-binance-addresses.txt` | 30 | 币安现货/合约/期权/统一账户的 REST、WS、FIX 主机，静态资源与测试网 |

所有文件为 `payload:` 列表格式，地址不加规则类型前缀。

## 用法注意

- 域名与 IP 混在同一 payload 时，`behavior: classical` 会解析失败；纯域名用 `behavior: domain`，纯 IP 用 `behavior: ipcidr` 才可直接引用。需要混用时给每行补 `DOMAIN-SUFFIX,` / `IP-CIDR,` 前缀。
- AI 规则应放在 `GEOIP,CN` 和 `MATCH` 之前。
- `chatgpt-voice-ip.txt` 是微软 Azure 共享出口段，只对语音链路有意义，不要当通用 AI 规则使用。

## 币安（Binance）

`clash-binance-addresses.txt` 是按官方文档逐个列出的主机，用 `behavior: domain` 时是精确匹配。实际部署更推荐直接用后缀兜底，因为 `*.binance.com` 在币安侧是泛解析（随便编一个不存在的子域也会返回币安 AWS 边缘地址），枚举永远追不全新子域：

```yaml
- DOMAIN-SUFFIX,binance.com,<策略组>
- DOMAIN-SUFFIX,bnbstatic.com,<策略组>
- DOMAIN-SUFFIX,binance.vision,<策略组>
- DOMAIN-SUFFIX,binancefuture.com,<策略组>
```

主机按用途分组：

- 站点：`www.binance.com`（主站）、`accounts.binance.com`（登录/注册）、`download.binance.com`（App 安装包）
- 现货：`api.binance.com`、`api-gcp.binance.com`、`api1`-`api4.binance.com`（REST）、`stream.binance.com`、`stream-sbe.binance.com`（行情流）、`ws-api.binance.com`（WS API）、`fix-oe` / `fix-md.binance.com`（FIX，TCP 9000/9002）
- 杠杆风控流：`margin-stream.binance.com`
- U 本位合约：`fapi.binance.com`（REST）、`fstream.binance.com`（行情流）、`ws-fapi.binance.com`（WS API）
- 币本位合约：`dapi.binance.com`（REST）、`dstream.binance.com`（行情流）
- 期权：`eapi.binance.com`（REST）、`nbstream.binance.com`（行情流）
- 统一账户/组合保证金：`papi.binance.com`（REST）
- 只读行情（无需 API Key）：`data-api.binance.vision`、`data-stream.binance.vision`
- 测试网：`testnet.binance.vision`、`testnet.binancefuture.com`、`stream.binancefuture.com`（不跑测试网可以删掉）
- 静态资源：`bin.bnbstatic.com`、`public.bnbstatic.com`

### 为什么不收录 IP

币安没有公布服务端 IP 段，实测（2027-01-01）解析出来的是共享 CDN / 云主机地址：

| 主机 | 解析结果 |
|---|---|
| `api.binance.com` | `d3h36i1mno13q3.cloudfront.net` → 13.249.237.100 |
| `www.binance.com` | `dobbmei4jnjlh.cloudfront.net` → 13.33.88.x |
| `accounts.binance.com` | `d2dbdn71e1vorj.cloudfront.net` → 13.35.36.x |
| `eapi.binance.com` | `d1gg8ia3ftzrli.cloudfront.net` → 65.8.76.x |
| `stream` / `fstream` / `dstream` / `ws-api.binance.com` | AWS ap-northeast-1 EC2，3.x / 13.x / 18.x / 52.x / 54.x |

这些段同时也承载大量非币安站点，写进 `IP-CIDR` 会把无关流量一起代理或一起拦截；CloudFront 的地址还会随解析变化。IP 层只适合本机实测后做 `/etc/hosts` 或临时 `IP-CIDR` 优选节点，不适合进仓库。要覆盖推送、App 内新域名，靠上面的 `DOMAIN-SUFFIX,binance.com` 就够。

### 不收录的域名

`binance.us` 是美国独立实体（账号与服务不互通），国内使用不需要，要就加 `DOMAIN-SUFFIX,binance.us`。`binance.me`、`binance.cloud`、`binance.im`、`binance.org`、`binance.info`、`binance.co` 这些「备用域名 / 镜像站」无法确认为币安持有（`binance.co` 是 2026 年 10 月新注册），不收录，避免把钓鱼站一起放进代理或放行。

## 来源

- OpenAI 网域白名单：https://help.openai.com/en/articles/9247338
- Anthropic 固定 IP：https://platform.claude.com/docs/en/api/ip-addresses
- ChatGPT 语音 IP：https://openai.com/chatgpt-voice.json
- 社区 AI 规则集：https://github.com/dler-io/Rules
- 币安 API 主机：https://github.com/binance/binance-spot-api-docs 、https://developers.binance.com/docs/derivatives/usds-margined-futures/general-info 、https://developers.binance.com/docs/derivatives/coin-margined-futures/general-info 、https://developers.binance.com/docs/derivatives/option/general-info