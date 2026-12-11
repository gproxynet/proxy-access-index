# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-11 06:40 UTC · **History:** 472 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 18.6% |
| TikTok | 17.5% |
| Google | 15.5% |
| Qzone | 13.7% |
| YouTube | 13.3% |
| LinkedIn | 12.8% |
| OK.ru | 11.0% |
| Reddit | 10.1% |
| Instagram | 9.3% |
| Telegram | 8.3% |
| Mail.ru | 3.9% |
| Yandex | 2.4% |
| Avito | 2.2% |
| Facebook | 0.8% |
| VK | 0.1% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.1% of live proxies get through
- **Facebook** — 0.8% of live proxies get through
- **Avito** — 2.2% of live proxies get through
- **Yandex** — 2.4% of live proxies get through
- **Mail.ru** — 3.9% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 8.9% | 10.4% | 5.1% | 17.8% | 10.1% | 20.3% |
| residential | 25.4% | 16.7% | 14.5% | 16.0% | 15.8% | 15.2% |
| mobile | 11.8% | 76.5% | 76.5% | 70.6% | 70.6% | 70.6% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 16.5% | 5.1% | 13.3% | 8.1% |
| Indonesia (ID) | 14.9% | 13.4% | 16.4% | 13.4% |
| Brazil (BR) | 33.7% | 10.6% | 15.4% | 11.5% |
| Canada (CA) | 1.1% | 1.1% | 15.8% | 13.7% |
| India (IN) | 33.0% | 21.3% | 19.1% | 19.1% |
| Germany (DE) | 6.5% | 4.3% | 15.2% | 6.5% |
| Singapore (SG) | 16.7% | 10.0% | 22.2% | 11.1% |
| Japan (JP) | 16.5% | 7.1% | 21.2% | 15.3% |
| Australia (AU) | 1.5% | 0.0% | 26.5% | 4.4% |
| Spain (ES) | 1.7% | 1.7% | 22.0% | 6.8% |
| United Kingdom (GB) | 3.5% | 1.8% | 8.8% | 1.8% |
| Israel (IL) | 0.0% | 3.6% | 20.0% | 10.9% |
| China (CN) | 0.0% | 0.0% | 0.0% | 23.1% |
| Russia (RU) | 34.0% | 2.1% | 12.8% | 2.1% |
| Hong Kong (HK) | 10.9% | 8.7% | 17.4% | 15.2% |
| South Africa (ZA) | 6.7% | 4.4% | 28.9% | 6.7% |
| The Netherlands (NL) | 9.3% | 7.0% | 9.3% | 9.3% |
| Mexico (MX) | 7.1% | 4.8% | 23.8% | 11.9% |
| South Korea (KR) | 2.4% | 0.0% | 9.5% | 11.9% |
| Colombia (CO) | 12.5% | 5.0% | 10.0% | 10.0% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 472 daily snapshots since 2025-04-09 |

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
