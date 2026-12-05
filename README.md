# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-05 06:40 UTC · **History:** 466 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| Google | 37.3% |
| X (Twitter) | 30.8% |
| LinkedIn | 30.7% |
| TikTok | 30.5% |
| YouTube | 30.4% |
| Qzone | 30.3% |
| Instagram | 29.1% |
| OK.ru | 29.0% |
| Telegram | 24.0% |
| Yandex | 14.2% |
| Mail.ru | 13.6% |
| Facebook | 8.9% |
| Reddit | 7.3% |
| Avito | 3.7% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Avito** — 3.7% of live proxies get through
- **Reddit** — 7.3% of live proxies get through
- **Facebook** — 8.9% of live proxies get through
- **Mail.ru** — 13.6% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 41.6% | 38.5% | 36.6% | 39.1% | 38.5% | 39.2% |
| residential | 32.8% | 20.7% | 20.4% | 20.3% | 21.8% | 21.1% |
| mobile | 32.0% | 56.0% | 44.0% | 56.0% | 42.0% | 50.0% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| The Netherlands (NL) | 87.0% | 84.8% | 84.9% | 82.5% |
| United States (US) | 23.1% | 10.1% | 12.8% | 12.8% |
| Indonesia (ID) | 31.4% | 28.6% | 30.3% | 32.4% |
| Türkiye (TR) | 44.3% | 2.8% | 3.4% | 4.0% |
| Vietnam (VN) | 41.5% | 32.1% | 34.0% | 24.5% |
| Brazil (BR) | 36.6% | 8.6% | 17.2% | 12.9% |
| Germany (DE) | 24.7% | 19.1% | 19.1% | 20.2% |
| India (IN) | 36.4% | 29.5% | 21.6% | 33.0% |
| China (CN) | 1.3% | 0.0% | 0.0% | 17.9% |
| Russia (RU) | 46.2% | 6.2% | 27.7% | 9.2% |
| Singapore (SG) | 21.0% | 11.3% | 12.9% | 11.3% |
| Mexico (MX) | 10.7% | 10.7% | 14.3% | 17.9% |
| Canada (CA) | 9.4% | 5.7% | 15.1% | 20.8% |
| Hong Kong (HK) | 30.6% | 24.5% | 24.5% | 26.5% |
| Japan (JP) | 41.3% | 13.0% | 15.2% | 19.6% |
| United Kingdom (GB) | 8.9% | 11.1% | 13.3% | 11.1% |
| France (FR) | 15.9% | 18.2% | 13.6% | 18.2% |
| Colombia (CO) | 17.1% | 14.6% | 14.6% | 17.1% |
| Thailand (TH) | 48.6% | 45.7% | 40.0% | 42.9% |
| Philippines (PH) | 33.3% | 33.3% | 30.0% | 33.3% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 466 daily snapshots since 2025-04-09 |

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
