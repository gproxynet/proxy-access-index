# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-26 06:40 UTC · **History:** 487 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 27.9% |
| TikTok | 26.0% |
| Reddit | 24.3% |
| LinkedIn | 23.4% |
| OK.ru | 18.7% |
| Google | 16.5% |
| YouTube | 15.7% |
| Instagram | 13.6% |
| Telegram | 11.4% |
| Qzone | 11.0% |
| Mail.ru | 4.9% |
| Yandex | 3.8% |
| Avito | 3.7% |
| Facebook | 1.1% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 1.1% of live proxies get through
- **Avito** — 3.7% of live proxies get through
- **Yandex** — 3.8% of live proxies get through
- **Mail.ru** — 4.9% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 7.3% | 7.6% | 5.4% | 22.4% | 18.0% | 25.2% |
| residential | 34.5% | 31.5% | 29.6% | 32.4% | 33.6% | 32.8% |
| mobile | 65.5% | 69.0% | 69.0% | 79.3% | 75.9% | 65.5% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 15.4% | 9.2% | 19.8% | 16.7% |
| Indonesia (ID) | 38.2% | 39.6% | 46.8% | 45.3% |
| Canada (CA) | 3.8% | 3.3% | 28.6% | 20.4% |
| Australia (AU) | 1.4% | 3.6% | 24.7% | 25.0% |
| India (IN) | 16.3% | 11.8% | 24.5% | 19.0% |
| Mexico (MX) | 11.3% | 9.9% | 24.3% | 20.2% |
| Japan (JP) | 4.9% | 3.9% | 26.9% | 25.8% |
| Brazil (BR) | 20.4% | 13.6% | 27.1% | 22.9% |
| Spain (ES) | 2.6% | 2.6% | 18.7% | 13.5% |
| Israel (IL) | 3.9% | 1.8% | 22.4% | 14.5% |
| Germany (DE) | 7.7% | 3.8% | 19.2% | 16.8% |
| Singapore (SG) | 14.0% | 9.0% | 26.5% | 20.5% |
| South Africa (ZA) | 7.9% | 5.3% | 25.8% | 19.9% |
| Türkiye (TR) | 12.8% | 7.4% | 10.1% | 10.1% |
| Hong Kong (HK) | 12.2% | 8.8% | 23.8% | 19.0% |
| South Korea (KR) | 2.2% | 4.3% | 26.8% | 15.9% |
| United Kingdom (GB) | 4.9% | 3.9% | 12.7% | 13.7% |
| Colombia (CO) | 27.1% | 26.0% | 28.1% | 25.0% |
| Thailand (TH) | 37.5% | 39.8% | 42.0% | 50.0% |
| Russia (RU) | 33.3% | 2.5% | 17.3% | 3.7% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 487 daily snapshots since 2025-04-09 |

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
