# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-20 06:40 UTC · **History:** 481 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 25.4% |
| TikTok | 20.5% |
| Reddit | 19.7% |
| Google | 17.5% |
| OK.ru | 16.9% |
| LinkedIn | 16.4% |
| YouTube | 15.6% |
| Instagram | 12.1% |
| Qzone | 10.9% |
| Telegram | 10.1% |
| Mail.ru | 4.4% |
| Avito | 3.1% |
| Yandex | 3.0% |
| Facebook | 1.1% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 1.1% of live proxies get through
- **Yandex** — 3.0% of live proxies get through
- **Avito** — 3.1% of live proxies get through
- **Mail.ru** — 4.4% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 9.1% | 9.3% | 4.4% | 17.6% | 11.0% | 25.6% |
| residential | 30.0% | 24.3% | 22.9% | 24.2% | 23.7% | 24.6% |
| mobile | 20.0% | 70.0% | 60.0% | 70.0% | 70.0% | 70.0% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 14.6% | 6.2% | 13.4% | 10.3% |
| Indonesia (ID) | 38.7% | 37.7% | 40.1% | 37.0% |
| India (IN) | 19.1% | 11.9% | 14.9% | 14.4% |
| Brazil (BR) | 24.3% | 11.9% | 23.8% | 15.1% |
| Australia (AU) | 0.6% | 0.6% | 22.0% | 14.1% |
| Spain (ES) | 1.8% | 1.2% | 18.3% | 9.1% |
| Canada (CA) | 9.8% | 0.7% | 19.0% | 9.2% |
| Germany (DE) | 8.9% | 5.9% | 14.8% | 7.4% |
| Japan (JP) | 12.7% | 5.2% | 22.4% | 16.4% |
| Thailand (TH) | 46.2% | 40.9% | 46.2% | 40.9% |
| Mexico (MX) | 10.5% | 7.3% | 21.0% | 12.9% |
| Singapore (SG) | 14.5% | 6.5% | 17.7% | 10.5% |
| Türkiye (TR) | 7.1% | 2.0% | 3.0% | 1.0% |
| Israel (IL) | 4.0% | 3.0% | 17.2% | 10.1% |
| China (CN) | 1.1% | 0.0% | 0.0% | 10.5% |
| Hong Kong (HK) | 23.4% | 12.8% | 16.0% | 19.1% |
| South Africa (ZA) | 9.8% | 2.2% | 18.5% | 9.8% |
| South Korea (KR) | 3.8% | 1.3% | 21.5% | 11.4% |
| Russia (RU) | 31.9% | 5.6% | 18.1% | 5.6% |
| Colombia (CO) | 15.2% | 15.2% | 18.2% | 16.7% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 481 daily snapshots since 2025-04-09 |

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
