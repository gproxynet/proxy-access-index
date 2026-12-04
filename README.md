# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-04 06:40 UTC · **History:** 465 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| Google | 30.0% |
| YouTube | 25.5% |
| X (Twitter) | 24.7% |
| TikTok | 23.8% |
| Qzone | 23.8% |
| LinkedIn | 23.4% |
| Instagram | 22.8% |
| OK.ru | 22.8% |
| Telegram | 15.4% |
| Reddit | 11.8% |
| Mail.ru | 9.3% |
| Yandex | 6.1% |
| Avito | 5.0% |
| Facebook | 1.8% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 1.8% of live proxies get through
- **Avito** — 5.0% of live proxies get through
- **Yandex** — 6.1% of live proxies get through
- **Mail.ru** — 9.3% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| residential | 34.9% | 28.4% | 26.3% | 26.7% | 27.2% | 28.1% |
| hosting | 22.1% | 20.7% | 17.4% | 19.1% | 17.3% | 19.9% |
| mobile | 53.3% | 42.2% | 40.0% | 42.2% | 40.0% | 24.4% |
| unknown | 0.0% | 0.0% | 0.0% | 0.0% | 25.0% | 0.0% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 21.9% | 10.7% | 9.9% | 9.7% |
| Indonesia (ID) | 37.3% | 40.8% | 39.4% | 35.2% |
| The Netherlands (NL) | 56.0% | 54.0% | 54.0% | 40.7% |
| Türkiye (TR) | 61.7% | 9.8% | 9.0% | 8.3% |
| Brazil (BR) | 41.1% | 18.7% | 18.7% | 16.8% |
| Germany (DE) | 23.1% | 20.2% | 19.2% | 24.0% |
| Vietnam (VN) | 36.7% | 35.7% | 35.7% | 38.8% |
| India (IN) | 41.2% | 33.0% | 29.9% | 35.1% |
| China (CN) | 0.0% | 0.0% | 0.0% | 9.2% |
| Colombia (CO) | 18.6% | 17.4% | 20.9% | 18.6% |
| Mexico (MX) | 12.5% | 17.5% | 15.0% | 16.2% |
| Singapore (SG) | 21.5% | 9.2% | 15.4% | 13.8% |
| Russia (RU) | 41.0% | 6.6% | 24.6% | 6.6% |
| Thailand (TH) | 52.8% | 56.6% | 66.0% | 43.4% |
| Philippines (PH) | 27.5% | 29.4% | 33.3% | 27.5% |
| Canada (CA) | 10.6% | 10.6% | 17.0% | 14.9% |
| Hong Kong (HK) | 32.6% | 28.3% | 19.6% | 32.6% |
| Japan (JP) | 30.4% | 17.4% | 19.6% | 10.9% |
| Pakistan (PK) | 52.2% | 47.8% | 47.8% | 56.5% |
| Venezuela (VE) | 17.8% | 11.1% | 20.0% | 17.8% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 465 daily snapshots since 2025-04-09 |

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
