# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-03 06:40 UTC · **History:** 464 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| Google | 27.1% |
| Qzone | 20.9% |
| TikTok | 20.5% |
| YouTube | 20.4% |
| LinkedIn | 20.1% |
| X (Twitter) | 18.6% |
| Instagram | 18.3% |
| OK.ru | 18.0% |
| Telegram | 12.2% |
| Mail.ru | 8.2% |
| Yandex | 6.4% |
| Reddit | 6.0% |
| Avito | 2.6% |
| Facebook | 2.0% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 2.0% of live proxies get through
- **Avito** — 2.6% of live proxies get through
- **Reddit** — 6.0% of live proxies get through
- **Yandex** — 6.4% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| residential | 33.9% | 21.4% | 20.6% | 21.8% | 22.9% | 20.6% |
| hosting | 19.6% | 17.8% | 14.7% | 17.9% | 15.7% | 15.2% |
| mobile | 41.7% | 69.4% | 55.6% | 58.3% | 69.4% | 61.1% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 22.4% | 9.6% | 12.6% | 9.6% |
| Indonesia (ID) | 20.3% | 23.2% | 25.4% | 22.5% |
| The Netherlands (NL) | 43.7% | 46.8% | 42.1% | 39.7% |
| Türkiye (TR) | 73.8% | 3.7% | 3.7% | 3.7% |
| China (CN) | 7.8% | 0.0% | 0.0% | 18.6% |
| Germany (DE) | 26.6% | 19.1% | 14.9% | 18.1% |
| Brazil (BR) | 38.0% | 16.3% | 17.4% | 18.5% |
| India (IN) | 22.7% | 17.3% | 17.3% | 14.7% |
| Singapore (SG) | 24.2% | 10.6% | 15.2% | 18.2% |
| Russia (RU) | 40.9% | 4.5% | 28.8% | 10.6% |
| Vietnam (VN) | 33.9% | 35.6% | 27.1% | 39.0% |
| Pakistan (PK) | 68.5% | 57.4% | 64.8% | 57.4% |
| Japan (JP) | 28.3% | 10.9% | 17.4% | 15.2% |
| Canada (CA) | 8.9% | 4.4% | 22.2% | 8.9% |
| Hong Kong (HK) | 27.3% | 25.0% | 22.7% | 22.7% |
| United Kingdom (GB) | 9.8% | 4.9% | 4.9% | 7.3% |
| Colombia (CO) | 14.6% | 17.1% | 17.1% | 14.6% |
| Mexico (MX) | 20.5% | 30.8% | 33.3% | 30.8% |
| France (FR) | 8.8% | 11.8% | 14.7% | 14.7% |
| South Africa (ZA) | 19.4% | 9.7% | 25.8% | 9.7% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 464 daily snapshots since 2025-04-09 |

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
