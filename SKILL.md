---
name: crypto-news-report
description: >
  Generate a daily financial news report focused on cryptocurrency markets with global and China market context.
  Use this skill whenever the user asks for a daily financial report, crypto market summary, investment news briefing,
  or wants to catch up on today's market news. Also trigger when the user mentions "today's market", "crypto news",
  "daily briefing", "market report", "investment news", or similar phrases related to financial news gathering and reporting.
---

# Crypto News Report

Generate a comprehensive daily financial news report focused on cryptocurrency markets, incorporating both Chinese and global market perspectives. The report is output as a structured Markdown file.

## When to Use

- User asks for a daily financial/crypto news report
- User wants to know what happened in the markets today
- User asks for a market briefing or investment news summary
- User says things like "今日市场", "加密货币新闻", "每日简报", "市场报告"

## Workflow

### Step 1: Gather Market Data

Use WebSearch to collect current market data. Run these searches in parallel:

1. **Crypto prices**: Search for "Bitcoin Ethereum SOL BNB XRP cryptocurrency prices today" to get the latest major crypto prices
2. **Crypto market news**: Search for "cryptocurrency market news today" for the latest developments
3. **China crypto/financial news**: Search for "中国 加密货币 区块链 新闻 今天" for Chinese-language regulatory and market news
4. **Macro context**: Search for "S&P 500 Nasdaq Hang Seng Shanghai Nikkei stock index today" for global stock indices

Then run a second batch of searches to fill gaps:

5. **Market metrics**: Search for "crypto total market cap bitcoin dominance Fear Greed Index today" for sentiment and market-wide metrics
6. **DeFi/NFT ecosystem** (optional): Search for "DeFi TVL NFT market news today" if there are notable developments in the first batch results

### Step 2: Deep-Dive on Key Stories

From the search results, identify the 5-8 most impactful stories. Use WebFetch on the top 3-5 article URLs to get more detail. Prioritize:

- Regulatory changes (especially China, US, EU)
- Major price movements (>5% daily change on top-20 coins)
- Institutional adoption or large fund flows
- DeFi / NFT / Web3 ecosystem developments
- Macro events affecting crypto (interest rates, inflation data, geopolitical)

When extracting article content, respect copyright: only gather factual data points, never reproduce large chunks of article text.

### Step 3: Compile the Report

Write the report in Markdown following this template structure. The report should be written in Chinese (简体中文), since the user's primary audience is Chinese-speaking investors.

```markdown
# 每日加密货币及金融投资简报

> 日期: YYYY-MM-DD (星期X)

---

## 一、市场概览

### 加密货币市场
| 币种 | 价格 (USD) | 24h 涨跌幅 | 备注 |
|------|-----------|-----------|------|
| BTC  | $XX,XXX   | +X.X%     |      |
| ETH  | $X,XXX    | +X.X%     |      |
| SOL  | $XXX      | +X.X%     |      |
| ...  | ...       | ...       |      |

- 加密货币总市值: $X.XX 万亿
- BTC 市占率: XX.X%
- 24h 交易量: $XXX 亿
- 恐惧贪婪指数: XX (极度恐惧/恐惧/中性/贪婪/极度贪婪)

### 主要股指
| 指数 | 收盘/最新 | 涨跌幅 |
|------|----------|--------|
| 上证综指 | X,XXX | +X.X% |
| 恒生指数 | XX,XXX | +X.X% |
| 标普500  | X,XXX | +X.X% |
| 纳斯达克  | XX,XXX | +X.X% |

---

## 二、重要新闻

### 1. [新闻标题]
- **来源**: [媒体名称]
- **摘要**: 2-3 句话概述核心内容
- **市场影响**: 对市场可能产生的影响分析

### 2. [新闻标题]
...

(列出 5-8 条重要新闻)

---

## 三、市场观点与风险提示

### 短期观点
- 基于今日新闻和数据的市场趋势判断
- 需要关注的关键价格水平和技术面信号

### 风险提示
- 当前市场的主要风险因素
- 需要警惕的监管动态或宏观变量

### 值得关注
- 未来 1-7 天值得关注的事件和数据发布

---

> 免责声明: 本报告仅供参考，不构成任何投资建议。加密货币市场波动剧烈，投资需谨慎。
```

### Step 4: Save the Report

Save the report as a Markdown file. Use the naming convention:

```
crypto-daily-report-YYYY-MM-DD.md
```

Save it in the current working directory unless the user specifies another location.

## Important Guidelines

- **Data accuracy**: Always include the search date/time context. If data seems stale or conflicting across sources, note the discrepancy. Web search results may show prices from different times — prefer the most recent source and note any lag. When stock markets are closed (weekends, holidays), use the last trading session's close and label it clearly.
- **Copyright compliance**: Never reproduce large sections of articles. Summarize in your own words. Only use very short quotes (<15 words) when attribution matters.
- **Balanced perspective**: Present both bullish and bearish viewpoints. Do not make definitive price predictions.
- **Disclaimer**: Always include the disclaimer at the end. This is not financial advice.
- **Timeliness**: Note if some data might be delayed. Crypto prices move 24/7 but stock markets have trading hours.
- **Language**: Write the report body in Chinese (简体中文). Keep ticker symbols and proper nouns in English where appropriate (e.g., BTC, Ethereum, S&P 500).

## Customization

If the user asks for a specific focus (e.g., only DeFi, only regulatory news, only China market), adapt the searches and report structure accordingly. The template above is a default — flexibility is encouraged.

If the user wants English output, switch the report language accordingly.
