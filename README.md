# Juan Camilo Arcila

**Senior WordPress, PHP 8 & Web Performance Engineer | Technical SEO (AEO/GEO), Cloud VPS & AI Automation**

Bogota, Colombia (UTC-5, full US Eastern overlap) | [studiodigital.co](https://studiodigital.co) | [linkedin.com/in/juankarcila](https://www.linkedin.com/in/juankarcila)

> Sanitized open-source extractions from 10+ years of private production engineering across enterprise, LMS, and agency environments.

---

## Audited Production Impact (10+ Years)

| Metric | Production Benchmark | Engineering Scope |
| :--- | :--- | :--- |
| **TTFB (Cache HIT)** | **`< 50 ms`** | Custom `advanced-cache.php` drop-in with GZIP and marketing query normalization (0 SQL queries) |
| **Mobile Core Web Vitals** | **`95+` PageSpeed / `< 1.2 s` LCP** | Bespoke PHP 8.2+ & JIT CSS architectures replacing heavy page builders |
| **Live Environments** | **`40+` Production Sites** | Corporate, healthcare, hospitality, LMS, and WooCommerce platforms |
| **LMS Concurrency** | **`1,200+` Concurrent Students** | Multi-site WordPress & Tutor LMS ecosystem sustained at `99.5%+` uptime |
| **Data Migrations** | **`11,000+` Records Migrated** | Memory-safe streaming XML/SAX parsers and WP-CLI pipelines into indexed MySQL schemas |
| **Media Pipelines** | **`28+ TB` Automated Sync** | Multi-cloud Python 3, Rclone, and Vimeo API cataloging with retry and quota controls |

---

## Featured Engineering Portfolio (6 Verified Repositories)

| Repository | Stack | Focus | CI Status |
| :--- | :--- | :--- | :---: |
| [wp-edge-static-cache](https://github.com/juankarcila/wp-edge-static-cache) | PHP 8.2+, PSR-4, WP-CLI, PHPUnit | Sub-50 ms `advanced-cache.php` drop-in, UTM/`gclid`/`fbclid` normalization, N-language isolation, WooCommerce bypass, atomic GZIP writes, security headers, sitemap pre-warmer | [![CI](https://github.com/juankarcila/wp-edge-static-cache/actions/workflows/ci.yml/badge.svg)](https://github.com/juankarcila/wp-edge-static-cache/actions/workflows/ci.yml) |
| [wp-forms-ia-psr4](https://github.com/juankarcila/wp-forms-ia-psr4) | PHP 8.2+, PSR-4, OpenSSL, PHPUnit | Frictionless zero-CAPTCHA anti-spam shield (HMAC time-trap, honeypot, rate limiter), AES-256-GCM secret encryption, SSRF-safe domain enrichment, async queues, AI lead scoring, SQL telemetry | [![CI](https://github.com/juankarcila/wp-forms-ia-psr4/actions/workflows/ci.yml/badge.svg)](https://github.com/juankarcila/wp-forms-ia-psr4/actions/workflows/ci.yml) |
| [wp-aeo-jsonld-toolkit](https://github.com/juankarcila/wp-aeo-jsonld-toolkit) | PHP 8.2+, Python 3.11, PHPUnit, pytest | Modular Entity JSON-LD `@graph`, dynamic `/llms.txt` & `/llms-full.txt`, AI crawler `robots.txt` rules, bidirectional `hreflang` (head & Rank Math XML sitemaps), plus deterministic WPO/AEO CLI auditor | [![CI](https://github.com/juankarcila/wp-aeo-jsonld-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/juankarcila/wp-aeo-jsonld-toolkit/actions/workflows/ci.yml) |
| [php-native-pdf14-compiler](https://github.com/juankarcila/php-native-pdf14-compiler) | PHP 8.2+, PSR-4, Binary I/O, PHPUnit | Zero-dependency raw `%PDF-1.4` binary compiler with auto-pagination, WinAnsiEncoding transliteration, Standard-14 fonts, FlateDecode compression, and byte-accurate `xref` tables | [![CI](https://github.com/juankarcila/php-native-pdf14-compiler/actions/workflows/ci.yml/badge.svg)](https://github.com/juankarcila/php-native-pdf14-compiler/actions/workflows/ci.yml) |
| [streaming-xml-lms-migrator](https://github.com/juankarcila/streaming-xml-lms-migrator) | PHP 8.2+, Python 3.11, WP-CLI, JWT, pytest | Constant-memory `XMLReader` & Python SAX streaming ETL migrator (`--dry-run`/`--apply`), HS256 REST JWT auth, and resilient chunked Rclone/Vimeo media archival pipeline | [![CI](https://github.com/juankarcila/streaming-xml-lms-migrator/actions/workflows/ci.yml/badge.svg)](https://github.com/juankarcila/streaming-xml-lms-migrator/actions/workflows/ci.yml) |
| [ga4-encrypted-telemetry-dashboard](https://github.com/juankarcila/ga4-encrypted-telemetry-dashboard) | TypeScript 5.7, Node 22+, `node:sqlite`, AES-256-GCM | Multi-tenant GA4 telemetry core with zero runtime npm deps: AES-256-GCM credential vault, RS256 Service Account JWT signing, SSRF guard, and automated bot/self-referral attribution diagnostics | [![CI](https://github.com/juankarcila/ga4-encrypted-telemetry-dashboard/actions/workflows/ci.yml/badge.svg)](https://github.com/juankarcila/ga4-encrypted-telemetry-dashboard/actions/workflows/ci.yml) |

---

## Core Technical Architecture

- **WordPress & PHP 8.2+ Backend:** Strict OOP/PSR-4 plugins, Composer, PHPUnit, WordPress Core hooks, Custom Post Types, REST API (`/wp-json/`), JWT, WP-Cron, WP-CLI, WooCommerce transactional optimization, MySQL/MariaDB indexing (`utf8mb4`).
- **Web Performance (WPO) & Front-End:** Drop-in static disk caching (`advanced-cache.php`), Core Web Vitals engineering (`LCP`, `INP`, `CLS`), semantic HTML5, modern CSS / Tailwind JIT (`< 25 KB`), TypeScript / Vanilla ES6+, WCAG AA accessibility.
- **Technical SEO, Analytics & AEO/GEO:** Rank Math Pro & MCP automation, Entity JSON-LD knowledge graphs linked to Wikidata, `/llms.txt`, `hreflang` XML sitemaps, GA4 Data API, GTM Server-Side, Meta CAPI.
- **Infrastructure, Security & Automation:** Hardened Linux VPS (Nginx FastCGI, PHP-FPM, Redis, Cloudflare WAF, Fail2Ban, HSTS/CSP), AES-256-GCM credential vaults, Python 3 ETL/auditing pipelines, LLM API & MCP workflow engineering.

---

## Live Production Benchmark

- **WPO & AEO Reference Deployment:** [studiodigital.co](https://studiodigital.co) — bespoke PHP 8 architecture, sub-50 ms static page caching, Entity JSON-LD graph, `/llms.txt`, and WCAG AA compliance.
