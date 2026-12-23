# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-23 06:40 UTC · **History:** 484 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 27.2% |
| Reddit | 24.1% |
| TikTok | 21.7% |
| LinkedIn | 19.9% |
| OK.ru | 16.9% |
| Google | 16.7% |
| YouTube | 14.5% |
| Instagram | 11.4% |
| Telegram | 11.1% |
| Qzone | 9.7% |
| Mail.ru | 4.5% |
| Yandex | 4.0% |
| Avito | 3.8% |
| Facebook | 1.1% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 1.1% of live proxies get through
- **Avito** — 3.8% of live proxies get through
- **Yandex** — 4.0% of live proxies get through
- **Mail.ru** — 4.5% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 8.1% | 7.8% | 3.8% | 18.1% | 14.1% | 24.8% |
| residential | 34.1% | 27.4% | 26.2% | 28.2% | 31.2% | 31.5% |
| mobile | 45.2% | 80.6% | 83.9% | 83.9% | 80.6% | 77.4% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 17.0% | 6.1% | 14.9% | 11.8% |
| Indonesia (ID) | 33.9% | 30.4% | 39.9% | 36.0% |
| Australia (AU) | 2.5% | 1.8% | 20.7% | 17.9% |
| Canada (CA) | 2.2% | 1.5% | 21.2% | 20.4% |
| India (IN) | 18.9% | 14.8% | 19.7% | 18.2% |
| Spain (ES) | 3.3% | 3.3% | 14.2% | 16.6% |
| Brazil (BR) | 21.7% | 12.6% | 22.2% | 23.7% |
| Japan (JP) | 8.0% | 2.5% | 20.0% | 17.0% |
| Mexico (MX) | 12.1% | 7.4% | 20.0% | 21.6% |
| Germany (DE) | 8.4% | 3.4% | 12.8% | 8.9% |
| Singapore (SG) | 17.9% | 7.7% | 28.0% | 17.3% |
| Israel (IL) | 3.7% | 1.8% | 22.6% | 12.2% |
| Türkiye (TR) | 11.8% | 7.4% | 6.6% | 7.4% |
| South Africa (ZA) | 6.8% | 3.4% | 22.0% | 16.9% |
| South Korea (KR) | 4.2% | 1.7% | 21.2% | 16.9% |
| Hong Kong (HK) | 10.5% | 4.2% | 21.1% | 18.9% |
| United Kingdom (GB) | 7.1% | 3.5% | 10.6% | 12.9% |
| Thailand (TH) | 43.7% | 31.0% | 36.6% | 40.8% |
| Russia (RU) | 25.0% | 3.1% | 17.2% | 6.2% |
| China (CN) | 0.0% | 0.0% | 0.0% | 22.6% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 484 daily snapshots since 2025-04-09 |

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
