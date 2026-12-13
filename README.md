# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-13 06:40 UTC · **History:** 474 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| TikTok | 18.8% |
| X (Twitter) | 17.2% |
| Google | 15.5% |
| YouTube | 13.9% |
| LinkedIn | 12.8% |
| OK.ru | 12.8% |
| Reddit | 11.3% |
| Instagram | 10.1% |
| Telegram | 9.3% |
| Qzone | 9.1% |
| Mail.ru | 4.4% |
| Avito | 3.6% |
| Yandex | 2.7% |
| Facebook | 0.9% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 0.9% of live proxies get through
- **Yandex** — 2.7% of live proxies get through
- **Avito** — 3.6% of live proxies get through
- **Mail.ru** — 4.4% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 9.1% | 11.2% | 5.3% | 20.2% | 9.5% | 17.5% |
| residential | 24.9% | 16.8% | 15.9% | 15.8% | 16.7% | 15.8% |
| mobile | 19.0% | 66.7% | 61.9% | 71.4% | 61.9% | 61.9% |
| unknown | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% | 0.0% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 14.4% | 5.6% | 19.1% | 8.9% |
| Indonesia (ID) | 20.9% | 19.4% | 21.7% | 15.5% |
| India (IN) | 24.1% | 17.0% | 25.9% | 23.2% |
| Brazil (BR) | 29.4% | 8.3% | 11.9% | 7.3% |
| Germany (DE) | 8.6% | 2.2% | 12.9% | 6.5% |
| Canada (CA) | 4.3% | 2.2% | 18.5% | 7.6% |
| Singapore (SG) | 17.9% | 10.7% | 19.0% | 11.9% |
| China (CN) | 0.0% | 0.0% | 0.0% | 23.4% |
| Mexico (MX) | 4.6% | 7.7% | 9.2% | 9.2% |
| Spain (ES) | 4.7% | 0.0% | 21.9% | 6.2% |
| Japan (JP) | 19.4% | 4.8% | 25.8% | 9.7% |
| South Africa (ZA) | 6.9% | 5.2% | 19.0% | 8.6% |
| Australia (AU) | 5.5% | 0.0% | 27.3% | 10.9% |
| Colombia (CO) | 19.6% | 17.6% | 15.7% | 13.7% |
| United Kingdom (GB) | 8.2% | 8.2% | 16.3% | 4.1% |
| Hong Kong (HK) | 12.5% | 12.5% | 29.2% | 14.6% |
| The Netherlands (NL) | 14.6% | 18.8% | 16.7% | 14.6% |
| Russia (RU) | 33.3% | 6.2% | 14.6% | 10.4% |
| Israel (IL) | 2.2% | 0.0% | 28.3% | 6.5% |
| South Korea (KR) | 4.7% | 2.3% | 20.9% | 0.0% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 474 daily snapshots since 2025-04-09 |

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
