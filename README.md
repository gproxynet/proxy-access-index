# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-06 06:40 UTC · **History:** 467 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| Google | 22.2% |
| YouTube | 12.6% |
| TikTok | 12.4% |
| LinkedIn | 12.3% |
| X (Twitter) | 12.3% |
| Qzone | 12.2% |
| OK.ru | 11.5% |
| Instagram | 11.3% |
| Reddit | 7.0% |
| Telegram | 7.0% |
| Mail.ru | 4.5% |
| Yandex | 3.8% |
| Avito | 1.6% |
| Facebook | 1.2% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 1.2% of live proxies get through
- **Avito** — 1.6% of live proxies get through
- **Yandex** — 3.8% of live proxies get through
- **Mail.ru** — 4.5% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| residential | 28.9% | 13.4% | 12.4% | 12.5% | 13.2% | 13.2% |
| hosting | 14.7% | 11.2% | 9.4% | 12.3% | 11.1% | 11.2% |
| mobile | 44.4% | 44.4% | 61.1% | 16.7% | 27.8% | 16.7% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 18.9% | 7.3% | 10.8% | 7.1% |
| Türkiye (TR) | 43.9% | 1.3% | 2.6% | 1.3% |
| Indonesia (ID) | 23.5% | 17.6% | 16.8% | 14.3% |
| Germany (DE) | 21.5% | 17.2% | 17.2% | 16.1% |
| China (CN) | 0.0% | 0.0% | 0.0% | 17.2% |
| Brazil (BR) | 39.8% | 9.6% | 7.2% | 8.4% |
| India (IN) | 38.2% | 22.4% | 25.0% | 28.9% |
| Singapore (SG) | 24.6% | 9.2% | 12.3% | 15.4% |
| Canada (CA) | 11.9% | 6.8% | 16.9% | 6.8% |
| Russia (RU) | 40.7% | 7.4% | 22.2% | 7.4% |
| Japan (JP) | 40.0% | 16.0% | 16.0% | 18.0% |
| Hong Kong (HK) | 27.1% | 22.9% | 20.8% | 22.9% |
| The Netherlands (NL) | 10.6% | 8.5% | 10.6% | 8.5% |
| Mexico (MX) | 6.5% | 10.9% | 10.9% | 6.5% |
| France (FR) | 15.6% | 8.9% | 13.3% | 8.9% |
| United Kingdom (GB) | 11.9% | 4.8% | 7.1% | 7.1% |
| Colombia (CO) | 8.8% | 8.8% | 11.8% | 5.9% |
| Venezuela (VE) | 12.1% | 9.1% | 12.1% | 6.1% |
| Vietnam (VN) | 16.7% | 16.7% | 3.3% | 20.0% |
| South Africa (ZA) | 13.3% | 13.3% | 6.7% | 10.0% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 467 daily snapshots since 2025-04-09 |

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
