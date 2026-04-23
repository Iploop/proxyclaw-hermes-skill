# proxyclaw — Agent Skill

Route AI agent web tools through [ProxyClaw](https://proxyclaw.ai) residential proxies.

Real IPs. Real devices. 100+ countries. Beats Cloudflare, captchas, and geo-blocks that stop VPS-hosted agents cold.

Follows the [agentskills.io](https://agentskills.io) open standard — works across all compatible agents.

## Compatible Agents

| Agent | Install |
|-------|---------|
| **Hermes Agent** | `hermes skills install github:iploop/proxyclaw-hermes-skill/proxyclaw` |
| **OpenClaw** | `clawhub install proxyclaw` *(coming soon)* |
| **Gemini CLI** | Copy `proxyclaw/` → `.agents/skills/proxyclaw/` |
| **OpenCode** | Copy `proxyclaw/` → `.agents/skills/proxyclaw/` |
| **OpenHands** | Copy `proxyclaw/` → `.agents/skills/proxyclaw/` |
| **Junie (JetBrains)** | Copy `proxyclaw/` → `.agents/skills/proxyclaw/` |
| **Claude Code / Codex** | Copy `proxyclaw/` → `.claude/skills/proxyclaw/` |

## Quick Start

1. Sign up at [proxyclaw.ai](https://proxyclaw.ai) — free 500MB tier, no card required
2. Grab your API key from the Dashboard
3. Add to your agent's env config:
   ```
   HTTP_PROXY=http://:YOUR_API_KEY@proxy.iploop.io:8880
   HTTPS_PROXY=http://:YOUR_API_KEY@proxy.iploop.io:8880
   ```
4. Restart your agent — all web tools now route through residential IPs

## What Gets Proxied

- `web_search`, `web_extract`, `web_crawl` — via `HTTP_PROXY` env var
- Browser automation tools — via `browser.proxy` config
- [Scrapling](https://github.com/NousResearch/hermes-agent/tree/main/optional-skills/research/scrapling) — per-request `proxy=` param
- Any tool that respects standard HTTP proxy environment variables

## Country Targeting

```bash
HTTP_PROXY=http://us:YOUR_API_KEY@proxy.iploop.io:8880   # United States
HTTP_PROXY=http://gb:YOUR_API_KEY@proxy.iploop.io:8880   # United Kingdom
HTTP_PROXY=http://de:YOUR_API_KEY@proxy.iploop.io:8880   # Germany
HTTP_PROXY=http://:YOUR_API_KEY@proxy.iploop.io:8880     # Random rotation
```

## Verify It's Working

```bash
curl -x http://:YOUR_API_KEY@proxy.iploop.io:8880 https://api.ipify.org
```

Should return a residential IP, not your server's IP.

## Links

- **Sign up:** https://proxyclaw.ai
- **Skill source:** [proxyclaw/SKILL.md](proxyclaw/SKILL.md)
- **HermesHub:** https://github.com/amanning3390/hermeshub/pull/55
- **awesome-hermes-agent:** https://github.com/0xNyk/awesome-hermes-agent/pull/45

## License

MIT — [IPLoop](https://proxyclaw.ai)
