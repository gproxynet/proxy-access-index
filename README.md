# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-02 06:40 UTC · **History:** 463 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| Google | 30.3% |
| Qzone | 24.1% |
| YouTube | 23.9% |
| LinkedIn | 23.9% |
| TikTok | 22.8% |
| Instagram | 21.6% |
| OK.ru | 21.3% |
| X (Twitter) | 15.6% |
| Telegram | 15.6% |
| Reddit | 12.1% |
| Mail.ru | 9.7% |
| Yandex | 6.8% |
| Avito | 4.5% |
| Facebook | 2.1% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 2.1% of live proxies get through
- **Avito** — 4.5% of live proxies get through
- **Yandex** — 6.8% of live proxies get through
- **Mail.ru** — 9.7% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| residential | 37.1% | 27.2% | 25.8% | 25.5% | 28.7% | 16.9% |
| hosting | 19.7% | 17.9% | 14.1% | 17.5% | 16.1% | 13.3% |
| mobile | 50.0% | 57.1% | 59.5% | 54.8% | 47.6% | 26.2% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 20.7% | 9.4% | 9.9% | 12.5% |
| Indonesia (ID) | 36.1% | 43.7% | 44.1% | 42.4% |
| Türkiye (TR) | 51.4% | 4.6% | 6.3% | 6.9% |
| The Netherlands (NL) | 40.7% | 40.7% | 41.6% | 36.3% |
| China (CN) | 10.8% | 0.0% | 0.0% | 19.8% |
| Brazil (BR) | 42.2% | 14.7% | 18.3% | 16.5% |
| Germany (DE) | 20.4% | 14.3% | 17.3% | 19.4% |
| India (IN) | 36.8% | 20.7% | 18.4% | 31.0% |
| Singapore (SG) | 31.8% | 22.4% | 30.6% | 24.7% |
| Vietnam (VN) | 38.1% | 41.7% | 36.9% | 34.5% |
| Colombia (CO) | 27.7% | 20.0% | 16.9% | 15.4% |
| Mexico (MX) | 21.0% | 21.0% | 17.7% | 19.4% |
| Pakistan (PK) | 57.1% | 62.5% | 53.6% | 57.1% |
| Canada (CA) | 5.8% | 3.8% | 15.4% | 7.7% |
| Japan (JP) | 36.0% | 18.0% | 26.0% | 16.0% |
| Russia (RU) | 56.2% | 10.4% | 31.2% | 12.5% |
| Philippines (PH) | 46.7% | 37.8% | 42.2% | 42.2% |
| Hong Kong (HK) | 37.2% | 30.2% | 25.6% | 30.2% |
| France (FR) | 14.6% | 14.6% | 19.5% | 19.5% |
| United Kingdom (GB) | 9.8% | 4.9% | 9.8% | 7.3% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 463 daily snapshots since 2025-04-09 |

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
