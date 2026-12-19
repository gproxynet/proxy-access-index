# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-19 06:40 UTC · **History:** 480 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 30.3% |
| TikTok | 29.4% |
| Google | 26.4% |
| Reddit | 25.5% |
| OK.ru | 24.8% |
| YouTube | 24.2% |
| LinkedIn | 23.5% |
| Instagram | 20.5% |
| Qzone | 17.7% |
| Telegram | 17.6% |
| Mail.ru | 7.5% |
| Yandex | 5.8% |
| Avito | 4.9% |
| Facebook | 1.1% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 1.1% of live proxies get through
- **Avito** — 4.9% of live proxies get through
- **Yandex** — 5.8% of live proxies get through
- **Mail.ru** — 7.5% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 11.3% | 11.5% | 5.8% | 20.9% | 11.6% | 23.1% |
| residential | 43.0% | 38.0% | 36.7% | 38.5% | 36.6% | 38.0% |
| mobile | 80.0% | 84.0% | 76.0% | 72.0% | 76.0% | 72.0% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 16.8% | 6.9% | 17.7% | 10.3% |
| Indonesia (ID) | 52.7% | 51.8% | 55.9% | 48.4% |
| India (IN) | 32.1% | 23.3% | 27.0% | 22.8% |
| Brazil (BR) | 30.2% | 16.1% | 30.7% | 22.4% |
| Canada (CA) | 7.4% | 2.9% | 24.6% | 8.6% |
| Australia (AU) | 2.9% | 1.2% | 31.8% | 15.0% |
| Thailand (TH) | 51.2% | 54.2% | 56.6% | 49.4% |
| Spain (ES) | 5.1% | 1.9% | 17.1% | 11.4% |
| Mexico (MX) | 20.0% | 14.2% | 24.5% | 21.9% |
| Germany (DE) | 16.3% | 11.9% | 20.7% | 11.9% |
| Japan (JP) | 14.8% | 5.2% | 23.7% | 16.3% |
| Singapore (SG) | 14.1% | 7.8% | 21.1% | 11.7% |
| Türkiye (TR) | 16.9% | 14.4% | 16.1% | 13.6% |
| Colombia (CO) | 32.7% | 31.6% | 31.6% | 33.7% |
| Hong Kong (HK) | 16.3% | 15.2% | 20.7% | 17.4% |
| China (CN) | 1.1% | 0.0% | 0.0% | 14.3% |
| South Africa (ZA) | 16.9% | 12.4% | 24.7% | 16.9% |
| South Korea (KR) | 6.6% | 2.6% | 26.3% | 10.5% |
| Russia (RU) | 47.4% | 6.6% | 27.6% | 9.2% |
| Israel (IL) | 5.5% | 1.4% | 26.0% | 5.5% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 480 daily snapshots since 2025-04-09 |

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
