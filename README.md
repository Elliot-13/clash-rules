# clash-rules

个人 Clash / mihomo 规则库（自用）。目前收录 **AI 相关**的自定义域名规则（现用 yaml 里规则集没覆盖到的 3 条），
供 Clash Verge Rev / mihomo 通过 rule-provider 引用。

## 文件

| 文件 | 说明 | 建议指向的策略组 |
|---|---|---|
| `rules/ai-custom.yaml` | Meta 系自定义域名：metademolab.com、atmeta.com、auth.meta.com | `AI` |

格式：mihomo `classical` + `yaml`（payload 里是完整的 `DOMAIN-SUFFIX,xxx` 规则）。

## 用法

```yaml
rule-providers:
  AI-Custom:
    type: http
    behavior: classical
    format: yaml
    interval: 86400
    url: https://raw.githubusercontent.com/Elliot-13/clash-rules/main/rules/ai-custom.yaml

rules:
  - RULE-SET,AI-Custom,AI
```

注意：rule 位置要排在 `Google / Domain`、`GitHub / Domain` 等通用规则之前。
