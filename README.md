# Proxy Access Index

What share of a live, continuously-rechecked proxy pool still gets through to each major website — measured every day, published as rates.

**Updated:** 2026-12-10 06:40 UTC · **History:** 471 daily snapshots since 2025-04-09

Most proxy lists tell you an IP is *alive*. That is the easy part. What decides whether a scrape or an automation run works is whether the IP is still *accepted* by the site you are targeting. This dataset publishes that second number, so you can size a job before paying for it.

## Pass rate by target site

| Target site | Share of live pool that gets through |
|---|---:|
| X (Twitter) | 21.7% |
| TikTok | 21.6% |
| Qzone | 18.5% |
| Google | 18.4% |
| LinkedIn | 16.0% |
| YouTube | 15.4% |
| OK.ru | 13.9% |
| Instagram | 12.6% |
| Telegram | 11.2% |
| Reddit | 9.3% |
| Mail.ru | 4.7% |
| Yandex | 3.7% |
| Avito | 2.9% |
| Facebook | 0.8% |
| VK | 0.0% |

## Hardest targets right now

These run the strictest proxy detection — datacenter IPs mostly bounce, so plan on residential or mobile:

- **VK** — 0.0% of live proxies get through
- **Facebook** — 0.8% of live proxies get through
- **Avito** — 2.9% of live proxies get through
- **Yandex** — 3.7% of live proxies get through
- **Mail.ru** — 4.7% of live proxies get through

## Datacenter vs residential vs mobile

The single biggest factor in whether a proxy survives a check is what kind of network it sits on:

| Network type | Google | YouTube | Instagram | TikTok | LinkedIn | X (Twitter) |
|---|---:|---:|---:|---:|---:|---:|
| hosting | 9.6% | 11.1% | 6.8% | 22.2% | 11.7% | 21.3% |
| residential | 32.5% | 21.2% | 20.8% | 19.8% | 22.1% | 21.2% |
| mobile | 26.9% | 61.5% | 61.5% | 57.7% | 53.8% | 65.4% |

All 15 targets: [`by-network-type.csv`](by-network-type.csv)

## By country

Pass rates differ by where the IP is. Countries are listed only where the sample is large enough for the rate to be meaningful:

| Country | Google | Instagram | TikTok | LinkedIn |
|---|---:|---:|---:|---:|
| United States (US) | 17.2% | 9.1% | 18.4% | 12.2% |
| Indonesia (ID) | 32.6% | 26.3% | 29.7% | 29.1% |
| Brazil (BR) | 35.0% | 13.7% | 26.5% | 16.2% |
| India (IN) | 30.4% | 19.6% | 21.4% | 18.8% |
| Singapore (SG) | 13.6% | 9.7% | 26.2% | 14.6% |
| Canada (CA) | 1.0% | 1.0% | 22.5% | 8.8% |
| Japan (JP) | 15.0% | 6.0% | 32.0% | 9.0% |
| Germany (DE) | 10.6% | 6.4% | 8.5% | 9.6% |
| Australia (AU) | 0.0% | 1.2% | 29.6% | 7.4% |
| United Kingdom (GB) | 8.8% | 5.9% | 22.1% | 11.8% |
| Hong Kong (HK) | 11.3% | 11.3% | 27.4% | 14.5% |
| Mexico (MX) | 6.5% | 6.5% | 17.7% | 16.1% |
| China (CN) | 0.0% | 0.0% | 0.0% | 11.7% |
| Spain (ES) | 3.5% | 1.8% | 24.6% | 10.5% |
| Russia (RU) | 31.5% | 3.7% | 13.0% | 3.7% |
| South Africa (ZA) | 7.5% | 0.0% | 22.6% | 7.5% |
| South Korea (KR) | 5.8% | 5.8% | 15.4% | 9.6% |
| Israel (IL) | 4.2% | 0.0% | 31.2% | 10.4% |
| The Netherlands (NL) | 23.4% | 19.1% | 19.1% | 19.1% |
| France (FR) | 18.4% | 18.4% | 15.8% | 15.8% |

All 15 targets × 40 countries: [`by-country.csv`](by-country.csv)

## Files

| File | Contents |
|---|---|
| [`latest.json`](latest.json) | today's pass rates, structured |
| [`site-access-latest.csv`](site-access-latest.csv) | pass rate per target site |
| [`by-country.csv`](by-country.csv) | pass rate per site, per country |
| [`by-network-type.csv`](by-network-type.csv) | residential vs mobile vs datacenter |
| [`history.csv`](history.csv) | 471 daily snapshots since 2025-04-09 |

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
