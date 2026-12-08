# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-08 06:40 UTC · **History:** 469 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| YouTube | 29.2% |
| TikTok | 28.3% |
| LinkedIn | 28.0% |
| X (Twitter) | 27.5% |
| Instagram | 26.8% |
| OK.ru | 26.1% |
| Qzone | 25.9% |
| Telegram | 23.6% |
| Reddit | 23.5% |
| Yandex | 19.3% |
| Facebook | 18.9% |
| Google | 17.7% |
| Mail.ru | 9.2% |
| Avito | 6.0% |
| VK | 0.1% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.1% of live proxies get through
- **Avito** — 6.0% of live proxies get through
- **Mail.ru** — 9.2% of live proxies get through
- **Google** — 17.7% of live proxies get through
- **Facebook** — 18.9% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 10.2% | 41.2% | 38.4% | 41.4% | 39.6% | 39.9% |
| residential | 27.4% | 12.4% | 10.6% | 10.1% | 11.9% | 10.3% |
| mobile | 31.6% | 57.9% | 63.2% | 57.9% | 57.9% | 57.9% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| Switzerland (CH) | 0.7% | 95.8% | 96.1% | 97.4% |
| United States (US) | 20.0% | 8.7% | 8.7% | 8.7% |
| Türkiye (TR) | 45.8% | 0.7% | 1.3% | 1.3% |
| Indonesia (ID) | 19.4% | 21.7% | 19.4% | 20.9% |
| India (IN) | 22.5% | 10.0% | 16.2% | 18.8% |
| Brazil (BR) | 48.6% | 8.1% | 8.1% | 8.1% |
| Germany (DE) | 16.4% | 8.2% | 8.2% | 5.5% |
| China (CN) | 1.8% | 0.0% | 0.0% | 8.8% |
| Singapore (SG) | 18.5% | 11.1% | 9.3% | 13.0% |
| Russia (RU) | 34.0% | 2.0% | 14.0% | 4.0% |
| Japan (JP) | 37.0% | 10.9% | 19.6% | 13.0% |
| The Netherlands (NL) | 13.0% | 10.9% | 10.9% | 10.9% |
| United Kingdom (GB) | 12.8% | 5.1% | 7.7% | 10.3% |
| France (FR) | 16.2% | 13.5% | 16.2% | 13.5% |
| Canada (CA) | 13.5% | 5.4% | 16.2% | 10.8% |
| Hong Kong (HK) | 27.8% | 25.0% | 13.9% | 27.8% |
| Mexico (MX) | 3.2% | 6.5% | 12.9% | 6.5% |
| Pakistan (PK) | 48.4% | 29.0% | 32.3% | 25.8% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 469 daily snapshots since 2025-04-09 |

```bash
curl -s https://raw.githubusercontent.com/gproxynet/proxy-access-index/main/latest.json
```

## Method and scope

Daily history uses that day's measured base -- the larger of the network-type totals and the biggest single-site count -- so every rate stays a share of the pool actually measured that day.

Every proxy in the pool is rechecked continuously. For each target the checker makes a real request through the proxy and records whether the response is served or blocked. Everything here is a **rate over that pool** — a percentage, never a guarantee for any individual IP, and it moves as sites tighten or relax detection. That drift is why the daily history is published next to the snapshot.

Only rates are published. No IP addresses, no per-proxy access flags and no pool volumes — this is a reference for sizing a job, not a proxy list. For a list of actual (public, unstable) proxies see [free-proxy-list](https://github.com/gproxynet/free-proxy-list).

## Where the numbers come from

The pool behind them is [GProxy](https://gproxy.net/?utm_source=github&utm_medium=readme&utm_campaign=proxy-access-index) — residential, mobile, ISP and datacenter proxies, filterable by country, protocol and by the site-access checks measured above, so you can request only IPs that still pass your target.

- [Pricing](https://gproxy.net/en/pricing/?utm_source=github&utm_medium=repo&utm_campaign=proxy-access-index) — residential from $0.70/GB, unlimited public pool from $3/day
- [free-proxy-list](https://github.com/gproxynet/free-proxy-list) — public sample, refreshed every 30 minutes
- [proxyspin](https://github.com/gproxynet/proxyspin) — rotating proxy pool for Scrapy, Playwright and requests
- [Proxy Switcher & Manager](https://github.com/gproxynet/proxy-switcher) — one-click proxy switcher for Chrome

---
*Auto-generated daily. Do not edit by hand.*
