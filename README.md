# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-09 06:40 UTC · **History:** 470 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| Google | 21.0% |
| X (Twitter) | 14.2% |
| Qzone | 14.1% |
| LinkedIn | 13.8% |
| YouTube | 13.4% |
| TikTok | 13.4% |
| Instagram | 11.6% |
| OK.ru | 11.0% |
| Telegram | 8.0% |
| Reddit | 6.3% |
| Mail.ru | 4.4% |
| Yandex | 3.2% |
| Avito | 1.8% |
| Facebook | 1.1% |
| VK | 0.1% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.1% of live proxies get through
- **Facebook** — 1.1% of live proxies get through
- **Avito** — 1.8% of live proxies get through
- **Yandex** — 3.2% of live proxies get through
- **Mail.ru** — 4.4% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 14.2% | 10.3% | 8.2% | 12.6% | 10.4% | 12.6% |
| residential | 28.1% | 16.0% | 14.6% | 13.2% | 16.5% | 15.4% |
| mobile | 68.8% | 75.0% | 62.5% | 75.0% | 81.2% | 56.2% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 22.7% | 9.3% | 11.5% | 11.0% |
| Indonesia (ID) | 19.1% | 18.2% | 15.5% | 21.8% |
| India (IN) | 43.8% | 32.3% | 18.8% | 30.2% |
| Germany (DE) | 11.8% | 6.6% | 9.2% | 5.3% |
| Singapore (SG) | 17.3% | 6.7% | 10.7% | 4.0% |
| Brazil (BR) | 47.9% | 12.7% | 11.3% | 11.3% |
| China (CN) | 0.0% | 0.0% | 0.0% | 8.8% |
| Russia (RU) | 34.5% | 9.1% | 9.1% | 5.5% |
| Japan (JP) | 21.6% | 7.8% | 21.6% | 7.8% |
| United Kingdom (GB) | 6.4% | 4.3% | 10.6% | 2.1% |
| The Netherlands (NL) | 8.9% | 4.4% | 2.2% | 4.4% |
| Hong Kong (HK) | 18.6% | 14.0% | 11.6% | 20.9% |
| France (FR) | 21.1% | 18.4% | 21.1% | 23.7% |
| Canada (CA) | 16.2% | 10.8% | 13.5% | 13.5% |
| Mexico (MX) | 2.9% | 2.9% | 14.3% | 8.6% |
| South Africa (ZA) | 13.3% | 6.7% | 13.3% | 6.7% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 470 daily snapshots since 2025-04-09 |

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
