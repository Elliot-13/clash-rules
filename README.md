# clash-rules

个人 Clash / mihomo 规则库（自用）。全部内容从现用旁路由配置 `clash-smart-fixed-217.yaml`（2026-12-24 版）
的 **内联规则**抽取整理：95 条内联规则中 93 条可 provider 化，按「目标策略组」分组；
剩下的 `GEOIP,CN,DIRECT,no-resolve` 与 `MATCH,兜底` 无法做成 rule-provider，仍留在配置里。

> 规则集里已有的大表（AdBlock、China、GitHub 等 mrs/text 规则集）不在此库，仍走原来源。

## 文件清单

| 文件 | 条数 | behavior / format | 规则写法（目标组） |
|---|---:|---|---|
| `rules/ai-custom.yaml` | 3 | classical / yaml | `RULE-SET,AI-Custom,AI-ChatGPT`（或你的 `AI` 组） |
| `rules/ai-domains.yaml` | 11 | classical / yaml | `RULE-SET,AI-Domains,AI-ChatGPT` |
| `rules/ai-claude-extra.yaml` | 2 | classical / yaml | `RULE-SET,AI-Claude-Extra,AI-Claude` |
| `rules/github.yaml` | 9 | classical / yaml | `RULE-SET,GitHub-Custom,GitHub` |
| `rules/game-amazon.yaml` | 2 | classical / yaml | `RULE-SET,Amazon-Game,游戏` |
| `rules/streaming-fast.yaml` | 1 | classical / yaml | `RULE-SET,Fast-Custom,流媒体` |
| `rules/reject-trackers.yaml` | 11 | classical / yaml | `RULE-SET,Reject-Trackers,REJECT` |
| `rules/webrtc-stun.yaml` | 11 | classical / yaml | `RULE-SET,WebRTC-STUN,REJECT`（DST-PORT 3478/3479/5349/19302-19309） |
| `rules/fcm-push.yaml` | 6 | classical / yaml | `RULE-SET,FCM-Push,<你的 FCM/推送组>`（原配置专用组） |
| `rules/direct-cn.yaml` | 23 | classical / yaml | `RULE-SET,Direct-CN,DIRECT` |
| `rules/direct-sub.yaml` | 3 | classical / yaml | `RULE-SET,Direct-Sub,DIRECT`（机场/订阅域名） |
| `rules/direct-probe.yaml` | 3 | classical / yaml | `RULE-SET,Direct-Probe,DIRECT`（系统联网探测） |
| `rules/direct-ip.yaml` | 2 | ipcidr / yaml | `RULE-SET,Direct-IP,DIRECT,no-resolve` |
| `rules/private-ip.yaml` | 6 | ipcidr / yaml | `RULE-SET,Private-IP,DIRECT,no-resolve` |

## 内容说明

- **AI**：`ai-custom.yaml` 是规则集没覆盖到的 3 条 Meta 域名；`ai-domains.yaml` 是其余显式 AI 域名
  （meta.ai、llama.com、poe.com、openrouter.ai、huggingface.co、cursor、mistral 等）；`x.ai` / `x.com` 单列在 `ai-claude-extra.yaml`。
- **direct-cn.yaml**：抖音/字节/快手/微信 DNS/16dota/bce 等显式直连域名（防止被误代理或首帧卡顿）。
- **direct-sub.yaml / direct-ip.yaml**：机场面板与订阅域名、破晓订阅服务器 IP（保持直连，避免订阅更新走代理）。
- **reject-trackers.yaml**：Facebook 追踪、Sentry、字节日志/埋点、腾讯 FUND、app-measurement 等显式拒绝域名。
- **webrtc-stun.yaml**：STUN/TURN 端口拒绝，防硬编码 IP 的 WebRTC 泄露真实 IP。
- **private-ip.yaml**：内网/链路本地/组播地址段直连。

## 用法

```yaml
rule-providers:
  AI-Custom:        {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/ai-custom.yaml"}
  AI-Domains:       {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/ai-domains.yaml"}
  AI-Claude-Extra:  {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/ai-claude-extra.yaml"}
  GitHub-Custom:    {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/github.yaml"}
  Amazon-Game:      {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/game-amazon.yaml"}
  Fast-Custom:      {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/streaming-fast.yaml"}
  Reject-Trackers:  {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/reject-trackers.yaml"}
  WebRTC-STUN:      {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/webrtc-stun.yaml"}
  FCM-Push:         {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/fcm-push.yaml"}
  Direct-CN:        {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/direct-cn.yaml"}
  Direct-Sub:       {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/direct-sub.yaml"}
  Direct-Probe:     {type: http, behavior: classical, format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/direct-probe.yaml"}
  Direct-IP:        {type: http, behavior: ipcidr,    format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/direct-ip.yaml"}
  Private-IP:       {type: http, behavior: ipcidr,    format: yaml, interval: 86400, url: "https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/private-ip.yaml"}
```

规则段（顺序与原配置一致：拦截在直连之前，STUN 在 GEOIP,CN 之前）：

```yaml
rules:
  - RULE-SET,Reject-Trackers,REJECT
  - RULE-SET,Direct-Probe,DIRECT
  - RULE-SET,Direct-Sub,DIRECT
  - RULE-SET,Direct-IP,DIRECT,no-resolve
  - RULE-SET,Direct-CN,DIRECT
  - RULE-SET,Private-IP,DIRECT,no-resolve
  - RULE-SET,WebRTC-STUN,REJECT
  - RULE-SET,FCM-Push,<你的 FCM 推送组>
  - RULE-SET,AI-Custom,AI-ChatGPT
  - RULE-SET,AI-Domains,AI-ChatGPT
  - RULE-SET,AI-Claude-Extra,AI-Claude
  - RULE-SET,GitHub-Custom,GitHub
  - RULE-SET,Amazon-Game,游戏
  - RULE-SET,Fast-Custom,流媒体
  # ……原配置的其余规则集（AdBlock / China / AI 大表等）按原顺序放这里……
  - GEOIP,CN,DIRECT,no-resolve
  - MATCH,兜底
```

## 注意

- 这些文件是 **rule-provider** 格式（`payload:` 列表，条目里不带目标策略组）；目标组由 `RULE-SET,<名>,<目标>` 决定。
  `ai-custom.yaml` 在旧配置里被挂在名为 `AI` 的组，按你的实际组名改即可。
- `direct-ip.yaml`、`private-ip.yaml` 用 `behavior: ipcidr`；其余用 `classical + yaml`（与现用配置一致）。
- 若 raw.githubusercontent.com 拉不动，可把 URL 换成 jsDelivr 镜像：
  `https://cdn.jsdelivr.net/gh/Elliot-13/clash-rules@main/rules/<文件名>`。
- 来源同步：旁路由配置改动后，重新按同一口径抽取本库规则并更新文件即可；本库不含任何订阅地址、token 或内网 IP。
