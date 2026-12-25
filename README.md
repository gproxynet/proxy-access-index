# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-25 06:40 UTC · **History:** 486 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 26.0% |
| TikTok | 23.4% |
| Reddit | 22.5% |
| LinkedIn | 20.1% |
| OK.ru | 15.7% |
| Google | 13.4% |
| YouTube | 12.2% |
| Instagram | 10.4% |
| Telegram | 8.7% |
| Qzone | 7.8% |
| Mail.ru | 3.7% |
| Avito | 2.9% |
| Yandex | 2.8% |
| Facebook | 1.6% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 1.6% of live proxies get through
- **Yandex** — 2.8% of live proxies get through
- **Avito** — 2.9% of live proxies get through
- **Mail.ru** — 3.7% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 7.0% | 7.0% | 4.7% | 22.2% | 17.8% | 25.5% |
| residential | 27.8% | 23.8% | 23.4% | 25.2% | 24.9% | 26.5% |
| mobile | 82.1% | 78.6% | 67.9% | 82.1% | 78.6% | 64.3% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 13.5% | 7.1% | 19.9% | 16.0% |
| Australia (AU) | 2.2% | 2.8% | 20.3% | 22.5% |
| Canada (CA) | 4.3% | 2.3% | 30.4% | 19.0% |
| Indonesia (ID) | 27.8% | 30.5% | 39.1% | 33.4% |
| India (IN) | 13.2% | 9.6% | 18.5% | 15.7% |
| Japan (JP) | 5.7% | 3.8% | 26.5% | 25.8% |
| Spain (ES) | 4.3% | 3.1% | 19.6% | 13.7% |
| Mexico (MX) | 8.7% | 7.1% | 21.4% | 18.3% |
| Brazil (BR) | 14.6% | 9.3% | 20.3% | 18.3% |
| Germany (DE) | 7.6% | 4.7% | 19.0% | 15.6% |
| Israel (IL) | 2.4% | 2.9% | 23.4% | 16.3% |
| Singapore (SG) | 12.7% | 8.3% | 24.9% | 19.3% |
| South Korea (KR) | 2.1% | 2.1% | 30.3% | 18.6% |
| South Africa (ZA) | 9.3% | 5.0% | 23.6% | 19.3% |
| Türkiye (TR) | 8.6% | 5.0% | 5.0% | 3.6% |
| Hong Kong (HK) | 10.1% | 4.3% | 22.5% | 18.8% |
| United Kingdom (GB) | 6.9% | 4.0% | 12.9% | 13.9% |
| Russia (RU) | 28.4% | 2.7% | 20.3% | 5.4% |
| Malaysia (MY) | 4.1% | 1.4% | 16.4% | 12.3% |
| Sweden (SE) | 10.0% | 8.6% | 18.6% | 20.0% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 486 daily snapshots since 2025-04-09 |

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
