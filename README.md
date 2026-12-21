# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-21 06:40 UTC · **History:** 482 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 25.6% |
| Reddit | 20.6% |
| TikTok | 20.3% |
| OK.ru | 16.9% |
| Google | 16.8% |
| LinkedIn | 16.4% |
| YouTube | 14.6% |
| Instagram | 11.0% |
| Telegram | 10.6% |
| Qzone | 9.8% |
| Mail.ru | 3.8% |
| Yandex | 3.2% |
| Avito | 2.8% |
| Facebook | 0.7% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 0.7% of live proxies get through
- **Avito** — 2.8% of live proxies get through
- **Yandex** — 3.2% of live proxies get through
- **Mail.ru** — 3.8% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 8.6% | 8.3% | 4.3% | 16.9% | 11.2% | 24.6% |
| residential | 32.7% | 25.9% | 23.3% | 26.3% | 25.6% | 26.7% |
| mobile | 23.5% | 82.4% | 76.5% | 82.4% | 82.4% | 82.4% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 16.6% | 6.3% | 14.2% | 10.4% |
| Indonesia (ID) | 28.4% | 26.6% | 35.8% | 29.5% |
| Australia (AU) | 2.1% | 1.7% | 22.4% | 16.0% |
| Canada (CA) | 5.8% | 3.8% | 17.8% | 11.1% |
| India (IN) | 19.7% | 11.4% | 17.1% | 17.1% |
| Spain (ES) | 4.9% | 3.3% | 16.5% | 11.0% |
| Brazil (BR) | 26.1% | 12.8% | 22.2% | 19.4% |
| Singapore (SG) | 12.9% | 4.1% | 20.0% | 12.9% |
| Germany (DE) | 9.3% | 9.3% | 15.4% | 9.9% |
| Japan (JP) | 11.2% | 2.8% | 23.8% | 11.9% |
| Mexico (MX) | 12.4% | 8.8% | 21.9% | 13.1% |
| Türkiye (TR) | 8.5% | 3.4% | 4.3% | 5.1% |
| Israel (IL) | 4.3% | 1.7% | 20.5% | 5.1% |
| South Korea (KR) | 3.9% | 2.0% | 17.6% | 15.7% |
| South Africa (ZA) | 10.1% | 6.1% | 19.2% | 9.1% |
| Hong Kong (HK) | 14.0% | 7.5% | 17.2% | 17.2% |
| China (CN) | 1.2% | 0.0% | 0.0% | 16.9% |
| Thailand (TH) | 42.7% | 34.1% | 30.5% | 37.8% |
| The Netherlands (NL) | 12.5% | 9.4% | 9.4% | 10.9% |
| Russia (RU) | 38.3% | 3.3% | 21.7% | 1.7% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 482 daily snapshots since 2025-04-09 |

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
