# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-22 06:40 UTC · **History:** 483 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 27.0% |
| Reddit | 23.5% |
| TikTok | 21.4% |
| Google | 18.0% |
| OK.ru | 18.0% |
| LinkedIn | 17.8% |
| YouTube | 15.2% |
| Instagram | 11.9% |
| Telegram | 11.3% |
| Qzone | 10.4% |
| Mail.ru | 4.9% |
| Yandex | 4.1% |
| Avito | 3.5% |
| Facebook | 0.7% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 0.7% of live proxies get through
- **Avito** — 3.5% of live proxies get through
- **Yandex** — 4.1% of live proxies get through
- **Mail.ru** — 4.9% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 8.1% | 7.2% | 3.4% | 17.2% | 10.9% | 25.1% |
| residential | 36.1% | 29.3% | 26.9% | 28.5% | 29.8% | 29.9% |
| mobile | 29.6% | 59.3% | 48.1% | 66.7% | 59.3% | 63.0% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 16.9% | 5.2% | 14.7% | 11.1% |
| Indonesia (ID) | 37.1% | 32.2% | 39.4% | 37.5% |
| Canada (CA) | 3.8% | 2.3% | 23.1% | 11.0% |
| Australia (AU) | 2.0% | 1.2% | 19.8% | 13.8% |
| Brazil (BR) | 23.6% | 12.7% | 17.7% | 21.8% |
| Spain (ES) | 4.7% | 3.3% | 18.3% | 10.3% |
| India (IN) | 22.7% | 10.0% | 16.1% | 13.7% |
| Mexico (MX) | 11.6% | 10.5% | 20.3% | 15.7% |
| Singapore (SG) | 14.3% | 6.5% | 23.2% | 13.1% |
| Germany (DE) | 9.9% | 4.9% | 16.7% | 10.5% |
| Japan (JP) | 9.6% | 3.2% | 19.1% | 15.3% |
| Israel (IL) | 5.6% | 1.4% | 19.7% | 6.3% |
| Türkiye (TR) | 12.3% | 6.9% | 5.4% | 6.9% |
| South Korea (KR) | 3.8% | 1.0% | 22.9% | 14.3% |
| Hong Kong (HK) | 13.7% | 6.9% | 19.6% | 16.7% |
| South Africa (ZA) | 11.0% | 5.0% | 16.0% | 8.0% |
| China (CN) | 0.0% | 0.0% | 0.0% | 11.7% |
| Russia (RU) | 36.1% | 1.4% | 19.4% | 1.4% |
| United Kingdom (GB) | 4.3% | 1.4% | 7.1% | 4.3% |
| The Netherlands (NL) | 6.8% | 3.4% | 3.4% | 5.1% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 483 daily snapshots since 2025-04-09 |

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
