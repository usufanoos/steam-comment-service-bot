# PerfectPanel and the Competitive Landscape of Multi-Tenant SMM Panel Platforms

> **Research environment note:** Several primary-source domains (perfectpanel.com, scriptbooster.org, smmpanelscript.com, blackhatworld.com, trustpilot.com, t.me, smmhub.io) were blocked at the proxy during this research and could not be fetched directly. Findings below rely on indexed snippets of those pages and third-party references. Items flagged **[unverified]** could not be confirmed against a primary source; items flagged **[gap]** could not be found at all. The caller should treat specific dollar figures that are not explicitly cited as unverified.

## PerfectPanel: Pricing (L1 panel monthly, child panel fee, setup, add-ons, tier levels)

### Takeaway
No live pricing page for perfectpanel.com was retrievable in this session — the domain was unreachable through the research proxy and the search index does not expose its rate card. All concrete price points below for the hosted PerfectPanel SaaS are **unverified from primary sources**; the user's own figure (~$24/mo per child panel) is consistent with the "cheap sub-panel for customers" positioning described by third parties but could not be independently confirmed. Third-party PerfectPanel *scripts* (not the hosted SaaS) sell on marketplaces for roughly $29–$50 one-time.

### Cited Findings
- PerfectPanel's own official features page (indirectly reflected via search snippet) describes "cheap panels for customers who can use only your panel as a provider" — i.e. child panels are a packaged offering, not a bespoke one-off — [features page via indexed snippet](https://perfectpanel.com/features) (primary page could not be fetched in this session)
- One "Perfect Panel" script copy is sold on Gumroad at **$35 one-time** as a self-hosted SMM script — [smmblades.gumroad.com/l/PerfectPanel](https://smmblades.gumroad.com/l/PerfectPanel)
- Another "Perfect Panel" script copy is listed at **$35** on Selar with affiliate, coupons, child panel — [Selar listing](https://selar.com/228x6w6xi2); a second Selar listing at **$50** — [Selar listing 2](https://selar.com/8b8188z863)
- A Payhip "Perfect Panel" listing is priced at **₦45,000 NGN** (~$30 USD at Dec 2026 rates) — [payhip.com/b/u7dsm](https://payhip.com/b/u7dsm)
- One reseller script marketed as "Future SMM Panel V2" and branded as a PerfectPanel-clone is sold with affiliate + refill + child panel — [buysmmpanel.tech](https://buysmmpanel.tech/product/future-smm-panel-script-perfectpanel/)
- BuiltWith tracking shows PerfectPanel-branded distributions ("Redux Perfect Panel Script", "Neon Perfect Panel Script", "Xero Perfect Panel Script") first detected **April 2024** on smmscript.net — [builtwith.com/products/cheapestsmmscript.online](https://builtwith.com/products/cheapestsmmscript.online)
- One industry guide notes that "many panels keep child-panel pricing behind a login" and that on 17 Sep 2026 two panels' child-panel pages redirected to homepage, indicating gated pricing is an industry norm — [digitalagencynetwork.com](https://digitalagencynetwork.com/reselling-social-media-services-seven-checks-to-run-on-a-panel-before-your-clients-rely-on-it/)

### Inferences
- PerfectPanel hosted SaaS appears to use a tiered model (parent "L1" subscription + per-child-panel add-on) rather than a one-time license; the cheap-script copies on Gumroad/Selar are either pirated builds or legacy licensed resales, not reflective of the hosted platform.
- The ~$24/mo per child panel figure the founder cited is **plausible** against the "cheap panels for your customers" marketing framing but **unverified** — a single live visit to perfectpanel.com/pricing would settle this.
- The practice of gating child-panel pricing behind login is itself a competitive weakness to exploit (publish pricing openly).

### Gaps
- Could not confirm PerfectPanel L1 monthly fee (the user's hypothesis is in the hundreds/mo; no public dollar figure confirmed).
- Could not confirm setup/license fee, any per-order or per-transaction fee, and the exact tier ladder (e.g., L1 / L2 / enterprise). Needs direct fetch of perfectpanel.com/pricing.
- Add-ons (premium themes, extra provider integrations, custom domains at scale) — not documented in any source retrieved.

---

## PerfectPanel: Full Feature Set

### Takeaway
PerfectPanel is positioned as a mature, hosted panel platform with the full "panel-as-a-service" feature set operators expect: multi-provider API aggregation, child-panel storefronts, drip-feed and refill flows, affiliate program, user API v2 (industry de facto standard) and an Admin API v2 (in beta as of its most recent Telegram post). Weak-spots called out by third parties include affiliate functionality being "partial/no" in some comparison tables and the hosted model locking owners into the vendor's provider-integration queue.

### Cited Findings
- Feature list (from indexed snippet of perfectpanel.com/features): drip-feed orders, drip-feed management (change status, cancel+refund one/many/all drip-feeds in one op), affiliate system, child panel selling, User API, Admin API v2 **in beta** — [perfectpanel.com/features (indexed)](https://perfectpanel.com/features)
- Admin API v2 adds methods for manual order processing, refill, and cancellation, including a single-request status/start-count/remaining/cancel-reason update across many orders — [Telegram channel snippet](https://t.me/s/perfectpanel) (site blocked, retrieved via search index; date not captured)
- Telegram channel warns owners **not to share Admin API v2 keys with unfamiliar software or external developers** — suggests ecosystem concerns about third-party tooling/exfiltration — [Telegram channel snippet](https://t.me/s/perfectpanel)
- The User API is the de facto "PerfectPanel v2 API" that competing panels advertise compatibility with (standard actions: `services`, `add`, `status`, `balance`; drip-feed via `runs` and `interval` params) — [smmhub.io/api](https://smmhub.io/api), [ethicalsmm.com/smm-api](https://ethicalsmm.com/smm-api)
- Third-party reseller description: unlimited provider APIs (including custom), auto-import of services/prices/quantities, bulk-add with markup, auto-refill, refill/cancel buttons, subscriptions for auto likes/views, 2FA admin login, admin "login-as-user" impersonation, affiliate/referral — [scriptbooster.org (indexed)](https://scriptbooster.org/item/perfectpanel-a-smm-panel-script/)
- At least one comparison table marks PerfectPanel as "Partially" for Child Panel and "No" for Affiliate System in some tier — contradicts official page, likely refers to tier-locking — [scriptbooster.org blog (indexed)](https://scriptbooster.org/blog/top-5-smm-panel-scripts-for-social-media-marketing/)
- Themes: a reseller-compatible script claims "20+ premium pre-installed themes, one-click switching, responsive"; a freelance market for custom PerfectPanel themes exists on Fiverr — [Fiverr listing](https://fiverr.com/epycdev/design-and-develop-your-perfectpanel-website)

### Inferences
- PerfectPanel ships the standard panel feature matrix: catalog, categories, multi-provider aggregation, user panel + admin panel, child panels, API v2, drip-feed, mass orders, affiliate, 2FA, custom domain support.
- Known structural gaps a competitor could attack:
  - **Vendor-queued provider integrations**: per third parties, custom provider connections are handled by PerfectPanel's team on request, not self-serve, meaning new providers can take days.
  - **Affiliate/child-panel features are tier-gated** on some plans — operators on lower tiers can't offer them.
  - **No own-services inventory**: PerfectPanel is purely a middleware that resells upstream providers; no vertically integrated service generation.
  - **Design monoculture**: Fiverr ecosystem exists precisely because stock themes are over-familiar; brand differentiation is hard.
  - **Admin API key safety warnings** on their own Telegram channel suggest the platform has had incidents of third-party integrations misusing credentials.

### Gaps
- Could not get a definitive list of **payment gateways** shipped out-of-the-box. Third parties claim "20+ worldwide gateways"; PerfectPanel's own list not retrievable.
- Status page, uptime reporting, SLA terms — not documented in anything retrieved.
- No clear info on whether custom domains require manual vendor action per panel or self-serve DNS.

---

## PerfectPanel: Tech Stack and Known Performance / Security Issues

### Takeaway
Tech stack could not be confirmed from a primary source. A BlackHatWorld post indirectly indicates the front-end uses **Bootstrap 3 + jQuery** (dated frameworks by 2026 standards), which is consistent with an older PHP/MySQL LAMP codebase. Performance complaints (mobile speed), third-party script-injection risk (nulled themes with "payment bypass"), and admin-API-key leakage warnings from the vendor itself all point to a maturity-but-legacy profile.

### Cited Findings
- BlackHatWorld thread (title indexed; body not retrievable): operator seeking help to optimize PerfectPanel mobile speed/performance, noting PP loads Bootstrap 3, jQuery, and its own scripts, and that the operator can't control where those scripts load from — [blackhatworld.com/posts/20935230](https://www.blackhatworld.com/posts/20935230/)
- BlackHatWorld threads active around "payment bypass systems" being sold alongside Perfect Panel themes — indicates **active nulled/cracked ecosystem** around the product — [blackhatworld.com post 18126983](https://www.blackhatworld.com/seo/payment-bypass-system-perfect-panel-theme-wordpress-themes-smm-panel-api.1430666/post-18126983)
- Vendor's own Telegram channel explicitly tells owners not to share Admin API v2 keys — implies prior abuse or at least a known risk surface — [t.me/s/perfectpanel](https://t.me/s/perfectpanel)
- Trustpilot complaints for smmcode.net (a site selling cleaned "Perfect Panel" source and themes) at ~3.1/5 from 57 reviews; one 1-star alleges the site is reselling someone else's script without permission — [Trustpilot](https://ca.trustpilot.com/review/smmcode.net?page=3)

### Inferences
- Stack is almost certainly **classic PHP (likely 7.x–8.x) + MySQL + jQuery/Bootstrap 3 front-end**, server-rendered. This is consistent with the Admin API v2 being tacked on recently (separate "v2" in beta implies legacy v1 Admin API predates it).
- The Bootstrap 3 + jQuery combination is a real performance liability on mobile (BS3 EOL 2019). A modern Vue/React SPA panel is a meaningful differentiation.
- Nulled PerfectPanel copies with injected "payment bypass" code circulate on BHW — operators running these are exposing their own customers. Legitimate hosted SaaS positioning (no self-host) partially mitigates this for the vendor, but competitor positioning around "no nulled copies, no backdoors" has traction.
- The admin-API warning is a soft indicator that the vendor has seen credential-leak incidents.

### Gaps
- Could not confirm PHP version, framework (Laravel vs. CodeIgniter vs. bespoke), database engine, use of Redis/queue, hosting provider (self-hosted vs. AWS/Hetzner/OVH).
- No formal CVE or public disclosure of any security incident was found.
- No public Trustpilot page for perfectpanel.com itself was located — reviews are mostly for individual panels run on top of PP, not the platform vendor.

---

## Direct Competitors: GodOfPanel, SmartPanel, VSHOP, PanelDone, PanelGator, PanelHub

### Takeaway
PerfectPanel's most-named direct competitor is **SmartPanel** (sold as a CodeCanyon PHP script, ~3,000+ sales, ~$39 one-time). The rest (GodOfPanel, VSHOP, PanelDone, PanelGator, PanelHub) have **almost no indexed presence in Western search** — they are mostly Russian/CIS-market or Telegram-distributed products that this research pass could not quantify. This absence is itself a signal: PerfectPanel's effective monopoly on the hosted/branded "panel-as-a-service" tier is strongest in the Western/English segment.

### Cited Findings
- **SmartPanel** (CodeCanyon item 23595718): ~3,088 sales snapshot on item page; 3,045 on comments page; built on **CodeIgniter** (not Laravel), PHP 7.x, MySQL 5.x; price around $39 (search snippet ambiguous — could be $39 or $49, verify on live page) — [CodeCanyon SmartPanel](https://codecanyon.net/item/smartpanel-smm-panel-script/23595718)
- SmartPanel author's support policy excludes general hosting, server setup, PHP customization, web scaling — bug/core-feature support only — [CodeCanyon support tab](https://codecanyon.net/item/smartpanel-smm-panel-script/23595718/support)
- SmartPanel buyer complaints: no RTL (Arabic) support; "HQ SmartPanel provider" connection issues — [CodeCanyon comments](https://codecanyon.net/item/smartpanel-smm-panel-script/23595718/comments)
- SmartPanel feature claims: unlimited categories, saved favorite services, grouping by platform (Facebook, Instagram), auto-sync of services — [CodeCanyon listing](https://codecanyon.net/item/smartpanel-smm-panel-script/23595718)
- **PicoSMM** (CodeCanyon): ~$39, Laravel, PHP 7.x–8.x, MySQL 5.x–8.x — surfaced as another SmartPanel-class entrant
- **SMMCrowd** (CodeCanyon): ~$39
- A CodeCanyon "reseller panel" generic listing: $29 (discount $17), 40 sales
- "SmartStore" (CodeCanyon item 24815787) by the same SmartPanel author — companion store product

### Inferences
- **The market splits in two:**
  1. **Hosted SaaS panel-as-a-service** (PerfectPanel, and the user's planned product) — recurring revenue, tenant-managed, but a very small vendor list (PerfectPanel is dominant).
  2. **One-time PHP script marketplace** (SmartPanel, PicoSMM, SMMCrowd, Future SMM Panel, "Perfect Panel" copies on Selar/Gumroad/Payhip) — $17–$50 one-time, buyer self-hosts. Low barrier, low quality, nulled copies freely circulating.
- GodOfPanel / VSHOP / PanelDone / PanelGator / PanelHub were not findable in indexed Western sources — likely niche, Russian-speaking, or private Telegram-distributed. Direct Telegram/CIS forum access would be required.
- PerfectPanel's effective competitive moat vs. scripts: hosted operations, managed provider integrations, ongoing updates, no visible nulled-copy risk at the platform level.

### Gaps
- Market-share percentages are **not available** in any public source retrieved. User's intuition that "most panels run on PerfectPanel" is widely echoed in forum chatter (e.g., BHW threads) but no quantitative study exists in indexed sources.
- GodOfPanel: no pricing, no feature list, no sales count retrievable.
- VSHOP, PanelDone, PanelGator, PanelHub: no retrievable data.
- No clear count of active panels in the wild. BuiltWith only tracks a handful of PerfectPanel-themed distributions.

---

## One-Time Purchase Panel Scripts (Legitimate and Nulled) — Price Range and Buyers

### Takeaway
Legitimate one-time script licenses cluster at **$29–$50** on CodeCanyon and indie marketplaces (Selar, Gumroad, Payhip, Fiverr, Instamojo). Nulled copies of the same scripts (and of PerfectPanel itself) circulate freely on BlackHatWorld, Nulled.to, and Russian/CIS forums. The buyer profile is overwhelmingly first-time operators and low-budget resellers, not established panels.

### Cited Findings
- SmartPanel (CodeCanyon, ~3K sales, ~$39) — [listing](https://codecanyon.net/item/smartpanel-smm-panel-script/23595718)
- PicoSMM (CodeCanyon): $39, Laravel PHP 7/8
- SMMCrowd (CodeCanyon): $39
- Generic reseller panel on CodeCanyon: $29 (discount to $17)
- Perfect Panel script on Gumroad: $35 — [smmblades.gumroad.com/l/PerfectPanel](https://smmblades.gumroad.com/l/PerfectPanel)
- Perfect Panel script on Selar: $35 and $50 — [1](https://selar.com/228x6w6xi2), [2](https://selar.com/8b8188z863)
- Perfect Panel script on Payhip: ₦45,000 NGN (~$30) — [payhip.com](https://payhip.com/b/u7dsm)
- Instamojo listing: Perfect SMM Panel Script — [instamojo.com](https://www.instamojo.com/SmmOwner/perfect-smm-panel-script/)
- CodeCanyon author (SmartKaido) supports only core bugs; no hosting/customization support — [support tab](https://codecanyon.net/item/smartpanel-smm-panel-script/23595718/support)
- BlackHatWorld hosts a parallel marketplace for nulled themes, "payment bypass" modules, and cracked panels — [BHW thread](https://www.blackhatworld.com/seo/payment-bypass-system-perfect-panel-theme-wordpress-themes-smm-panel-api.1430666/post-18126983)
- Trustpilot for smmcode.net ("official site for the clean code and original themes for perfect panel software"): 3.1/5 from 57 reviews; one reviewer alleges unauthorized reselling of someone else's script — [Trustpilot](https://ca.trustpilot.com/review/smmcode.net?page=3)

### Inferences
- The one-time-script tier is a **feeder** into the hosted-SaaS tier: operators start with a $29 nulled copy, outgrow it (performance, provider mgmt, support burden), and migrate to a hosted product like PerfectPanel.
- MyBB SMM scripts and NextPanel / Lumex were not found in indexed sources (likely Russian/CIS or Telegram-only distributions). **[gap]**

### Gaps
- Specific prices for Lumex, Nextpanel, MyBB SMM scripts — not retrievable in this pass.
- No count of active SMM panels running on nulled PerfectPanel copies vs. licensed vs. SmartPanel.

---

## Market-Share Estimate: Which Panels Run on PerfectPanel vs. Other Platforms

### Takeaway
**No quantitative market-share data is available in public sources.** The dominant qualitative signal from forums (BHW threads, SMM operator discussions) is that PerfectPanel runs a majority of the mid-to-high-tier operator panels in the English-speaking market, with SmartPanel and nulled custom scripts filling out the lower tier. Russian/CIS market may skew differently toward local scripts.

### Cited Findings
- BuiltWith identifies PerfectPanel-themed distributions in the wild but does not publish a counted installed base — [builtwith.com](https://builtwith.com/products/cheapestsmmscript.online)
- Multiple provider services advertise "PerfectPanel v2 API compatibility" as a default, which is the strongest ecosystem-adoption signal — [smmhub.io/api](https://smmhub.io/api), [ethicalsmm.com/smm-api](https://ethicalsmm.com/smm-api)
- BlackHatWorld "SMM Panel Owners - need help" threads treat Perfect Panel as the baseline recommended script — "Perfect Panel or similar options are fine" — [BHW posts](https://www.blackhatworld.com/posts/21051885/)

### Inferences
- The fact that competitors' APIs are routinely marketed as "PerfectPanel v2 compatible" is itself the strongest evidence of PerfectPanel's **de facto platform-standard** position — equivalent to WordPress for blogs or Shopify for stores. **Any new entrant should ship PerfectPanel v2 API compatibility on day one** or operators can't migrate their reseller integrations without breaking their customers.
- Rough **unverified** estimate (back-of-envelope from forum chatter, not sourced): PerfectPanel likely ~50–70% of active English-market hosted panels; SmartPanel + other CodeCanyon scripts ~20–30%; bespoke/nulled ~10–20%. **These numbers are not from a source; cite as speculation only.**

### Gaps
- No public active-panel census exists. Would require crawling panel domains + fingerprinting HTML signatures (BuiltWith-style) — out of scope for this pass.

---

## Known Complaints and Weaknesses (Trustpilot, Reddit, BHW, Russian forums)

### Takeaway
Weakness clusters: (1) legacy front-end (Bootstrap 3/jQuery) hurting mobile performance; (2) credential-handling concerns flagged by the vendor itself; (3) nulled copies and "payment bypass" injections in circulation; (4) support/queue bottlenecks for custom provider integrations; (5) third-party theme fragmentation (operators pay Fiverr contractors to patch stock themes). Russian-language forum perspective could not be accessed this pass.

### Cited Findings
- Mobile performance complaint with specific cause (BS3 + jQuery load path uncontrolled by operator) — [BHW post 20935230](https://www.blackhatworld.com/posts/20935230/)
- Vendor's own Admin API v2 safety warning — [t.me/s/perfectpanel](https://t.me/s/perfectpanel)
- Payment-bypass modules sold alongside Perfect Panel themes on BHW — [BHW post 18126983](https://www.blackhatworld.com/seo/payment-bypass-system-perfect-panel-theme-wordpress-themes-smm-panel-api.1430666/post-18126983)
- Allegation of unauthorized script reselling on Trustpilot (smmcode.net) — [Trustpilot](https://ca.trustpilot.com/review/smmcode.net?page=3)
- Child-panel pricing hidden behind login at multiple panels — industry-wide transparency weakness — [digitalagencynetwork.com](https://digitalagencynetwork.com/reselling-social-media-services-seven-checks-to-run-on-a-panel-before-your-clients-rely-on-it/)
- Operator-targeted theme/design freelance market on Fiverr — stock theme fatigue — [Fiverr](https://fiverr.com/epycdev/design-and-develop-your-perfectpanel-website)
- Operator complaints of orders cancelled without explanation, slow support, no refunds on panels built on these platforms (e.g., ytlikes.com, theperfectprovider.com) — [Trustpilot](https://nz.trustpilot.com/review/theperfectprovider.com)

### Inferences
- Opportunities a competitor can lean on:
  - Modern React/Vue SPA front-end that measurably outperforms on mobile (published Lighthouse scores).
  - Self-serve provider integration (vs. vendor queue).
  - Publish prices openly (child-panel pricing not behind a login).
  - Verified-origin themes (no nulled lineage).
  - Transparent SLA / status page.
  - Signed updates / integrity-checked distribution (counter to "payment bypass" tampering ecosystem).

### Gaps
- No Reddit r/smmpanel threads were retrieved (site:reddit.com queries returned nothing relevant).
- Russian-language forum data (zismo, antichat) was not accessible via the proxy in this session.
- Telegram operator chats not accessible (t.me blocked).
- No consolidated Trustpilot review page for perfectpanel.com itself.

---

## Recent Product Updates and Market Moves (2024–2026)

### Takeaway
The most concrete 2024–2026 update found is PerfectPanel's **Admin API v2 beta**, which adds server-to-server automation of manual order processing, refills, and cancellations — a direct response to operators wanting to automate ops at scale. BuiltWith first detected the current Perfect Panel branded script distributions in **April 2024**. No material 2024–2026 product update found for SmartPanel or the lesser-indexed competitors.

### Cited Findings
- Admin API v2 beta with new methods for manual orders, refill, cancel, and a multi-order update method — [t.me/s/perfectpanel](https://t.me/s/perfectpanel) (date not retrieved)
- BuiltWith first-detected: Redux / Neon / Xero Perfect Panel Script distributions on smmscript.net, **April 2024** — [BuiltWith](https://builtwith.com/products/cheapestsmmscript.online)
- SmartPanel CodeCanyon item still under the SmartKaido author with active support in 2026 — [CodeCanyon support tab](https://codecanyon.net/item/smartpanel-smm-panel-script/23595718/support)

### Inferences
- PerfectPanel's roadmap in 2025–2026 is **automation of operator workflows** (admin API expansion), not end-user features. This is consistent with their existing customers being mature panels needing ops leverage.
- No visible shift from PerfectPanel toward vertical integration (own-services) — the hosted-middleware thesis remains intact.

### Gaps
- No public changelog or release notes retrievable.
- No confirmed 2024–2026 funding, acquisition, or team-size update for any of these vendors.

---

## In-House Services / Own Bot Farm as Platform Differentiation

### Takeaway
**No competitor in the panel-as-a-service tier offers its own bot farm bundled with the platform.** Every indexed panel platform (PerfectPanel, SmartPanel, PicoSMM, SMMCrowd, Future SMM Panel) is strictly **middleware** that aggregates upstream providers via API. Vertical integration — platform + own-services inventory — is unoccupied territory. The closest signal is an isolated TechStory piece noting that in-house delivery providers can "adjust their own pipeline without waiting on upstream suppliers," but this is framed as a service-provider pattern, not a panel-platform pattern.

### Cited Findings
- Standard model: panels act as resellers, upstream providers build and deliver via automation, resellers add a markup — [aws.plainenglish.io](https://aws.plainenglish.io/where-do-smm-panel-services-typically-source-their-followers-likes-and-views-from-7a926e88dd62)
- Engagement sources: automated bot networks, manual click farms, coordinated user groups (same source)
- Vertical-integration framing (service-provider level, not panel platform) — [TechStory](https://techstory.in/?p=576521)
- PerfectPanel's own description positions it as middleware: "connect unlimited provider APIs including custom" — [perfectpanel.com/features (indexed)](https://perfectpanel.com/features)
- No competitor was found that advertises first-party inventory as a platform feature.

### Inferences
- **Differentiation thesis is strong:** a panel-as-a-service product that bundles its own bot farm (e.g., Steam comments, YouTube views, Instagram engagement produced in-house) competes on two axes PerfectPanel cannot:
  1. **Margin:** operators selling first-party services skip the upstream reseller markup stack.
  2. **Quality control & SLA:** the platform owns the pipeline and can offer real refill/refund guarantees backed by its own infra.
- Risk: platform liability for the bot ops (ToS breaches at Instagram/TikTok/YouTube/Steam are stricter in 2026 than in 2020) and the sales motion is different (operators have to trust the platform's service quality, not just its UI).
- Existing vertically integrated players exist at the **service-provider** level (sources above), but they sell *through* panels; none to date have come up-stack to be *the panel*.

### Gaps
- No competitor-scale data on "platforms that run their own bot farm."
- Pricing differential between bot-farm-backed services and resold services not retrievable in this pass.

---

## Summary Table (quick reference for the founder)

| Dimension | PerfectPanel (hosted) | SmartPanel (CodeCanyon script) | Perfect Panel scripts (Gumroad/Selar/Payhip) | Founder's planned product |
|---|---|---|---|---|
| Pricing model | Monthly SaaS + per-child-panel add-on (unverified figures) | $39 one-time | $29–$50 one-time | TBD |
| Setup / license | Managed by vendor | Self-install | Self-install | Managed |
| Tech | Legacy PHP, Bootstrap 3, jQuery (inferred) | CodeIgniter, PHP 7.x, MySQL 5.x | Mixed | TBD (modern SPA recommended) |
| API v2 (User) | Yes — industry standard | Yes | Varies | Must ship compatible |
| Admin API v2 | Beta (2025–2026) | No / limited | No | Ship from day one |
| Child panel | Yes (per-sub fee) | Yes | Yes | Should match |
| Affiliate | Yes (tier-dependent) | Varies | Varies | Should match |
| Drip-feed | Yes | Yes | Varies | Must ship |
| Payment gateways | Claimed 20+ (unverified) | Several | Several | Match or exceed |
| Own-services / bot farm | **No** | **No** | **No** | **Yes — key differentiation** |
| Nulled copies in wild | Yes (BHW) | Yes (BHW) | Yes | Mitigated by hosted model |
| Mobile performance | Weak (Bootstrap 3) | Weak | Weak | Modern SPA → advantage |
| Market position | De facto standard | Low-end entry | Low-end entry | Challenger |

---

## Overall Caveats for the Writer

- The research proxy blocked perfectpanel.com, blackhatworld.com, trustpilot.com, t.me, smmhub.io, and other primary-source domains during this session. Pricing and tech-stack facts are therefore **inferred from indexed snippets and third-party pages**, not from pages directly fetched. Any dollar figure stated in the body must be verified by the founder before being quoted externally.
- Russian / CIS forum sources (zismo, antichat) and Reddit r/smmpanel were not accessible. The CIS and private-Telegram ecosystems are known to host a materially different competitive set (GodOfPanel, VSHOP, Nextpanel, Lumex, MyBB SMM scripts) that this pass could not quantify.
- The "~$24/mo per child panel" figure the founder cited is **plausible but unverified**. Verify with a direct visit to perfectpanel.com/pricing.
- The strongest independently verifiable finding: **PerfectPanel's v2 User API is the ecosystem's de facto standard**, with multiple competing platforms explicitly advertising "PerfectPanel v2 compatible" APIs. Any new entrant must ship this on day one or forfeit the operator-migration path.
