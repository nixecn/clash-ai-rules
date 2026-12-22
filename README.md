# clash-ai-rules

AI 服务域名与 IP 清单，用于 Clash / Mihomo 分流规则。

## 文件

| 文件 | 条目 | 内容 |
|---|---|---|
| `clash-ai-addresses.txt` | 134 | ChatGPT/OpenAI、Gemini、xAI、Perplexity、Cursor、Copilot、Windsurf 等域名 |
| `clash-claude-addresses.txt` | 21 | Claude/Anthropic 域名 16 条 + Anthropic 官方固定网段 5 条 |
| `chatgpt-voice-ip.txt` | 859 | ChatGPT 语音/实时通话的 Azure 出口 IP |

所有文件为 `payload:` 列表格式，地址不加规则类型前缀。

## 用法注意

- 域名与 IP 混在同一 payload 时，`behavior: classical` 会解析失败；纯域名用 `behavior: domain`，纯 IP 用 `behavior: ipcidr` 才可直接引用。需要混用时给每行补 `DOMAIN-SUFFIX,` / `IP-CIDR,` 前缀。
- AI 规则应放在 `GEOIP,CN` 和 `MATCH` 之前。
- `chatgpt-voice-ip.txt` 是微软 Azure 共享出口段，只对语音链路有意义，不要当通用 AI 规则使用。

## 来源

- OpenAI 网域白名单：https://help.openai.com/en/articles/9247338
- Anthropic 固定 IP：https://platform.claude.com/docs/en/api/ip-addresses
- ChatGPT 语音 IP：https://openai.com/chatgpt-voice.json
- 社区 AI 规则集：https://github.com/dler-io/Rules