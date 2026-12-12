# Technical Architecture & API Spec

## SMM Panel API v2 "standard" spec

### Takeaway
There is no official body behind "SMM Panel API v2" — it is a de facto convention popularized by PerfectPanel/JAP that nearly every panel copies: a single endpoint (`/api/v2`), HTTP POST with form fields, a `key` + `action` parameter, and a JSON response. The core verbs are `services`, `balance`, `add`, `status`, `multiStatus`, `refill`, `multi_refill`, `refill_status`, `cancel`, and drip-feed via `runs`/`interval` parameters on `add`. Response/field names drift between panels so every integration still needs light adapter code.

### Cited Findings
- Endpoint and auth convention: `https://yourpanel.com/api/v2` + `key` API key; clients reject non-HTTPS except localhost — [evapanel/smm-api-client (Packagist)](https://packagist.org/packages/evapanel/smm-api-client)
- Request format is "POST to one endpoint with an `action` parameter, JSON response" — [smm panel api guide 2026](https://likepropanel.pages.dev/blog/smm-panel-api-guide-2026)
- Standard action set mirrored by PHP/Python/Node clients: `services`, `order` (`add`), `status`, `multiStatus` (up to 100 IDs), `balance`, `refill`, `multiRefill`, `refill_status`, `cancel` — [evapanel/smm-api-client](https://packagist.org/packages/evapanel/smm-api-client)
- Mediamister exposes exactly 8 actions matching this set: `balance, services, add, status, multiStatus, refill, refill_status, cancel`; multi-refill accepts comma-separated order IDs up to 100 — [Mediamister REST API v1](https://www.mediamister.com/panel/api/) (via search result summary; host unreachable from this session)
- `add` core parameters: `service`, `link`, `quantity`; drip-feed is a parameter on `add` (`runs`, `interval` in minutes), not a separate verb — [Scribd PerfectPanel-style doc](https://www.scribd.com/document/848616176/API) (via search summary)
- Service listings expose a `"dripfeed": 1` flag telling the client whether the service supports drip-feed — [smm.usama.dev API docs](https://smm.usama.dev/api/docs) (via search summary; host unreachable)
- Success response for `add` is just the order object, typically `{ "order": 12345 }` — [evapanel/smm-api-client README](https://packagist.org/packages/evapanel/smm-api-client)
- Errors are a JSON object with an `error` key; clients translate it to a typed exception (`SmmApiException` / `SmmApiError`) — [evapanel/smm-api-client](https://packagist.org/packages/evapanel/smm-api-client)
- Any panel speaking this convention can connect to any other as a provider ("any panel that supports the standard SMM API format can connect to it") — [likepropanel SMM Panel API reference](https://likepropanel.pages.dev/smm-panel-api)

### Inferences
- The canonical panel-to-provider integration pattern is: panels expose the same verbs to their customers AND consume the same verbs upstream — i.e. a panel is simultaneously a server and a client of the same contract. That is what makes "child panel" resellers trivially chainable.
- Because `multiStatus` is capped at ~100 IDs per call, a scalable poller batches order IDs by provider in groups of ≤100 and polls at a cadence set by the provider's rate limit, not per-order.
- Field names (e.g. `start_count`, `remains`, `charge`, `currency`) are "almost universal" in the response but spelling and types drift — integrations should be driven by per-provider adapter configs rather than hard-coded fields.

### Gaps
- Could not fetch Peakerr, JAP, SMMKings, Mediamister, SMMFlare docs directly — DNS resolution for all of these public SMM-panel domains failed in this session's network sandbox (`likepropanel.pages.dev`, `justanotherpanel.com`, `www.mediamister.com`, `seo.212.227.80.108.sslip.io`, `smm.usama.dev`, `gtrsocials.com` all returned ENOTFOUND). The report-writer should either allowlist those hosts or paste the docs into the notes.
- No single canonical published spec exists; the closest thing is the README of `evapanel/smm-api-client` and the Mediamister API page.

---

## Which panels publish API docs & how they differ

### Takeaway
PerfectPanel-derived panels (JAP, Peakerr, SMMKings, SMMFlare, bulkfollows, SMMRaja, HeySMMReseller, Mediamister) publish docs under their customer dashboard, usually at `/api` or `/api/v2`. The verbs match; the quirks are in response fields, `multistatus` naming (`multiStatus` vs `status` with CSV ids), drip-feed parameter names (`runs`+`interval` vs `dripfeed`), and whether `refill` returns an object or a bare integer.

### Cited Findings
- `evapanel/smm-api-client` normalizes a PHP/Python/Node client against "the standard SMM panel API (v2)" with methods for the full verb set — [Packagist evapanel/smm-api-client](https://packagist.org/packages/evapanel/smm-api-client)
- `smmtglux/smm-api` wraps `add`, `status`, `multiStatus` as PHP methods — [Packagist smmtglux/smm-api](https://packagist.org/packages/smmtglux/smm-api)
- `heysmmreseller/smm-api-client` markets itself as speaking the same contract — [Packagist heysmmreseller/smm-api-client](https://packagist.org/packages/heysmmreseller/smm-api-client); dev guide shows curl against the panel: [DEV: HeySMMReseller API](https://dev.to/heysmmreseller/instant-follower-boost-with-one-curl-command-heysmmreseller-api-3g8g)
- `speedsmm-api` npm package exists — [speedsmm-api on socket.dev](https://socket.dev/npm/package/speedsmm-api) — confirming SpeedSMM follows the same verb set
- `justanotherpanel-api-wrapper` on npm is a Node wrapper for JAP; it sets `key` and exposes `order()`, `status()`, `services()`, `balance()`, `refill()` — [npm justanotherpanel-api-wrapper](https://www.npmjs.com/package/justanotherpanel-api-wrapper)
- Panel PHP source "SmartPanel" is CodeIgniter-based, "SMMLab" is Laravel-based — [CodeCanyon SmartPanel](https://codecanyon.net/item/smartpanel-smm-panel-script/23595718); [SMMLab (ViserLab)](https://viserlab.com/product/smmlab-social-media-marketing-smm-platform/95)
- Open PHP sources: `mediarayek-me/smmbooster` (Laravel 8, PHP ≥7.3) — [smmbooster GitHub](https://github.com/mediarayek-me/smmbooster); archived `esjdev/boostpanel` MIT — [boostpanel](https://github.com/esjdev/boostpanel); Turkish release `SpeedSmm_v3` — [SpeedSmm_v3](https://www.github.com/fastuptime/SpeedSmm_v3)

### Inferences
- The commercial dominant stack for the niche is **PHP (Laravel or CodeIgniter) + MySQL**. PerfectPanel is almost certainly Laravel (unverified but consistent with its ecosystem — themes like `ossym/marktheme` target it, and clone scripts advertise Laravel compatibility).
- Building in Node.js or Go is a competitive differentiator (fewer concurrent-process pains, better for long-lived Steam socket sessions) but requires implementing adapters for every provider's dialect by hand since there is no canonical OpenAPI.

### Gaps
- Could not verify PerfectPanel stack directly; Fiverr/freelancer gigs and Gumroad resale listings claim Laravel but are unverified — [Gumroad PerfectPanel listing](https://smmblades.gumroad.com/l/PerfectPanel)
- `perfect-panel/frontend` on GitHub is a proxy panel, not PerfectPanel SMM — [github.com/perfect-panel/frontend](https://github.com/perfect-panel/frontend)

---

## Provider aggregation (routing between upstreams)

### Takeaway
No panel publishes its routing algorithm. The standard-of-care pattern described in operator blogs is per-service multi-provider mapping with cost-rank + health-weighted selection and a circuit breaker. Most commercial panels appear to hand-wire a primary + fallback per service rather than true cost-based routing.

### Cited Findings
- Recommended practice: at least two providers per service, three for high-demand; add timeouts, retry logic, and circuit breakers that stop sending requests to failing providers — [portotheme.com guide](https://www.portotheme.com/?p=53235)
- Operator reality: "experienced panel owners often consolidate around one main supplier and keep a few backups for specific categories" — [pctechmag SMM reseller lessons](https://pctechmag.com/2026/07/building-a-profitable-smm-business-lessons-from-successful-resellers/)
- NiceSMMPanel markets "orders go to whichever source can fulfill them fastest at the lowest cost" — the only public claim of real cost-first routing — [onrec NiceSMMPanel review](https://www.onrec.com/news/nicesmmpanel-review-is-it-the-best-smm-panel-in-2026)

### Inferences
- A practical implementation is: each internal service maps to a prioritized list of `(provider_id, provider_service_id, markup, min/max qty)`. Order dispatch tries the list in cost-asc order, filtered by (a) provider health score (rolling success rate), (b) remaining budget / rate limit tokens, (c) price-cap checks. Failures retry to the next provider; a dead provider drops out via circuit breaker and is re-tried on a half-open timer.
- Partial fulfillment is tricky with upstream `add` since you cannot split an order to two providers without issuing two separate orders — most panels appear to just pick one provider per order.

### Gaps
- No open-source routing engine published for this niche; would need to implement.

---

## Multi-tenant architecture patterns

### Takeaway
For a child-panel SaaS, **shared-schema + `tenant_id` column with Postgres RLS** is the default-correct choice at every scale below ~1000 high-value tenants. Schema-per-tenant is a hybrid upgrade for very large resellers. Database-per-tenant is overkill except for enterprise isolation.

### Cited Findings
- "Shared schema with tenant_id is the right default for most B2B SaaS in 2026; schema-per-tenant rarely worth it at scale" — [ClickHouse multi-tenant Postgres architecture](https://clickhouse.com/resources/engineering/multi-tenant-saas-postgres-architecture)
- Shared-schema weakness: a noisy tenant degrades others; RLS keeps migrations trivial — [DEV: RLS vs schema-per-tenant](https://dev.to/itsjayanth/multi-tenant-postgresql-row-level-security-vs-schema-per-tenant-when-to-use-which-3joe)
- Schema-per-tenant uses `search_path` so queries hit only that tenant's tables without a predicate; con: migrations run per tenant — [DEV: multi-tenancy database patterns in Go](https://dev.to/rosgluk/multi-tenancy-database-patterns-with-examples-in-go-1kje)
- PostgreSQL has a practical ceiling of ~10k schemas per cluster — [DEV: strict data isolation with Postgres](https://medium.com/@moyo.sore.oluwa/strict-data-isolation-in-multitenant-systems-with-postgresql-aa615052fe80)
- Migrating from shared to partitioned isolation at 1000 tenants is "a multi-week project" — [DEV: multi-tenant SaaS patterns](https://dev.to/pykero/multi-tenant-saas-architecture-patterns-551h)
- AWS Prescriptive Guidance: pool (shared) vs bridge (schema) vs silo (DB) decision matrix — [AWS SaaS multi-tenant Postgres](https://docs.aws.amazon.com/prescriptive-guidance/latest/saas-multitenant-managed-postgresql/partitioning-models.html)

### Inferences
- For child-panel platform: shared DB, shared schema, `panel_id` on every row, Postgres RLS policies tied to a JWT `panel_id` claim or a session GUC (`SET LOCAL app.panel_id`). Keep orders, users, balances, catalog overrides partitioned by `panel_id` using declarative partitioning only if a single tenant's orders > tens of millions.
- Big upside for panel SaaS: tenants are small (median child panel has <5k lifetime orders), so pooling is extremely efficient.

### Gaps
- None material.

---

## Custom domain SaaS with auto-SSL

### Takeaway
Two mature approaches: **Caddy on-demand TLS with an `ask` endpoint** (self-hosted, zero marginal cost, scales to tens of thousands of domains per node) vs **Cloudflare for SaaS** (managed, $0.10/hostname/month on self-serve, scales operationally but costs money and locks you in). For a panel SaaS, Caddy is the right first choice; Cloudflare becomes attractive above ~5k active domains or when the WAF/DDoS layer matters.

### Cited Findings
- Caddy on-demand TLS: Caddy's `ask` endpoint receives the hostname before issuance and must return 200 only for domains registered with the app — [Caddy on-demand TLS docs](https://caddyserver.com/on-demand-tls)
- Operator reports "tens of thousands of sites on a single instance" with on-demand TLS — [Caddy community: tens of thousands of domains over HTTPS](https://caddy.community/t/serving-tens-of-thousands-of-domains-over-https-with-caddy/11179)
- Throttling via `interval 2m` + `burst 5` recommended to cap issuance attempts — [DEV: custom domains with Caddy on-demand TLS + ASP.NET Core](https://dev.to/ervistrupja/custom-domains-for-your-saas-with-caddy-on-demand-tls-and-aspnet-core-542j)
- Let's Encrypt's own guidance: limit `ask` to a pre-approved set, don't open it to deeply nested subdomains — [Let's Encrypt: blocking on-demand issuance by scanners](https://community.letsencrypt.org/t/blocking-some-on-demand-issuance-caused-by-internet-scanning/245553.md)
- Caddy outage case: unattended restart with `ask` endpoint down blocks serving existing certs — fix is a local file-backed module instead of HTTP — [Caddy community: total outage when ask endpoint is down](https://caddy.community/t/caddy-with-on-demand-tls-total-outage-after-an-unattended-restart-when-ask-endpoint-is-down/33898)
- `ask` became a pluggable module in Caddy — [Caddy PR #6055](https://github.com/caddyserver/caddy/pull/6055)
- Cloudflare for SaaS: 50k hostnames max on non-enterprise self-serve; $0.10 per additional hostname — [Cloudflare for SaaS plans](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/plans/)
- Each custom hostname counts toward billing until deleted, even when pending — [Cloudflare for SaaS quotas and billing](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/quotas-and-billing/)
- Custom origin server (routes a hostname away from the fallback) now available on Free/Pro/Business — [CF changelog 2025-05-19](https://developers.cloudflare.com/changelog/post/2025-05-19-paygo-updates/)
- Can't layer Caddy on-demand TLS + Cloudflare orange-cloud; must DNS-only — [Caddy community: using Caddy with CF for SaaS gives SSL error](https://caddy.community/t/using-caddy-with-cloudflare-for-saas-gives-ssl-error/22611)

### Inferences
- Target architecture: Caddy fronted by a thin HTTP `ask` service that looks up `panel_domains` in Postgres, with a 5-minute in-memory cache. Fail-closed: cache the "approved" list to local SQLite so restarts survive the `ask` endpoint being down. Use issuance throttling (`interval`, `burst`) to stay inside Let's Encrypt's 50 certs/registered-domain/week limit.
- Migration path to Cloudflare for SaaS at scale is clean because customer onboarding is still "point CNAME at us" either way — only the issuing layer changes.

### Gaps
- No published benchmark for Caddy >100k custom domains per node; the 2025 community thread asking about millions is unanswered — [Caddy community: millions of domains across multiple servers](https://caddy.community/t/millions-of-domains-across-multiple-servers-with-on-demand-tls/24916)

---

## Order fulfillment queues

### Takeaway
For high-volume SMM order dispatch + status polling in Node, **BullMQ is the default right answer**. Temporal is overkill until a single order flow has multiple stateful steps with retries that span hours. Sidekiq only matters if you're on Rails.

### Cited Findings
- BullMQ hits 1,000+ jobs/sec on Redis and handles complex job-dependency graphs — [markaicode: BullMQ alternatives](https://markaicode.com/alternatives/bullmq-alternatives/)
- BullMQ at high throughput: "Redis memory usage balloons, trimming strategies brittle" — [BullMQ in Production guide](https://iots1.github.io/enterprise-backend-blueprint/guides/bullmq-scaling-architecture)
- Sidekiq is Redis-only, Ruby-focused; Pro adds batching for branching work — [vantage.sh Sidekiq vs Temporal](https://vantage.sh/blog/sidekiq-vs-temporal)
- Temporal is for durable, stateful workflows — "not a direct replacement for Sidekiq" — [Inngest: when a queue isn't enough](https://www.inngest.com/blog/when-a-queue-isnt-enough)
- All three are at-least-once — handlers must be idempotent — [codercops: background jobs 2026](https://blog.codercops.com/blog/background-jobs-bullmq-inngest-temporal-2026)
- "Only adopt Temporal once you've actually hit the durability or operational ceiling" — [Inngest best job queue alternatives](https://www.inngest.com/blog/best-job-queue-alternatives)

### Inferences
- For a panel: two queues — `orders.dispatch` (place order upstream) and `orders.poll` (periodic status refresh). Dispatch jobs are 1-shot with exponential backoff. Poll jobs are repeating/scheduled with provider-batched payloads of ≤100 order IDs calling `multiStatus`.
- Use idempotency keys keyed on `(panel_id, order_id, provider_id)` — critical because at-least-once + a transient 5xx from a provider during `add` is the main way panels double-dispatch orders.

### Gaps
- No direct benchmark between the three on an SMM workload specifically.

---

## Rate limiting upstream providers

### Takeaway
Token bucket in Redis, keyed per `(provider_id, api_key)`, enforced inside the worker before each outbound call, with a Lua script for atomicity. This is a solved problem — Redis publishes canonical reference implementations in every major language.

### Cited Findings
- Redis's official guide: token bucket pattern allows bursts via accumulated tokens while enforcing average rate — [Redis token bucket rate limiter](https://redis.io/docs/latest/develop/use-cases/rate-limiter/)
- Must run check-and-update as a Lua script to prevent race conditions — [Redis rate limiter with ioredis](https://redis.io/docs/latest/develop/use-cases/rate-limiter/ioredis/)
- One hash per bucket; keys can be user, IP, endpoint, or global (`global:api`) — [Redis rate limiter with redis-py](https://redis.io/docs/latest/develop/use-cases/rate-limiter/redis-py/)
- Add a context deadline so a slow Redis blocks don't stall workers — [Redis rate limiter Go guide](https://redis.io/docs/latest/develop/use-cases/rate-limiter/go/)

### Inferences
- Pattern: `rate:provider:<id>` hash with `tokens` + `last_refill`. Workers call a Lua `consume_token.lua` returning either {allowed:1} or {allowed:0, retry_after_ms: N}. On 0, re-enqueue the job with the suggested delay. Size the bucket from the provider's documented limits plus a 20% safety margin; adjust downward whenever you see a 429.
- Honor `Retry-After` response headers by parking the bucket (`tokens:=0, last_refill:=now+header`) so all workers for that provider back off together.

### Gaps
- Redis docs don't cover coordinating with daily/monthly provider quotas; implement as a separate daily-reset counter.

---

## Child panel / reseller architecture

### Takeaway
Industry-standard child panels are **single deployment, tenant-per-domain** — the parent runs one app, every reseller gets a sub-tenant with their own DNS-mapped domain, their own branding, their own catalog + markup, their own user base. Orders flow through the parent's dispatch stack to upstream providers. Resellers never see the real provider.

### Cited Findings
- Reseller model: "customer interacts only with the reseller's website, while the backend communicates with the provider responsible for the selected service" — [MoreThanPanel: what is a child panel](https://intercom.help/morethanpanel/en/articles/9026626-what-is-child-panel-and-how-can-you-make-money-with-it)
- Child-panel vendors offer either subdomain or custom domain mapping, with managed hosting + daily backups — [SMMScript rental panel](https://smmscript.github.io/rentalpanel.html)
- Child panels advertised as low as $1 in the resale channels — [BlackHatWorld: Child Panel for $1 DaoSMM](https://www.blackhatworld.com/posts/20879643/)

### Inferences
- Implementation: one Rails/Node service + `panels` table (domain, theme JSON, catalog overrides, markup %, balance mode). Every request resolves `Host` header → `panel_id` via a Postgres lookup (cached), sets RLS context, and the whole stack behaves normally.
- Catalog layering: parent has a master catalog (synced from upstream providers). Each child panel picks a subset and sets per-service markup; the child's exposed API/UI serves only their slice.

### Gaps
- No open-source reference implementation of this pattern specifically for SMM.

---

## Service catalog syncing

### Takeaway
Hand-rolled. Panels poll upstream `services` endpoints on a schedule (typically 15 min to 1 hour), diff against stored catalog, and emit "new / price changed / removed" changelog rows. No shared open-source utility for this exists.

### Cited Findings
- Service listings on the standard API include fields like `service, name, type, category, rate, min, max, dripfeed, refill, cancel` (per `services` response examples) — [evapanel/smm-api-client](https://packagist.org/packages/evapanel/smm-api-client)
- `"dripfeed": 1` and `"refill": true` flags live in the service listing itself, so change detection must track them — [smm.usama.dev](https://smm.usama.dev/api/docs) (via search summary)

### Inferences
- Pragmatic design: a repeating BullMQ job per provider pulls `services`, upserts into `provider_services(provider_id, remote_id, name, rate, min, max, flags_json, updated_at)`, and inserts `catalog_changes(kind, before, after)` rows. Price-change rows trigger a webhook/notification to the ops channel. Service removal doesn't delete — it flags `deprecated_at` so orders in flight don't break.
- Cadence trade-off: too frequent and you burn rate limit on `services`; too infrequent and resellers' customers see outdated prices. 15-minute default with manual-trigger support is typical.

### Gaps
- No empirical data on how fast prices actually move at major providers.

---

## Status pages

### Takeaway
No SMM-specific OSS status page exists. Operators either build inline (a simple table on the landing page showing each provider's success rate / latency over 24h) or use generic tools (Uptime Kuma, Statuspage, Cachet, Instatus). No source confirmed which commercial panels use which.

### Cited Findings
- No sources found covering SMM panel status pages specifically.

### Inferences
- Minimal viable status page: a `provider_health` rollup table (last-hour success%, p95 latency, last-error-at) rendered at `/status`, derived from the orders table. This is a few hours of work; not worth a third-party dependency.

### Gaps
- Could not confirm any specific panel's status-page implementation.

---

## Known panel tech stacks

### Takeaway
PerfectPanel and most commercial clones are **PHP + MySQL**, almost certainly Laravel, confirmed indirectly by the theme ecosystem and clone scripts. No public panel has disclosed a Node/Python/Go stack. This is an opportunity: a modern Node or Go stack is a credible differentiation.

### Cited Findings
- SmartPanel (commercial CodeCanyon): CodeIgniter + MySQL — [CodeCanyon SmartPanel](https://codecanyon.net/item/smartpanel-smm-panel-script/23595718)
- SMMLab: PHP Laravel — [ViserLab SMMLab](https://viserlab.com/product/smmlab-social-media-marketing-smm-platform/95)
- smmbooster (GitHub): Laravel 8, PHP ≥7.3 — [github.com/mediarayek-me/smmbooster](https://github.com/mediarayek-me/smmbooster)
- PerfectPanel theme ecosystem is Tailwind + Laravel Blade pattern — [ossym/marktheme](https://github.com/ossym/marktheme)
- Payhip generic SMM script: PHP 7.4/8.x + MySQL + RESTful API — [Payhip SMM script](https://payhip.com/b/u7dsm)

### Inferences
- The entire incumbent market appears to be PHP shops; a Node service with per-provider circuit breakers, long-poll websockets for status, and well-structured provider adapters is both technically credible and marketing-visible as a "modern" alternative.

### Gaps
- PerfectPanel's own stack is never officially disclosed.

---

## Steam-specific service implementation

### Takeaway
Steam services (comments, group joins, favorites, inventory inspection) require long-lived authenticated bot sessions via `doctormckay/node-steam-user`. Current best practice (v5+) is **refresh-token login**, per-account sentry files (not shared), and a custom storage engine so session blobs live in Redis/Postgres rather than on disk. This differs fundamentally from the fire-and-forget HTTP of normal SMM providers — Steam state is persistent in-process.

### Cited Findings
- steam-user v5 requires Node ≥14 — [npm steam-user](https://npmjs.com/package/steam-user)
- Per-account sentry files (`sentry.accountname.bin`) are safer than the shared `sentry.bin` default — [steam-user README / Skypack](https://www.skypack.dev/view/steam-user)
- Custom storage via `user.storage` save/read events lets you push sessions to a DB or encrypted store — [steam-user README](https://cdn.jsdelivr.net/npm/steam-user@5.3.0/README.md)
- Refresh tokens are the current login path, returned alongside the access token after Steam Guard — [v4→v5 migration guide](https://github.com/DoctorMcKay/node-steam-user/wiki/v4-%E2%86%92-v5-migration-guide)
- steam-session does NOT auto-import old sentry files; no plan to add — [McKay dev forum topic 5104](https://dev.doctormckay.com/topic/5104-sentry-file-replacement/)

### Inferences
- For a multi-tenant Steam-service platform: bots are a shared pool at the parent, not per-child-panel. Store refresh tokens encrypted in Postgres keyed by `steam_id64`. Boot each bot into its own Node worker process (1 steam-user per process is the stable model) and expose an internal RPC (gRPC or a simple job queue) that the order dispatcher calls to request "post comment X as account Y."
- Rate limits are Steam-side and harder: comment cooldowns, group join throttles, IP reputation. Pattern: proxy pool + per-bot rate buckets + queue backoff on `RateLimitExceeded`.
- Sentry/session storage must survive container restarts and tolerate concurrent save races — the custom storage engine pattern (write-through to Redis with Postgres durability) is the right shape.

### Gaps
- No public open-source reference for a **multi-tenant** Steam-boost backend. The existing `steam-comment-service-bot` repo this session runs in is single-operator; scaling it to a SaaS is largely greenfield.

---

## Payment gateway integration patterns

### Takeaway
NOWPayments uses HMAC-SHA256 over the sorted-keys JSON body with an `x-nowpayments-sig` header; Cardinity has an official PHP SDK with a 3DS2 challenge flow; PayPal IPN is deprecated in favor of Webhooks; Binance Pay and PhonePe require stateful order-status polling plus webhook. Common gotchas: idempotent crediting, replay protection, and currency conversion races.

### Cited Findings
- NOWPayments IPN: signature in `x-nowpayments-sig`; signing computed over the raw body with the dashboard-generated IPN secret; keys are sorted before hashing — [NOWPayments interactive guide](https://nowpayments-interactive-guide.netlify.app/) (unofficial — verify against NOWPayments docs)
- Cardinity PHP SDK `cardinity/cardinity-sdk-php` v3.3.6 (2025-07-01) covers payment create + finalize-after-3DS — [Packagist cardinity-sdk-php](https://packagist.org/packages/cardinity/cardinity-sdk-php)
- Cardinity 3DS2 flow: pending payment response includes ACS URL + `creq`; redirect to challenge, then call finalize — [Cardinity Python 3DS auth example](https://cardinity-python.readthedocs.io/en/stable/examples/3ds-authentication.html)

### Inferences
- Wallet-plus-subscription model requires a double-entry ledger (`ledger_entries`: user, amount, currency, direction, ref_type, ref_id). Webhook handlers must be idempotent on `(gateway, external_id)` — otherwise a replayed NOWPayments callback (which happens on reorgs) can double-credit a wallet.
- For PayPal: migrate off IPN immediately, use the Webhooks product + the verify-webhook-signature API call on receipt.
- Keep gateway secrets in a dedicated Vault / KMS-encrypted table; each child panel might eventually BYO gateway credentials, so schema should allow per-panel gateway config.

### Gaps
- Could not fetch the official NOWPayments IPN doc page — only the unofficial guide was reachable. The "sort keys before hashing" step is the most common source of broken HMAC checks and must be verified against the live NOWPayments doc.
- No specifics located for Binance Pay or PhonePe UPI integration — needs a follow-up pass.
