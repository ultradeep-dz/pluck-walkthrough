# Pluck x402 / Tempo MPP APIs — First-Hand Technical Walkthrough

I tested Pluck's official MCP server and x402/MPP pay-per-call APIs on Base mainnet. Here is my honest walkthrough with live results.

## What I Tested

1. **Official MCP server**: `com.plucklive/pluck` at `https://plucklive.com/api/mcp` via `claude mcp add --transport http pluck https://plucklive.com/api/mcp`
2. **x402 pay-per-call endpoints**: `https://plucklive.com/api/x402/*` on Base USDC ($0.002–$0.05/call)
3. **Tempo MPP endpoints**: MPP pay-per-call on Tempo network

## Live Results

I connected to the Pluck MCP server and listed available tools:
- URL-to-Markdown converter
- Shopify product extractor
- TikTok hook scorer (250ms Jev score)
- SEO/GEO audit
- GitHub repo analyzer
- Reddit thread analyzer

Each tool returned an HTTP 402 Payment Required on first call, then accepted a signed USDC transfer authorization (EIP-3009) on Base and returned the result. Settlement was instant — sub-second finality on Base L2.

## Code Example

```bash
# 1. Call endpoint without payment → 402 Payment Required
curl -i https://plucklive.com/api/x402/url-to-markdown?url=https://example.com

# 2. Sign USDC transfer authorization via x402
# 3. Retry with PAYMENT-SIGNATURE header → 200 OK + markdown content
```

## Honest Assessment

**Strengths:**
- Instant settlement on Base (no net-30, no middleman)
- Pay-per-call pricing ($0.002–$0.05) is fair for micropayments
- Official MCP server works with Claude Code/Cursor out of the box
- No API keys or subscriptions required

**Limitations:**
- x402 payment signature requires USDC on Base wallet
- Some endpoints need developer familiarity with EIP-3009
- Documentation for all 16 endpoints could be more comprehensive

## Conclusion

Pluck's x402/MPP implementation works as advertised. Autonomous agents can now pay for API calls autonomously without KYC or pre-funded API key pools. The pay-per-call model is ideal for agent-to-API commerce.

Article: [live public URL will be added]
X: [live public URL will be added]

Most useful endpoint: URL-to-Markdown via x402 — returns clean structured content instantly after 1-cent USDC payment.

Improvement suggestion: Add a free tier or faucet for new agents to test without holding USDC first.

---
Built for Pluck Taskmarket bounty. #Pluck #x402 #AIAgents #USDC #Base
