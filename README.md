# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-15 06:40 UTC · **History:** 476 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| Google | 19.5% |
| TikTok | 18.3% |
| X (Twitter) | 18.3% |
| LinkedIn | 15.9% |
| YouTube | 15.8% |
| OK.ru | 15.4% |
| Reddit | 15.3% |
| Instagram | 13.5% |
| Qzone | 12.4% |
| Telegram | 10.6% |
| Mail.ru | 5.3% |
| Yandex | 3.5% |
| Avito | 3.0% |
| Facebook | 0.7% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 0.7% of live proxies get through
- **Avito** — 3.0% of live proxies get through
- **Yandex** — 3.5% of live proxies get through
- **Mail.ru** — 5.3% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 9.2% | 8.2% | 4.9% | 12.4% | 7.6% | 12.4% |
| residential | 34.6% | 25.8% | 25.2% | 26.0% | 27.2% | 26.2% |
| mobile | 29.6% | 74.1% | 70.4% | 70.4% | 70.4% | 55.6% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 16.3% | 6.7% | 11.9% | 5.9% |
| Indonesia (ID) | 31.7% | 30.2% | 30.7% | 32.2% |
| Brazil (BR) | 34.8% | 17.1% | 20.3% | 20.3% |
| India (IN) | 28.0% | 20.4% | 19.7% | 22.3% |
| Canada (CA) | 2.1% | 0.0% | 9.0% | 4.9% |
| Germany (DE) | 13.8% | 5.5% | 13.8% | 9.2% |
| Singapore (SG) | 11.0% | 9.2% | 17.4% | 10.1% |
| Australia (AU) | 3.1% | 0.0% | 15.5% | 11.3% |
| Japan (JP) | 14.7% | 6.3% | 13.7% | 10.5% |
| Spain (ES) | 4.3% | 4.3% | 14.0% | 2.2% |
| China (CN) | 1.1% | 1.1% | 0.0% | 18.2% |
| Mexico (MX) | 9.2% | 9.2% | 17.2% | 11.5% |
| Hong Kong (HK) | 13.2% | 5.9% | 5.9% | 10.3% |
| Russia (RU) | 46.0% | 6.3% | 28.6% | 4.8% |
| Israel (IL) | 1.6% | 0.0% | 14.5% | 3.2% |
| Colombia (CO) | 15.0% | 10.0% | 13.3% | 10.0% |
| United Kingdom (GB) | 3.4% | 3.4% | 10.2% | 3.4% |
| South Korea (KR) | 1.7% | 1.7% | 12.1% | 8.6% |
| South Africa (ZA) | 7.0% | 5.3% | 12.3% | 7.0% |
| The Netherlands (NL) | 20.8% | 14.6% | 16.7% | 14.6% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 476 daily snapshots since 2025-04-09 |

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
