# BookMyMovie wiki

BookMyMovie is an open-source cinema ticketing platform for Pakistan, built with **Laravel 12, React 19, Inertia 2, TypeScript and Tailwind CSS 4**. Visitors browse films, watch trailers, pick seats on a live seat map (or from inside a 3D model of the hall), add snacks and get a signed QR e-ticket that works offline and goes into Apple or Google Wallet.

> **Status:** complete as a portfolio project. Latest release: [v1.0.2](https://github.com/ahmershahdev/bookmymovie/releases/tag/v1.0.2). It isn't hosted; clone it and run it locally.

## Start here

| Page | What it covers |
| --- | --- |
| [Getting started](Getting-Started) | Requirements, install, seed data, queue worker and scheduler |
| [Docker](Docker) | Production-style stack with MySQL, Redis, a queue worker and the scheduler |
| [Configuration](Configuration) | Every optional `.env` feature: payments, wallets, reCAPTCHA, web push, social sign-in |
| [Architecture](Architecture) | How the browser, Laravel, MySQL, the cache and the queue fit together |
| [Booking and locking](Booking-and-Locking) | Seat holds, checkout, status transitions and why a seat can't be sold twice |
| [Caching and performance](Caching-and-Performance) | The five cache layers, image and trailer delivery, code splitting |
| [SEO](SEO) | Title and description limits, JSON-LD, sitemap, robots.txt and llms.txt |
| [Testing](Testing) | Test suite, the 15-user load test, the admin sweep and the security probe |
| [Security](Security) | Headers, rate limits, bans, captchas, 2FA, signed QR codes |
| [Box office guide](Box-Office-Guide) | The admin area: roles, analytics, refunds, ticket check, audit log |
| [Film media](Film-Media) | Adding posters, backdrops and trailers for a film |
| [FAQ](FAQ) | Common questions about running and changing the project |
| [Write-ups](Write-ups) | Project page, case study and security write-up |

## Read more

- [BookMyMovie project page](https://ahmershah.dev/projects/bookmymovie)
- [Case study: building a cinema ticketing platform](https://ahmershah.dev/blogs/bookmymovie-case-study-cinema-ticketing-platform)
- [One seat, two buyers: race conditions, IDOR and keys in BookMyMovie](https://ahmershah.dev/blogs/one-seat-two-buyers-race-conditions-idor-and-keys-in-bookmymovie)
- [README with the full data model (ERD)](https://github.com/ahmershahdev/bookmymovie#readme)

Built by [Syed Ahmer Shah](https://ahmershah.dev/). MIT licence.
