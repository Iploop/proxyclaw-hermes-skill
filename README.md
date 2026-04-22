# proxyclaw — Hermes Agent Skill

Route [Hermes Agent](https://github.com/NousResearch/hermes-agent) web tools through [ProxyClaw](https://proxyclaw.ai) residential proxies.

Real IPs. Real devices. 100+ countries. Beats Cloudflare, captchas, and geo-blocks.

## Install

```bash
hermes skills install github:iploop/proxyclaw-hermes-skill/proxyclaw
```

Or manually: copy the `proxyclaw/` folder to `~/.hermes/skills/proxyclaw/`

## Quick Start

1. Sign up at [proxyclaw.ai](https://proxyclaw.ai) — free 500MB tier, no card required
2. Grab your API key from the Dashboard
3. Add to `~/.hermes/.env`:
   ```
   HTTP_PROXY=http://:YOUR_API_KEY@proxy.iploop.io:8880
   HTTPS_PROXY=http://:YOUR_API_KEY@proxy.iploop.io:8880
   ```
4. Restart Hermes — all web tools now route through residential IPs

## Works with

- `web_search`, `web_extract`, `web_crawl`
- Browser tools (`browser_navigate`, `browser_snapshot`)
- [Scrapling](https://github.com/NousResearch/hermes-agent/tree/main/optional-skills/research/scrapling) skill
- Any tool that respects `HTTP_PROXY` / `HTTPS_PROXY`

## License

MIT
