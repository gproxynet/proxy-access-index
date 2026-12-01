# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-01 06:40 UTC · **History:** 462 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| Google | 31.6% |
| Qzone | 25.4% |
| YouTube | 25.3% |
| X (Twitter) | 25.3% |
| TikTok | 24.9% |
| LinkedIn | 24.6% |
| OK.ru | 23.0% |
| Instagram | 22.3% |
| Telegram | 16.9% |
| Mail.ru | 10.0% |
| Reddit | 9.3% |
| Yandex | 6.8% |
| Avito | 4.8% |
| Facebook | 2.1% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 2.1% of live proxies get through
- **Avito** — 4.8% of live proxies get through
- **Yandex** — 6.8% of live proxies get through
- **Reddit** — 9.3% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| residential | 38.0% | 28.0% | 25.6% | 27.4% | 27.8% | 28.7% |
| hosting | 22.0% | 20.1% | 16.0% | 19.7% | 18.3% | 18.6% |
| mobile | 25.0% | 58.3% | 61.1% | 66.7% | 61.1% | 66.7% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 24.1% | 11.2% | 12.2% | 13.7% |
| Indonesia (ID) | 35.0% | 34.1% | 36.4% | 36.9% |
| Türkiye (TR) | 50.6% | 6.2% | 5.1% | 5.1% |
| China (CN) | 8.1% | 0.0% | 0.0% | 21.6% |
| The Netherlands (NL) | 43.1% | 37.6% | 41.3% | 42.2% |
| Brazil (BR) | 45.3% | 21.7% | 27.4% | 25.5% |
| Germany (DE) | 27.7% | 23.8% | 23.8% | 17.8% |
| India (IN) | 37.9% | 27.6% | 25.3% | 29.9% |
| Vietnam (VN) | 38.3% | 38.3% | 39.5% | 25.9% |
| Singapore (SG) | 29.1% | 17.7% | 22.8% | 19.0% |
| Russia (RU) | 50.7% | 8.7% | 33.3% | 7.2% |
| Colombia (CO) | 21.0% | 19.4% | 21.0% | 25.8% |
| Mexico (MX) | 12.9% | 9.7% | 14.5% | 16.1% |
| Pakistan (PK) | 62.7% | 54.2% | 55.9% | 50.8% |
| Thailand (TH) | 66.7% | 58.3% | 56.2% | 56.2% |
| Japan (JP) | 39.6% | 25.0% | 35.4% | 27.1% |
| Hong Kong (HK) | 46.7% | 37.8% | 37.8% | 37.8% |
| Philippines (PH) | 40.0% | 31.1% | 40.0% | 42.2% |
| Bangladesh (BD) | 50.0% | 50.0% | 56.8% | 63.6% |
| United Kingdom (GB) | 14.0% | 11.6% | 11.6% | 9.3% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 462 daily snapshots since 2025-04-09 |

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
