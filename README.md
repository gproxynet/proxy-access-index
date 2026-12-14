# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-14 06:40 UTC · **History:** 475 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| TikTok | 18.7% |
| X (Twitter) | 18.7% |
| Google | 15.7% |
| LinkedIn | 14.5% |
| YouTube | 13.3% |
| OK.ru | 13.3% |
| Reddit | 11.8% |
| Instagram | 10.3% |
| Telegram | 9.2% |
| Qzone | 9.2% |
| Mail.ru | 4.8% |
| Yandex | 3.4% |
| Avito | 2.7% |
| Facebook | 0.8% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 0.8% of live proxies get through
- **Avito** — 2.7% of live proxies get through
- **Yandex** — 3.4% of live proxies get through
- **Mail.ru** — 4.8% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 9.5% | 9.6% | 5.7% | 19.0% | 10.4% | 18.5% |
| residential | 25.9% | 17.9% | 16.8% | 17.1% | 19.9% | 17.8% |
| mobile | 16.7% | 77.8% | 77.8% | 77.8% | 77.8% | 83.3% |
| unknown | 18.8% | 37.5% | 6.2% | 37.5% | 31.2% | 31.2% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 15.3% | 6.9% | 17.6% | 10.7% |
| Indonesia (ID) | 18.2% | 17.5% | 27.3% | 21.4% |
| Canada (CA) | 4.4% | 0.9% | 16.7% | 12.3% |
| India (IN) | 24.3% | 15.3% | 15.3% | 19.8% |
| Brazil (BR) | 24.5% | 5.7% | 17.9% | 8.5% |
| Germany (DE) | 7.8% | 6.8% | 12.6% | 9.7% |
| China (CN) | 0.0% | 0.0% | 0.0% | 19.2% |
| Singapore (SG) | 13.5% | 7.3% | 18.8% | 5.2% |
| Japan (JP) | 15.2% | 4.3% | 21.7% | 7.6% |
| Australia (AU) | 1.3% | 1.3% | 29.1% | 11.4% |
| Spain (ES) | 2.7% | 2.7% | 17.8% | 8.2% |
| Mexico (MX) | 6.8% | 9.6% | 16.4% | 12.3% |
| Israel (IL) | 4.8% | 3.2% | 21.0% | 8.1% |
| Hong Kong (HK) | 15.0% | 10.0% | 13.3% | 13.3% |
| United Kingdom (GB) | 10.2% | 6.8% | 13.6% | 10.2% |
| Russia (RU) | 40.4% | 3.5% | 24.6% | 5.3% |
| The Netherlands (NL) | 24.5% | 18.9% | 20.8% | 20.8% |
| South Africa (ZA) | 6.2% | 6.2% | 29.2% | 2.1% |
| South Korea (KR) | 6.8% | 2.3% | 13.6% | 4.5% |
| Ireland (IE) | 7.0% | 2.3% | 30.2% | 14.0% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 475 daily snapshots since 2025-04-09 |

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
