# proxyclaw

```yaml
name: proxyclaw
description: >
  Route Hermes web tools through ProxyClaw residential proxies — real IPs from
  real devices in 100+ countries. Beats Cloudflare, captchas, and geo-blocks
  that stop headless browsers cold. Works with web_search, web_extract,
  web_crawl, browser tools, and the Scrapling skill. One API key, zero
  configuration pain.
version: 1.0.0
author: IPLoop
license: MIT
metadata:
  hermes:
    tags:
      - Proxy
      - Web Scraping
      - Residential IPs
      - Cloudflare Bypass
      - Anti-Bot
      - Browser Automation
    related_skills:
      - scrapling
      - duckduckgo-search
      - domain-intel
    homepage: https://proxyclaw.ai
prerequisites:
  - A ProxyClaw account and API key (free tier available at https://proxyclaw.ai)
triggers:
  - proxy
  - proxyclaw
  - residential proxy
  - bypass cloudflare
  - rotate IP
  - scrape blocked site
  - geo-restricted
```

## What is ProxyClaw?

[ProxyClaw](https://proxyclaw.ai) is a residential proxy network powered by real devices in 100+ countries. Unlike datacenter proxies, residential IPs are nearly impossible to detect or block — making them ideal for scraping, geo-targeted research, and anything that fails with a regular IP.

- **HTTP proxy:** `proxy.iploop.io:8880`
- **SOCKS5 proxy:** `proxy.iploop.io:1080`
- **Auth format:** `username:YOUR_API_KEY` (or leave username blank — `:YOUR_API_KEY`)
- **Get your API key:** https://proxyclaw.ai → sign up → Dashboard → API Key

---

## Use ProxyClaw with Hermes web tools

The simplest approach: set the proxy globally via environment variables. Every Hermes web tool (`web_search`, `web_extract`, `web_crawl`, browser tools) will route through ProxyClaw automatically.

Add to `~/.hermes/.env`:

```bash
HTTP_PROXY=http://:YOUR_API_KEY@proxy.iploop.io:8880
HTTPS_PROXY=http://:YOUR_API_KEY@proxy.iploop.io:8880
```

Then reload Hermes. All outbound web requests now go through a rotating residential IP.

---

## Use ProxyClaw with browser tools

For browser automation (browser_navigate, browser_snapshot, etc.), pass the proxy via Hermes browser config in `~/.hermes/config.yaml`:

```yaml
browser:
  proxy: "http://:YOUR_API_KEY@proxy.iploop.io:8880"
```

This routes all Chromium traffic through a residential IP — bypasses Cloudflare, TLS fingerprinting, and IP-based blocks.

---

## Use ProxyClaw with the Scrapling skill

If you have the [scrapling](https://github.com/NousResearch/hermes-agent/tree/main/optional-skills/research/scrapling) skill installed:

```python
from scrapling.fetchers import Fetcher, StealthyFetcher

# HTTP request via residential proxy
page = Fetcher.get(
    'https://example.com',
    proxy='http://:YOUR_API_KEY@proxy.iploop.io:8880'
)

# Stealth browser (Cloudflare bypass) via residential proxy
page = StealthyFetcher.fetch(
    'https://protected-site.com',
    proxy='http://:YOUR_API_KEY@proxy.iploop.io:8880',
    solve_cloudflare=True
)
```

---

## Rotate countries

ProxyClaw supports country targeting via the username prefix:

```bash
# Target United States
HTTP_PROXY=http://us:YOUR_API_KEY@proxy.iploop.io:8880

# Target United Kingdom
HTTP_PROXY=http://gb:YOUR_API_KEY@proxy.iploop.io:8880

# Target Israel
HTTP_PROXY=http://il:YOUR_API_KEY@proxy.iploop.io:8880

# Random rotation (default)
HTTP_PROXY=http://:YOUR_API_KEY@proxy.iploop.io:8880
```

---

## SOCKS5 (lower overhead for high-volume requests)

```bash
HTTP_PROXY=socks5://:YOUR_API_KEY@proxy.iploop.io:1080
HTTPS_PROXY=socks5://:YOUR_API_KEY@proxy.iploop.io:1080
```

---

## Verify it's working

Ask Hermes to check your current IP:

> "What's my current public IP address?" 

With the proxy active, it should return a residential IP — not your server's IP.

Or run directly:

```bash
curl -x http://:YOUR_API_KEY@proxy.iploop.io:8880 https://api.ipify.org
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `407 Proxy Auth Required` | API key missing or wrong — check Dashboard |
| Same IP every request | Using SOCKS5 without session rotation — switch to HTTP port 8880 |
| Cloudflare still blocking | Use SOCKS5 + Scrapling stealth mode together |
| Quota exceeded | Upgrade plan at https://proxyclaw.ai |

---

## Free tier

ProxyClaw offers a **free tier with 500MB** — enough to test. No credit card required.  
Sign up at **https://proxyclaw.ai**
