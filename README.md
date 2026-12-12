# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-12 06:40 UTC · **History:** 473 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 17.4% |
| Qzone | 16.5% |
| TikTok | 16.2% |
| Google | 15.3% |
| LinkedIn | 14.4% |
| YouTube | 12.5% |
| OK.ru | 12.4% |
| Reddit | 10.8% |
| Instagram | 10.1% |
| Telegram | 8.7% |
| Mail.ru | 4.5% |
| Yandex | 3.0% |
| Avito | 2.8% |
| Facebook | 0.6% |
| VK | 0.1% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.1% of live proxies get through
- **Facebook** — 0.6% of live proxies get through
- **Avito** — 2.8% of live proxies get through
- **Yandex** — 3.0% of live proxies get through
- **Mail.ru** — 4.5% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 9.2% | 9.8% | 6.0% | 14.9% | 12.2% | 17.4% |
| residential | 25.6% | 15.9% | 15.9% | 17.1% | 16.9% | 16.2% |
| mobile | 17.6% | 82.4% | 76.5% | 88.2% | 82.4% | 82.4% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 14.4% | 6.5% | 12.2% | 10.8% |
| Indonesia (ID) | 18.8% | 14.8% | 20.3% | 19.5% |
| India (IN) | 26.5% | 20.4% | 20.4% | 17.7% |
| Canada (CA) | 2.8% | 0.9% | 17.4% | 10.1% |
| Brazil (BR) | 36.1% | 10.2% | 18.5% | 14.8% |
| Germany (DE) | 12.4% | 8.2% | 12.4% | 13.4% |
| Singapore (SG) | 14.6% | 12.5% | 17.7% | 13.5% |
| Japan (JP) | 17.7% | 5.1% | 25.3% | 8.9% |
| China (CN) | 0.0% | 0.0% | 0.0% | 15.6% |
| Mexico (MX) | 2.9% | 5.7% | 10.0% | 7.1% |
| Australia (AU) | 4.4% | 2.9% | 13.2% | 22.1% |
| Spain (ES) | 0.0% | 0.0% | 23.3% | 6.7% |
| Hong Kong (HK) | 10.9% | 12.7% | 25.5% | 25.5% |
| United Kingdom (GB) | 7.8% | 5.9% | 19.6% | 3.9% |
| South Africa (ZA) | 7.8% | 2.0% | 7.8% | 7.8% |
| The Netherlands (NL) | 20.4% | 18.4% | 18.4% | 16.3% |
| Israel (IL) | 4.3% | 0.0% | 26.1% | 6.5% |
| Russia (RU) | 26.7% | 0.0% | 8.9% | 0.0% |
| France (FR) | 29.7% | 27.0% | 27.0% | 27.0% |
| Colombia (CO) | 22.6% | 16.1% | 16.1% | 16.1% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 473 daily snapshots since 2025-04-09 |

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
