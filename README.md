# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-18 06:40 UTC · **History:** 479 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 27.9% |
| TikTok | 26.0% |
| Google | 23.3% |
| Reddit | 22.1% |
| OK.ru | 21.4% |
| LinkedIn | 21.1% |
| YouTube | 20.8% |
| Instagram | 17.1% |
| Telegram | 15.1% |
| Qzone | 14.9% |
| Mail.ru | 6.8% |
| Yandex | 4.6% |
| Avito | 4.4% |
| Facebook | 1.3% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 1.3% of live proxies get through
- **Avito** — 4.4% of live proxies get through
- **Yandex** — 4.6% of live proxies get through
- **Mail.ru** — 6.8% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 9.9% | 10.2% | 4.6% | 19.2% | 11.1% | 22.7% |
| residential | 40.7% | 33.8% | 32.7% | 34.3% | 33.5% | 33.9% |
| mobile | 31.0% | 72.4% | 65.5% | 72.4% | 69.0% | 69.0% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 15.9% | 5.4% | 15.8% | 11.5% |
| Indonesia (ID) | 55.5% | 50.8% | 55.2% | 50.2% |
| Brazil (BR) | 27.6% | 11.4% | 22.2% | 17.3% |
| India (IN) | 25.7% | 21.3% | 21.9% | 22.4% |
| Canada (CA) | 5.9% | 0.0% | 23.5% | 8.2% |
| Australia (AU) | 3.8% | 1.3% | 26.1% | 19.7% |
| Spain (ES) | 6.2% | 4.8% | 18.5% | 10.3% |
| Japan (JP) | 15.1% | 7.2% | 23.7% | 12.2% |
| Mexico (MX) | 18.9% | 13.9% | 26.2% | 19.7% |
| Singapore (SG) | 16.0% | 7.6% | 25.2% | 12.6% |
| Germany (DE) | 11.7% | 7.2% | 12.6% | 7.2% |
| Türkiye (TR) | 16.0% | 8.5% | 10.6% | 6.4% |
| South Africa (ZA) | 15.1% | 9.3% | 26.7% | 16.3% |
| Hong Kong (HK) | 14.8% | 9.9% | 17.3% | 13.6% |
| Thailand (TH) | 49.4% | 48.1% | 50.6% | 44.3% |
| Colombia (CO) | 31.2% | 29.9% | 23.4% | 27.3% |
| South Korea (KR) | 6.8% | 1.4% | 27.0% | 10.8% |
| Israel (IL) | 2.9% | 1.4% | 22.9% | 4.3% |
| United Kingdom (GB) | 13.4% | 6.0% | 7.5% | 7.5% |
| The Netherlands (NL) | 12.7% | 12.7% | 14.3% | 12.7% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 479 daily snapshots since 2025-04-09 |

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
