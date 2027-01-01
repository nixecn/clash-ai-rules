# clash-ai-rules

AI 服务域名与 IP 清单，用于 Clash / Mihomo 分流规则。

## 文件

| 文件 | 条目 | 内容 |
|---|---|---|
| `clash-ai-addresses.txt` | 134 | ChatGPT/OpenAI、Gemini、xAI、Perplexity、Cursor、Copilot、Windsurf 等域名 |
| `clash-claude-addresses.txt` | 21 | Claude/Anthropic 域名 16 条 + Anthropic 官方固定网段 5 条 |
| `chatgpt-voice-ip.txt` | 859 | ChatGPT 语音/实时通话的 Azure 出口 IP |
| `clash-binance-addresses.txt` | 4 | 币安 4 条后缀规则：主域、静态资源、只读行情/现货测试网、合约测试网 |
| `clash-okx-addresses.txt` | 1 | 欧易（OKX）1 条后缀规则：`okx.com` |

除币安、欧易两个文件外，其余文件为 `payload:` 列表格式，地址不加规则类型前缀（配 `behavior: domain` 精确匹配）。币安/欧易两个文件的条目自带 `DOMAIN-SUFFIX,` 前缀，用 `behavior: classical` 引用，也可以直接粘进 `rules:`。

## 用法注意

- 域名与 IP 混在同一 payload 时，`behavior: classical` 会解析失败；纯域名用 `behavior: domain`，纯 IP 用 `behavior: ipcidr` 才可直接引用。需要混用时给每行补 `DOMAIN-SUFFIX,` / `IP-CIDR,` 前缀。
- AI 规则应放在 `GEOIP,CN` 和 `MATCH` 之前。
- `chatgpt-voice-ip.txt` 是微软 Azure 共享出口段，只对语音链路有意义，不要当通用 AI 规则使用。
- 后缀规则只在「整个域都是这一家的资产」时才对。币安、欧易符合，一条后缀覆盖全站；AI 那批清单里混着 `workos.com`、`stripe.com`、`cloudflare.com`、`googleapis.com` 这些第三方共享域，压成后缀会把无关流量吃进来，所以保持逐条枚举。

## 币安（Binance）

`clash-binance-addresses.txt` 只有 4 条后缀，没有逐个子域：

```yaml
- DOMAIN-SUFFIX,binance.com,<策略组>
- DOMAIN-SUFFIX,bnbstatic.com,<策略组>
- DOMAIN-SUFFIX,binance.vision,<策略组>
- DOMAIN-SUFFIX,binancefuture.com,<策略组>
```

为什么这样够：

- `binance.com` 一条覆盖站点（www、accounts、download）、现货 REST（api、api-gcp、api1-4）、现货流（stream、stream-sbe、ws-api）、FIX（fix-oe、fix-md）、杠杆风控流（margin-stream）、合约（fapi、fstream、ws-fapi、dapi、dstream）、期权（eapi、nbstream）、统一账户（papi），App 内的推送和新子域同样由这条覆盖。
- 另外三个是独立业务根，不共享 `binance.com` 后缀，必须单列：`bnbstatic.com`（静态资源）、`binance.vision`（data-api / data-stream / 现货测试网）、`binancefuture.com`（合约测试网 `testnet` / `stream.binancefuture.com`）。
- 枚举子域没有意义：`*.binance.com` 在币安侧是泛解析，随便编一个不存在的子域也返回币安 AWS 边缘地址，子域还在持续增加，枚举永远落后。

需要精确到单条链路时才按主机写（例如只让 REST 走某节点）：`DOMAIN,api.binance.com`。

主机分组（排查和按链路拆分时参考，规则里不用逐条写）：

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

## 欧易（OKX）

`clash-okx-addresses.txt` 只有 1 条后缀，`okx.com` 一条覆盖站点（www、my、app、us、tr）、REST（openapi、www、eea）、WS 实盘（ws）、WS 模拟盘（wspap、wseea、wseeapap）、Web3 钱包（web3）、静态资源（static）：

```yaml
- DOMAIN-SUFFIX,okx.com,<策略组>
```

和币安一样，`*.okx.com` 也是泛解析（任意不存在的子域都返回 NOERROR、只是没有 A 记录），枚举子域既追不上也没有语义。

主机分组（排查用）：

- 站点：`www.okx.com`（全球站）、`my.okx.com`（EEA 欧洲站）、`app.okx.com` / `us.okx.com`（美国站，`us.okx.com` 是 `app.okx.com` 的别名）、`tr.okx.com`（土耳其站）
- REST：`openapi.okx.com`（2026 年新推的专用 API 域名，功能等同 `www.okx.com`）、`www.okx.com`（仍可用）、`eea.okx.com`（EEA 实盘与模拟盘）
- WebSocket 实盘：`ws.okx.com`（public / private / business，8443 或 443）
- WebSocket 模拟盘：`wspap.okx.com`（全球）、`wseea.okx.com`（EEA 实盘）、`wseeapap.okx.com`（EEA 模拟盘）
- Web3 钱包网页：`web3.okx.com`
- 静态资源：`static.okx.com`（CloudFront）

### 为什么不收录 IP

OKX 全站走 Cloudflare + CloudFront，没有对外公布的固定段，实测（2027-01-01）：

| 主机 | 解析结果 |
|---|---|
| `www` / `openapi` / `ws` / `wspap` / `eea` / `my` / `app` / `web3.okx.com` | `*.okx.com.cdn.cloudflare.net` → 104.18.43.174 / 172.64.144.82 |
| `static.okx.com` | `dfccd2aelcoyz.cloudfront.net` → 13.35.36.x |
| `okx.com`（根域） | CloudFront 65.8.76.x |

104.18.x 和 172.64.x 是 Cloudflare 的共享入口，写成 `IP-CIDR` 会把大量非 OKX 站点一起代理。另外老文档里的 `aws.okx.com`、`wsaws.okx.com` 是历史上的 AWS 备用线路，现在解析不到 A 记录，不用单列。

`okex.com`（旧品牌）现在也没有 A 记录，同样不必写进规则。生态里的 `oklink.com`（区块链浏览器）不属于交易所主链路，需要就自己加 `DOMAIN-SUFFIX,oklink.com`。

## 来源

- OpenAI 网域白名单：https://help.openai.com/en/articles/9247338
- Anthropic 固定 IP：https://platform.claude.com/docs/en/api/ip-addresses
- ChatGPT 语音 IP：https://openai.com/chatgpt-voice.json
- 社区 AI 规则集：https://github.com/dler-io/Rules
- 币安 API 主机：https://github.com/binance/binance-spot-api-docs 、https://developers.binance.com/docs/derivatives/usds-margined-futures/general-info 、https://developers.binance.com/docs/derivatives/coin-margined-futures/general-info 、https://developers.binance.com/docs/derivatives/option/general-info
- 欧易 API 主机：https://www.okx.com/docs-v5/zh/ 、https://app.okx.com/docs-v5/agent_zh/ 、https://web3.okx.com/zh-hans/help/how-can-you-protect-yourself-from-a-phishing-attack-okx-wallet