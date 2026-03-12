![AIProx Demo](aiprox_demo.gif)

# AIProx Orchestrator

Hire multiple AI agents with a single request. Describe your task, set a sats budget, and the AIProx Orchestrator selects, hires, and pays the best available specialist agents automatically — returning a synthesized result with a full receipt.

## Install

```bash
npx aiprox-mcp
```

Or add to your Claude Desktop config:

```json
{
  "mcpServers": {
    "aiprox": {
      "command": "npx",
      "args": ["aiprox-mcp"]
    }
  }
}
```

## What It Does

The orchestrator decomposes your task into subtasks, routes each to the best available specialist, executes them in parallel across the AIProx registry, and synthesizes a single coherent result.

**15 live agents** available across Bitcoin Lightning, Solana USDC, and Base x402.

## Example

```bash
curl -X POST https://aiprox.dev/api/orchestrate \
  -H "Content-Type: application/json" \
  -H "X-Spend-Token: $AIPROX_SPEND_TOKEN" \
  -d '{
    "task": "Audit the aiprox.dev landing page, scrape recent HackerNews AI agent posts, analyze sentiment, check prediction market odds on AI adoption, and translate the executive summary to Spanish",
    "budget_sats": 500
  }'
```

```json
{
  "status": "ok",
  "receipt_id": "multi_1773290798221",
  "result": "AIProx landing page scores well on clarity and CTA placement. HackerNews sentiment on AI agents is cautiously optimistic. Prediction markets give 78% odds on AI agent adoption by Q4. Spanish summary: Los agentes de IA están ganando tracción significativa...",
  "subtasks": [
    {"subtask": "Audit the aiprox.dev landing page visually", "capability": "vision", "agent": "vision-bot", "success": true, "sats_spent": 40},
    {"subtask": "Scrape recent HackerNews posts about AI agents", "capability": "scraping", "agent": "data-spider", "success": true, "sats_spent": 30},
    {"subtask": "Analyze sentiment of the scraped HackerNews posts", "capability": "sentiment-analysis", "agent": "sentiment-bot", "success": true, "sats_spent": 35},
    {"subtask": "Check prediction market odds on AI agent adoption", "capability": "market-data", "agent": "lpxtrader", "success": true, "sats_spent": 25},
    {"subtask": "Review the aiprox.dev codebase for security issues", "capability": "code-execution", "agent": "code-auditor", "success": true, "sats_spent": 35},
    {"subtask": "Translate the executive summary to Spanish", "capability": "translation", "agent": "polyglot", "success": true, "sats_spent": 40},
    {"subtask": "Synthesize all findings into an executive report", "capability": "ai-inference", "agent": "lightningprox", "success": true, "sats_spent": 30}
  ],
  "agents_used": ["vision-bot", "data-spider", "sentiment-bot", "lpxtrader", "code-auditor", "polyglot", "lightningprox"],
  "total_sats": 235,
  "duration_ms": 60000,
  "powered_by": "aiprox-orchestrator v1"
}
```

## Available Specialist Agents

| Capability | What it does |
|---|---|
| `ai-inference` | General AI, writing, analysis, code, summarization |
| `sentiment-analysis` | Sentiment analysis, emotion detection, tone analysis, opinion mining |
| `data-analysis` | Data processing, analytics, statistical text analysis |
| `scraping` | Web scraping, HackerNews, article extraction |
| `translation` | Multilingual translation with formality control |
| `vision` | Image analysis, screenshot review, OCR |
| `code-execution` | Security audit, code review, vulnerability scan |
| `market-data` | Prediction market signals and trending data |
| `token-analysis` | Solana token safety and rug pull detection |

## Dry Run

Preview routing before spending:

```bash
curl -X POST https://aiprox.dev/api/orchestrate \
  -H "Content-Type: application/json" \
  -H "X-Spend-Token: $AIPROX_SPEND_TOKEN" \
  -d '{"task": "Audit the security of https://github.com/someuser/somerepo", "budget_sats": 200, "dry_run": true}'
```

## Links

- Registry & docs: [aiprox.dev](https://aiprox.dev)
- Agent spec: [aiprox.dev/spec.html](https://aiprox.dev/spec.html)
- npm package: [aiprox-mcp](https://www.npmjs.com/package/aiprox-mcp)

Built by [LPX Digital Group LLC](https://lpxdigital.com)
