# 医保药品分类与代码查询

**China Medical Insurance Drug Code Lookup** · [English](#english)

按药名、企业、医保编码或批准文号，查国家医保药品编码。网页直接用，也可以通过 MCP 接入 AI 助手。免费，不用注册。

### 👉 [drugcode.uk](https://drugcode.uk)

[![搜索"立普妥 20mg"的结果](screenshot.png)](https://drugcode.uk)

> 个人维护的非官方工具。数据来源：国家医疗保障局，以官方发布为准。

## 能查什么

- 约 28.8 万条药品编码，含剂型、规格、包装、生产企业、批准文号、医保类别（甲/乙）、上市状态
- 可以按企业、剂型或规格、医保类别、上市状态缩小范围

## 接入 AI 助手（MCP）

地址：`https://drugcode.uk/mcp`（Streamable HTTP，不带钥匙也能用，[钥匙的作用](#使用限制)）

Claude Code：

```bash
claude mcp add --transport http drugcode https://drugcode.uk/mcp
```

其他支持远程 MCP 的客户端，常见写法如下（字段名以客户端文档为准）：

```json
{
  "mcpServers": {
    "drugcode": { "type": "http", "url": "https://drugcode.uk/mcp" }
  }
}
```

接好后直接问，比如："立普妥 20mg 的医保编码是什么？甲类还是乙类？"

| 工具 | 用途 |
|---|---|
| `search_drug` | 按关键词检索，可加企业、剂型或规格、医保类别、上市状态 |
| `get_drug` | 按医保编码查一个药品的全部字段 |

## HTTP 接口

```bash
curl -G https://drugcode.uk/api/search --data-urlencode "q=立普妥" --data-urlencode "spec=20mg"
curl https://drugcode.uk/api/drug/XC10AAA067A001020101187
```

`/api/search` 的参数：`q`（必填，至少 2 个字）、`company`、`spec`、`insurance`（甲/乙/无）、`state`（上市/停产/未上市）、`limit`、`offset`。返回 JSON，`data_updated` 是数据更新时间。

## 使用限制

- 每次最多 20 条，最多翻到第 100 条
- 每个 IP 每分钟 30 次、每天 300 次、每天最多 2000 条结果，持续超限会暂停访问 1 小时
- 网页每天查询超过 50 次，需要做一次人机验证
- 接口和 MCP 不带钥匙时，所有人合计每天最多 20000 条结果；同一程序调 HTTP 接口，所有 IP 合计每天 300 次
- 仅限非商业用途，需要大量核对请[邮件联系](mailto:drugcode@outlook.com)
- 不提供全量导出
- 为统计用量和防止滥用，会记录访问 IP、国家/地区、客户端类型和次数，保留 30 天；搜索词单独统计，不与 IP 关联

### 接口钥匙（可选）

到 **[drugcode.uk/key](https://drugcode.uk/key)** 免费领取，不用注册，过一次人机验证就行。带钥匙不受上面"所有人合计"和"同一程序合计"两条限制；每个 IP 的限制照旧，每把钥匙每天 300 次、最多 2000 条结果。钥匙 90 天后失效，每个 IP 每天最多领 2 把。

```bash
# HTTP 接口
curl -H "Authorization: Bearer 你的钥匙" -G https://drugcode.uk/api/search --data-urlencode "q=立普妥"

# MCP
claude mcp add --transport http drugcode https://drugcode.uk/mcp --header "Authorization: Bearer 你的钥匙"
```

## 服务声明

本站为个人维护的非商业性医保编码查询工具，数据来源于国家医疗保障局公开发布的医保药品分类与代码数据库，仅用于编码检索、数据核对和技术研究。

本站不提供药品销售、药品推荐、医疗咨询及用药指导，不代表任何政府机构。数据以国家医疗保障局最新发布内容为准。

本仓库只用于产品介绍和问题反馈，不含源码。发现问题请提 [Issue](https://github.com/drugcode/drugcode/issues)，或发邮件到 [drugcode@outlook.com](mailto:drugcode@outlook.com)。

---

## English

Look up China's national medical insurance drug codes by product, manufacturer, code or approval number: about 288,000 entries with strength, pack size, reimbursement class (甲 A / 乙 B) and market status. Free, no sign-up.

- **Web:** [drugcode.uk](https://drugcode.uk)
- **MCP:** `claude mcp add --transport http drugcode https://drugcode.uk/mcp`
- **HTTP API:** `GET https://drugcode.uk/api/search?q=阿托伐他汀`

The data is in Chinese only, so search with Chinese drug names (e.g. 阿托伐他汀 for atorvastatin), or connect the MCP server to an AI assistant and ask in English.

**Limits per IP:** 30 requests a minute, 300 requests and 2,000 results a day. Without a key, API and MCP callers share 20,000 results a day, and the same client program is limited to 300 HTTP API requests a day across all IPs; a [free key](https://drugcode.uk/key) avoids both (send it as `Authorization: Bearer <key>`). The web page asks for a human check after 50 queries a day. No bulk export. Non-commercial use only. IP address, country, client type and request counts are kept for 30 days; search terms are counted separately and not linked to IP addresses.

Source: National Healthcare Security Administration of China (code.nhsa.gov.cn). The official publication prevails. This is a personally maintained, non-commercial tool. It does not sell or recommend medicines, gives no medical advice, and does not represent any government body. This repository is for product information and feedback only and contains no source code. Contact: [drugcode@outlook.com](mailto:drugcode@outlook.com)
