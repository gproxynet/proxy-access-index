# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-16 06:40 UTC · **History:** 477 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 19.5% |
| TikTok | 19.2% |
| Google | 16.4% |
| LinkedIn | 14.4% |
| Reddit | 14.0% |
| OK.ru | 14.0% |
| YouTube | 13.9% |
| Instagram | 10.2% |
| Qzone | 9.3% |
| Telegram | 8.8% |
| Mail.ru | 3.9% |
| Avito | 3.4% |
| Yandex | 3.2% |
| Facebook | 0.6% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 0.6% of live proxies get through
- **Yandex** — 3.2% of live proxies get through
- **Avito** — 3.4% of live proxies get through
- **Mail.ru** — 3.9% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 8.5% | 8.9% | 4.0% | 17.2% | 9.9% | 17.9% |
| residential | 30.6% | 22.0% | 20.6% | 22.0% | 21.9% | 21.8% |
| mobile | 10.5% | 63.2% | 57.9% | 63.2% | 68.4% | 52.6% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 14.4% | 4.3% | 12.5% | 8.1% |
| Indonesia (ID) | 35.5% | 31.7% | 32.8% | 32.8% |
| Canada (CA) | 3.2% | 0.6% | 15.4% | 9.0% |
| Brazil (BR) | 28.4% | 9.7% | 25.2% | 16.8% |
| India (IN) | 20.1% | 11.8% | 16.0% | 18.8% |
| Germany (DE) | 11.1% | 7.4% | 16.3% | 8.1% |
| Australia (AU) | 5.2% | 0.7% | 24.6% | 18.7% |
| Japan (JP) | 16.2% | 4.8% | 21.0% | 12.4% |
| Spain (ES) | 1.9% | 3.8% | 15.2% | 3.8% |
| Singapore (SG) | 7.7% | 4.8% | 22.1% | 6.7% |
| Mexico (MX) | 11.5% | 5.2% | 27.1% | 14.6% |
| China (CN) | 1.1% | 0.0% | 0.0% | 16.5% |
| Hong Kong (HK) | 13.3% | 13.3% | 13.3% | 12.0% |
| United Kingdom (GB) | 4.3% | 2.9% | 10.1% | 4.3% |
| South Korea (KR) | 8.8% | 4.4% | 26.5% | 19.1% |
| Israel (IL) | 7.6% | 1.5% | 24.2% | 7.6% |
| South Africa (ZA) | 9.5% | 3.2% | 23.8% | 9.5% |
| Russia (RU) | 35.0% | 5.0% | 23.3% | 3.3% |
| Colombia (CO) | 12.7% | 12.7% | 10.9% | 14.5% |
| Switzerland (CH) | 10.6% | 4.3% | 14.9% | 17.0% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 477 daily snapshots since 2025-04-09 |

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
