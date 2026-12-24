# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-24 06:40 UTC · **History:** 485 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 29.5% |
| TikTok | 26.1% |
| Reddit | 26.0% |
| LinkedIn | 25.0% |
| OK.ru | 20.1% |
| Google | 19.3% |
| YouTube | 18.6% |
| Instagram | 15.6% |
| Telegram | 13.2% |
| Qzone | 13.2% |
| Mail.ru | 5.9% |
| Yandex | 5.0% |
| Avito | 3.6% |
| Facebook | 1.4% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 1.4% of live proxies get through
- **Avito** — 3.6% of live proxies get through
- **Yandex** — 5.0% of live proxies get through
- **Mail.ru** — 5.9% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 9.6% | 9.4% | 5.5% | 21.1% | 18.9% | 25.9% |
| residential | 35.2% | 33.5% | 32.3% | 34.0% | 34.8% | 35.1% |
| mobile | 66.7% | 69.7% | 54.5% | 66.7% | 75.8% | 66.7% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 19.4% | 8.0% | 17.8% | 17.7% |
| Indonesia (ID) | 38.7% | 42.6% | 45.4% | 45.1% |
| Canada (CA) | 4.0% | 2.1% | 26.6% | 22.6% |
| Australia (AU) | 2.3% | 2.6% | 20.8% | 22.1% |
| India (IN) | 20.9% | 17.6% | 26.2% | 24.6% |
| Brazil (BR) | 21.3% | 14.3% | 23.3% | 26.7% |
| Mexico (MX) | 14.1% | 12.5% | 27.8% | 25.5% |
| Japan (JP) | 7.0% | 4.1% | 24.8% | 23.1% |
| Spain (ES) | 4.6% | 4.6% | 23.5% | 17.1% |
| Germany (DE) | 10.2% | 5.4% | 16.7% | 13.4% |
| Singapore (SG) | 15.3% | 10.2% | 25.4% | 18.6% |
| Israel (IL) | 3.5% | 1.7% | 24.9% | 19.1% |
| Türkiye (TR) | 12.1% | 12.7% | 12.1% | 14.6% |
| South Africa (ZA) | 15.0% | 11.4% | 25.7% | 23.6% |
| Hong Kong (HK) | 12.3% | 8.7% | 20.3% | 22.5% |
| South Korea (KR) | 4.7% | 3.1% | 26.4% | 20.9% |
| Colombia (CO) | 23.7% | 26.3% | 25.4% | 24.6% |
| Thailand (TH) | 40.7% | 39.6% | 44.0% | 39.6% |
| United Kingdom (GB) | 10.0% | 4.4% | 12.2% | 13.3% |
| China (CN) | 0.0% | 0.0% | 0.0% | 11.9% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 485 daily snapshots since 2025-04-09 |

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
