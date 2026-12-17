# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-17 06:40 UTC · **History:** 478 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 23.9% |
| TikTok | 22.8% |
| Google | 20.2% |
| Reddit | 18.9% |
| OK.ru | 18.4% |
| LinkedIn | 17.8% |
| YouTube | 17.5% |
| Instagram | 13.4% |
| Telegram | 12.4% |
| Qzone | 12.0% |
| Mail.ru | 6.1% |
| Yandex | 4.6% |
| Avito | 4.0% |
| Facebook | 0.8% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 0.8% of live proxies get through
- **Avito** — 4.0% of live proxies get through
- **Yandex** — 4.6% of live proxies get through
- **Mail.ru** — 6.1% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 10.1% | 9.8% | 4.5% | 19.3% | 10.8% | 20.9% |
| residential | 36.4% | 29.0% | 26.9% | 27.8% | 28.3% | 28.1% |
| mobile | 5.0% | 65.0% | 60.0% | 55.0% | 65.0% | 65.0% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 17.5% | 6.6% | 14.8% | 9.9% |
| Indonesia (ID) | 38.3% | 30.6% | 31.6% | 29.6% |
| Brazil (BR) | 34.7% | 17.0% | 31.8% | 23.9% |
| Canada (CA) | 5.2% | 1.2% | 20.9% | 8.7% |
| India (IN) | 24.6% | 16.4% | 15.8% | 17.5% |
| Australia (AU) | 4.3% | 0.6% | 27.2% | 19.1% |
| Germany (DE) | 10.7% | 8.4% | 15.3% | 12.2% |
| Japan (JP) | 13.2% | 3.9% | 22.5% | 12.4% |
| Spain (ES) | 3.9% | 4.7% | 21.1% | 8.6% |
| Singapore (SG) | 13.2% | 5.8% | 24.8% | 12.4% |
| Mexico (MX) | 10.6% | 8.8% | 28.3% | 15.0% |
| Türkiye (TR) | 9.9% | 1.4% | 2.8% | 1.4% |
| South Korea (KR) | 4.2% | 4.2% | 19.7% | 11.3% |
| Israel (IL) | 2.9% | 1.4% | 26.1% | 7.2% |
| United Kingdom (GB) | 13.0% | 2.9% | 11.6% | 4.3% |
| Hong Kong (HK) | 13.0% | 8.7% | 13.0% | 10.1% |
| South Africa (ZA) | 10.3% | 5.9% | 26.5% | 14.7% |
| Russia (RU) | 44.4% | 4.8% | 27.0% | 6.3% |
| The Netherlands (NL) | 10.2% | 8.5% | 11.9% | 10.2% |
| Colombia (CO) | 22.2% | 16.7% | 24.1% | 22.2% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 478 daily snapshots since 2025-04-09 |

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
