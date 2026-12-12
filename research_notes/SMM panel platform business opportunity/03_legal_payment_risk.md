# SMM Panel Platform — Legal, Regulatory & Payment Risk Landscape (2026)

## Platform-of-Record Liability

### Takeaway
No case has yet squarely held a panel-software vendor (PerfectPanel-style SaaS) liable for tenant conduct, but every reported enforcement action has gone directly against the operator who contracts with end users and against commercial resellers (Meta's repeated theory). Section 230 immunity for user-generated content is unlikely to cover a platform that charges to deliver specific inauthentic engagement outputs — courts have signalled §230 does not shield an interactive service's own conduct (e.g., product design or affirmative misrepresentations). No published decision applies §230 to bot-generated engagement.

### Cited Findings
- Meta's 2020 Boostgram/Instant-fans suit named operators and specifically called out "commercial resellers of fake engagement" as a defendant category, showing Meta's legal theory reaches resellers, not only end-user sellers — [Meta Newsroom, Oct 2020](https://about.fb.com/news/2020/10/taking-action-against-fake-engagement-and-ad-scams/)
- Meta's 2019 China and New Zealand suits targeted companies "promoting the sale" of fake engagement — includes platforms, not just those running the bots — [Meta Newsroom, March 2019](https://about.fb.com/news/2019/03/sale-of-fake-accounts-likes-and-followers/); [Meta Newsroom, April 2019](https://about.fb.com/news/2019/04/preventing-inauthentic-behavior-on-instagram/)
- Meta won a default judgment against alleged Instagram-likes seller Holper that included a permanent injunction plus breach-of-ToS and Computer Fraud and Abuse Act (CFAA) findings — [The Register, Nov 2022](https://www.theregister.com/offbeat/2022/11/28/metas-default-judgement-against-alleged-insta-likes-seller/)
- Section 230's bot-generated content applicability is "unclear and, in some cases, unlikely" per legal experts — [Fortune, Oct 2025](https://fortune.com/2025/10/08/ai-chatbot-section-230-meta-social-media-legal-shield-no-protection/)
- Mass. SJC in *Commonwealth v. Meta* held §230(c)(1) does not protect a provider from claims targeting "the platform's own conduct" — Meta appealed to SCOTUS — [Columbia Global Freedom of Expression](https://globalfreedomofexpression.columbia.edu/cases/commonwealth-v-meta/)
- Law-firm analysis argues botnet-mediated harm likely falls outside §230 because content was "created and disseminated by botnets" — [Law.com/NJLJ, Nov 2019](https://law.com/njlawjournal/2019/11/22/botnet-extortion-and-disparagement-poses-legal-challenges-for-businesses-and-politicians)
- Twitch's 2016 N.D. Cal. suit against seven viewbot operators sought injunctions AND an order barring payment processors from servicing them, foreshadowing a model Meta/YT could use against platform vendors — [PCWorld, 2016](https://www.pcworld.com/article/415302/twitch-fights-view-inflating-bot-makers-with-lawsuit.html); [CS Monitor](https://csmonitor.com/Technology/2016/0619/Honesty-matters-Twitch-files-lawsuit-against-bots-faking-viewership)

### Inferences
- A pure-software vendor that (a) does not operate the API relationships, (b) does not deliver the bot traffic, and (c) has a documented AUP banning TOS-violating services has a materially better §230/CDA posture than an operator — but no court has blessed this. CFAA and breach-of-ToS as a third-party beneficiary/intentional interference theory is the real risk vector, not §230 defense.
- DMCA safe-harbor (17 USC §512) has never been tested for SMM tenancies; it would require designated agent, repeat-infringer policy, and takedown compliance to even be in play — none of this is standard in the SMM SaaS space.

### Gaps
- No published decision naming PerfectPanel or any panel-software licensor as defendant.
- No direct analog case testing platform-of-record liability for panel software.

---

## Payment Processors (Fiat)

### Takeaway
Mainstream processors (Stripe, PayPal, Square, Shopify Payments, Braintree, Adyen) functionally do not support SMM panels — accounts last until volume grows or a complaint lands, then are terminated with reserves held. The viable rails in 2026 are high-risk merchant accounts (Cardinity, CCBill, Payop, Paddle-with-caveats) and MoR/high-risk aggregators, plus crypto as the actual production payment method.

### Cited Findings
- Stripe's restricted-businesses policy is explicitly non-exhaustive and requires preapproval for "platforms that host third-party content"; adult content and several categories are outright banned — [Stripe Restricted Businesses FAQ](https://support.stripe.com/questions/prohibited-and-restricted-businesses-list-faqs)
- Stripe policy page is cut off on social-media specifics; founders report in BHW threads that Stripe freezes SMM accounts once volume ramps — forum reports only — [BlackHatWorld, SMM payment processor thread](https://www.blackhatworld.com/seo/smm-payment-processor.1756113/)
- Posters on BHW report Stripe does not accept SMM, and PayPal "limitations" are common once domain is added to an internal blacklist; workarounds suggested include PayOP, Payoneer, Paddle, Lemon Squeezy — all hearsay — [BHW search results summary](https://www.blackhatworld.com/seo/what-credit-card-payment-gateway-best.1810175/latest)
- MarketerPanel (an SMM-oriented WooCommerce platform) lists NOWPayments, Cardinity, CCBill among 150+ supported gateways for SMM panels, framing Cardinity as "small-business" friendly and CCBill as subscription/digital — [MarketerPanel supported gateways](https://marketerpanel.tawk.help/article/supported-payment-gateways) (host could not be fetched, title-level reference only)
- CCBill operates a sub-merchant/master-merchant structure typical of adult/high-risk acquirers — [CCBill merchants page](https://ccbill.com/merchants)
- Typical high-risk merchant account economics: monthly subscription fees ~$5–$45; per-transaction fees ~1.95%–2.4%; rolling reserves set by acquirer — [Finix high-risk guide](https://finix.com/resources/blogs/high-risk-payment-processing); [Merchant Maverick high-risk overview](https://www.merchantmaverick.com/)

### Inferences
- Paddle operates as Merchant of Record and has historically been more restrictive on bot/engagement services; no primary-source policy confirming acceptance. Treat as unverified.
- Payzink, BigPay, Finby, SMMPayment — no primary source turned up in search. Treat all SMM-panel-friendliness claims circulating on BHW/Reddit as unconfirmed.

### Gaps
- No public approval/denial rate data from any processor for SMM panels.
- Could not fetch MarketerPanel gateway page (not on allowed network domains); claim stands only as a cited reference.
- Specific Payzink/Finby/BigPay/SMMPayment terms not verified against primary sources.

---

## Crypto Payment Rails

### Takeaway
Crypto is the de-facto primary rail for the category because TOS enforcement against merchant class is minimal. NOWPayments is the most commonly cited choice and does not categorically exclude SMM; fees are low (~0.5%). No evidence found of coordinated crypto-processor mass-bans of SMM merchants comparable to the Stripe/PayPal pattern.

### Cited Findings
- NOWPayments quotes a 0.5% service fee and supports 300+ cryptocurrencies; third-party reviews report the same base fee — [NOWPayments crypto processor page](https://nowpayments.io/crypto-payment-processor); [CoinGape NOWPayments review](https://coingape.com/nowpayments-review/)
- NOWPayments can take up to 7 days to settle; unfinished transactions auto-cancel after that window — [Crypto.news NOWPayments review](https://crypto.news/)
- NOWPayments features in SMM-panel vendor documentation among recommended gateways — [MarketerPanel](https://marketerpanel.tawk.help/article/supported-payment-gateways); [BILLmanager integration doc](https://www.ispsystem.com/docs/b6c/provider-settings/payment-gateways/nowpayments)

### Inferences
- CoinPayments, Coinbase Commerce, BitPay — no SMM-specific ban or acceptance language found in this research; Coinbase Commerce is custodial-light (simple on-chain settlement) and has the lightest category policing historically.
- The structural reason: crypto processors are typically on-chain non-custodial relayers, so they lack chargebacks (no mandate to monitor category per card-network rules). This shifts fraud and customer-dispute risk entirely to the merchant.

### Gaps
- No direct primary-source confirmation of SMM-specific acceptance at CoinPayments, Coinbase Commerce, or BitPay.

---

## Chargeback & Processor-Termination Reality

### Takeaway
Card-network chargeback thresholds (Visa) matter, but SMM-specific termination usually precedes hitting them — it's AUP-category policing, not rate-based. Reputable high-risk acquirers set rolling reserves and expect merchants to stay under ~0.9% chargeback-to-sales.

### Cited Findings
- Visa Dispute Monitoring Program High-Risk tier: 100 chargebacks and 0.90% ratio — [Braintree/Visa Dispute Monitoring Program](https://developer.paypal.com/braintree/articles/risk-and-security/card-brand-monitoring-programs/visa-programs/visa-dispute-monitoring-program)
- Older Moneris guide: 100 chargebacks and 1% ratio threshold for High-Risk tier — [Moneris thresholds PDF](https://www.moneris.com/-/media/files/downloadable_guides/visa-and-mastercard-fraud-and-chargeback-program-thresholds.pdf)
- Visa VAMP (Merchant Excessive): qualifying ratio + ≥1,500 Visa chargebacks/month per vendor summary (~1.8% with ≥1,000 disputes per another) — vendor figures differ and are unverified — [Clearhaus Visa fraud rules update](https://www.clearhaus.com/blog/visa-fraud-rules-updated-thresholds); [Ecommpay thresholds](https://ecommpay.com/fraud-and-chb-thresholds)
- Certain MCCs auto-trigger excessive tier regardless of threshold — "high-risk" MCCs listed include 5962, 5966, 5967, 7995, 5912, 5122 — [Clearhaus](https://www.clearhaus.com/blog/visa-fraud-rules-updated-thresholds)
- Visa Verifi: "no notification or workout period for merchants upon reaching chargeback thresholds for high-risk merchants" — [Visa Verifi "Are you high-risk"](https://verifi.review.visa.com/in-the-news/are-you-a-high-risk-business.html)
- Can be shut down with 0% chargeback rate for category/AUP reasons alone — [Primer podcast](https://www.primer.io/blog/payments-unfiltered-episode-014)

### Inferences
- SMM panels may be slotted into MCC 5968 (continuity/subscription) or 7399 (business services, unclassified); either is usually flagged high-risk by acquirers.
- Reputable operators keep chargebacks down by: (a) crypto-first checkout, (b) mandatory service-delivery proof (screenshots, order logs) in dispute response, (c) requiring KYC on tenants.

### Gaps
- No sourced figure on average chargeback rate inside SMM panels. Operator self-reports on forums (typically 1–5%) cannot be verified.

---

## Incorporation Jurisdictions

### Takeaway
Panel operators cluster in Seychelles, BVI, UAE free zones, and Belize for the privacy and no-corporate-tax appeal; Delaware/Wyoming are rarely used by non-US operators because they create US reporting and SDN-exposure obligations. Choice of jurisdiction does not fix the tax-residency problem for the founder — CFC / substance / management-and-control rules follow the founder's home country.

### Cited Findings
- Seychelles typical incorporation cost $1,100–$1,600; BVI $2,500–$3,500 — [Uniwide Seychelles guide](https://www.uniwide.com/seychelles-company-formation-the-ultimate-guide/); [Savory & Partners best offshore countries](https://www.savoryandpartners.com/blog/best-countries-offshore-company-formation)
- BVI: no minimum capital, no corporate taxes — [Savory & Partners](https://www.savoryandpartners.com/blog/best-countries-offshore-company-formation)
- BVI and Antigua can incorporate in 1–3 days — [Savory & Partners](https://www.savoryandpartners.com/blog/best-countries-offshore-company-formation)
- UAE free-zone tax 0–9% depending on activity — [Air Corporate](https://air-corporate.com/offshore/company-formation)
- UAE, BVI, Cyprus noted for wider banking-onboarding options for digital businesses — [Allocations offshore guide](https://www.allocations.com/insights/how-to-start-an-offshore-company-allocations-guide-2026)
- Seychelles now subject to economic-substance and transparency requirements — [Cyprus Mail Seychelles guide](https://cyprus-mail.com/2026/10/30/what-online-founders-should-know-before-choosing-a-seychelles-company)

### Inferences
- Estonia e-residency + OÜ is common for EU-facing SaaS but subjects the company to EU DSA, GDPR, EU VAT MOSS, and VAT invoicing requirements — generally hostile to SMM-panel category.
- Cyprus (12.5% corporate tax) is used by CIS-linked operators; carries EU-sanctions implications if any owners are Russian citizens.
- Operator in the US faces highest TOS/FTC/Meta-suit exposure because service of process and judgment collection are trivial; this is why Devumi (FL-based) was the FTC's only win.

### Gaps
- No source-based census of actual panel-platform incorporation jurisdictions.

---

## Platform TOS and Consumer Law

### Takeaway
Meta is the only major platform with a litigation history against commercial fake-engagement sellers (China 2019, NZ 2019, Boostgram/Instant-fans 2020, Cowan 2022, Holper 2022). YouTube/Google has prosecuted via policy enforcement, not lawsuits in these results. FTC enforcement is now rule-based under the 2024 Fake Reviews Rule — civil penalties up to $53,088 per violation.

### Cited Findings
- FTC Fake Reviews Rule effective October 21, 2024; prohibits sale/purchase of fake reviews; civil penalties ~$53,088/violation — [FTC press release](https://www.ftc.gov/news-events/news/press-releases/2024/08/federal-trade-commission-announces-final-rule-banning-fake-reviews-testimonials); [Crowell client alert](https://www.crowell.com/en/insights/client-alerts/keeping-it-real-ftc-targets-fake-reviews-in-first-consumer-review-rule)
- First Rule enforcement: Dec 22, 2025 FTC warning letters to 10 companies — [Inside Privacy](https://insideprivacy.com/united-states/federal-trade-commission/ftc-issues-warning-letters-for-violations-of-consumer-reviews-rule/); [Venable](https://www.venable.com/insights/publications/2025/12/ftc-signals-heightened-enforcement-of-new)
- July 2026 FTC Rule litigation; October 2026 two additional FTC Rule actions against scam-fake-review defendants — [DLA Piper FTC 2026 approach](https://www.dlapiper.com/en/insights/publications/2026/07/ftcs-2026-enforcement-approach-to-fake-reviews-takes-shape-takeaways-for-companies); [DLA Piper FTC actions](https://www.dlapiper.com/en/insights/publications/2026/11/ftcs-actions-against-fake-reviews)
- Devumi FTC settlement 2019: $2.5M suspended judgment ($250K actually paid) against CEO German Calas Jr.; order bans him from selling or assisting others in selling social-media influence; first-ever FTC case on fake influence indicators — [TechCrunch](https://techcrunch.com/2019/10/22/ftc-settles-with-devumi-a-company-that-sold-fake-followers-for-2-5m/); [FTC press release](https://www.ftc.gov/news-events/news/press-releases/2019/10/devumi-owner-ceo-settle-ftc-charges-they-sold-fake-indicators-social-media-influence-cosmetics-firm)
- NY and Florida AGs took parallel action against Devumi ($50K each) — [TechCrunch](https://techcrunch.com/2019/10/22/ftc-settles-with-devumi-a-company-that-sold-fake-followers-for-2-5m/)
- YouTube "fake engagement" policy bans viewbotting; enforcement via account strikes, not lawsuits — [YouTube Fake engagement policy](https://support.google.com/youtube/answer/3399767?hl=en)
- Twitch 2016 N.D. Cal. v. seven bot-maker defendants sought injunction + processor service bar + domain transfer — [PCWorld](https://www.pcworld.com/article/415302/twitch-fights-view-inflating-bot-makers-with-lawsuit.html)
- DSA Recitals 83–84, 88, 104 address disinformation campaigns, coordinated manipulation, and bot accounts as systemic risks for platforms — [Weizenbaum Institute paper](https://ojs.weizenbaum-institut.de/index.php/wjds/article/view/5_2_6/199)
- First DSA non-compliance decision (against X) concerned researcher data access, not fake engagement specifically — [Shma analysis](https://www.shma.co.uk/our-thoughts/eu-digital-services-act-what-businesses-need-to-know-after-first-non-compliance-decision/)
- StratCom CoE experimental purchases from "commercial manipulation services" found continued easy availability across platforms despite EU rules — [StratCom CoE Social Media Manipulation for Sale](https://stratcomcoe.org/publications/social-media-manipulation-for-sale-experiment-on-platform-capabilities-to-detect-and-counter-inauthentic-social-media-engagement/311/)

### Inferences
- FTC Rule applies to sellers of fake *reviews/testimonials/influence indicators* — SMM panel services (followers, views, likes, comments) are squarely in scope where they inflate indicators of consumer opinion/influence.
- DSA creates duties on the hosting side (very large online platforms); it does NOT create a direct cause of action against SMM operators — enforcement of SMM actors would flow via Member-State unfair-competition law (e.g., German UWG) or consumer-protection authorities.
- Valve/Steam: No lawsuits found against commercial Steam view/comment/boost services. Valve relies on TOS termination and VAC, not civil litigation.

### Gaps
- No found Google/YouTube civil action against a view-bot vendor (contrast with Twitch).
- No found Valve legal action against commercial Steam boost services.
- TikTok specific enforcement activity against SMM vendors not found in this search.

---

## DMCA / Trademark Takedown Risk (Cloudflare & Hosts)

### Takeaway
Panel sites that use Instagram/TikTok/YouTube brand logos/wordmarks on their landing pages expose themselves to trademark takedowns (not DMCA). Cloudflare now runs an active brand-protection dashboard and trademark complaints spiked ~5x in H2 2025.

### Cited Findings
- Cloudflare treats logo misuse as trademark, not DMCA, and only accepts reports from mark holders or authorized reps — [Cloudflare approach to abuse](https://www.cloudflare.com/abuse/copyright/)
- Trademark reports received: 23,280 in H2 2025 vs. 4,861 in H1 2025 — [Cloudflare 1H 2025 Transparency Report](https://cf-assets.www.cloudflare.com/slt3lc6tev37/5DiewkfYlBVgef9zHC00ib/42d5fadccefce6be832b0d7cdfe7d26c/1H_2025_Cloudflare-s_Transparency_Report_Abuse_V3.pdf)
- Cloudflare launched a Brand Protection dashboard feature allowing direct abuse reporting from logo queries — [Cloudflare changelog](https://developers.cloudflare.com/changelog/2025-10-31-brand-protection-logo-dashboard-report-abuse)
- Cloudflare typically forwards complaints to origin host; only acts as hosting provider "in the small number of cases where content is definitively stored on Cloudflare's own infrastructure" — [Cloudflare abuse page](https://www.cloudflare.com/abuse/copyright/)

### Inferences
- Panel sites that scrape Instagram/TikTok UI assets for mockups are at direct trademark risk. Risk mitigation: generic iconography only, no "Instagram Followers" style H1 copy on the landing page (use "IG" or neutral descriptors).
- Origin host (Hetzner/OVH/Contabo) will receive the forwarded complaint — repeat complaints trigger provider-level suspension.

### Gaps
- No specific SMM panel takedown case documented.

---

## Hosting Providers

### Takeaway
No hosting provider in search results has published a policy explicitly banning SMM panels. Hetzner has a general pattern of "suspicious activity" account blocks and operates DSA compliance structures. AWS/GCP acceptable-use enforcement is more aggressive against "automated abuse" — but no SMM-specific written ban documented.

### Cited Findings
- Hetzner moderates and restricts content "based on common industry practices for web hosting services" — [Hetzner DSA page](https://hetzner.com/legal/digital-services-act)
- Forum reports of Hetzner "sudden account blocks for suspicious activity, including web scraping" — anecdotal — [LowEndTalk thread](https://lowendtalk.com/discussion/comment/4723689)
- OVH said by third-party blog to be "sensitive to suspicious activity due to European legislation" — vendor blog, unverified — [Valebyte Hetzner alternatives](https://www.valebyte.com/en/blog/hetzner-alternative-5-hosting-providers-cheaper-and-without-account-blocks/)
- Contabo characterized in forum complaints as hosting high-spam operators — [LowEndTalk](https://lowendtalk.com/discussion/comment/4161587/)

### Inferences
- Based on this: Contabo is the most permissive in practice; Hetzner tolerates until flagged; OVH is middle; AWS/GCP are effectively hostile.
- DigitalOcean and Vultr not confirmed either way in this research.

### Gaps
- No primary-source published AUP line for any provider specifically naming SMM panels.
- AWS/GCP SMM ban is widely stated in community lore but not sourced here.

---

## Recent Incidents (2020–2026)

### Takeaway
Enforcement is concentrated in (a) Meta civil suits against operators, (b) FTC fake-reviews actions (Devumi 2019, Cowan 2022 via Meta, Rule-based 2024+), and (c) no documented operator imprisonments. Processor mass-terminations are not centrally reported but occur routinely per forum testimony.

### Cited Findings
- Meta sued Chad Taylor Cowan (March 2022, N.D. Cal.) over Customer Feedback Score Solutions — fake reviews for breaking Meta's ad-enforcement — [Meta Newsroom March 2022](https://about.fb.com/news/2022/03/taking-action-against-fake-customer-feedback-and-reviews/)
- Meta sued fake-engagement data-scraping businesses in 2022 for a "significant sum" settlement — [TechCrunch Oct 2022](https://techcrunch.com/2022/10/03/meta-settles-lawsuit-for-significant-sum-against-businesses-scraping-facebook-and-instagram-data/)
- Meta "Takes Legal Action Against Scam Advertisers" Feb 2026 — ongoing enforcement — [Meta Newsroom Feb 2026](https://about.fb.com/news/2026/02/meta-takes-legal-action-against-scam-advertisers/)
- FTC Dec 2025 fake-reviews warning letters (first Rule enforcement) — [Inside Privacy](https://insideprivacy.com/united-states/federal-trade-commission/ftc-issues-warning-letters-for-violations-of-consumer-reviews-rule/)
- FTC July 2026 enforcement complaint under Rule (motion to dismiss on retroactivity pending) — [DLA Piper](https://www.dlapiper.com/en/insights/publications/2026/07/ftcs-2026-enforcement-approach-to-fake-reviews-takes-shape-takeaways-for-companies)
- FTC Oct 2026: two more complaints alleging Rule violations (fake reviews supporting scams) — [DLA Piper](https://www.dlapiper.com/en/insights/publications/2026/11/ftcs-actions-against-fake-reviews)

### Gaps
- No documented criminal prosecution of a panel operator.
- No documented mass processor-termination event.

---

## KYC / AML

### Takeaway
Direct KYC obligations on SMM panel platforms are weak in the US (no MSB/FinCEN registration because no money transmission), but payment-processor AUPs typically require the merchant to KYC its tenant resellers. EU DSA creates traceability obligations for "traders" on marketplaces.

### Cited Findings
- Stripe: platforms that let end users pay third-party creators need "robust policies and controls to detect and remove illegal content and prevent personal or peer-to-peer money transmission" — [Stripe restricted business FAQ](https://support.stripe.com/questions/prohibited-and-restricted-businesses-list-faqs)
- DSA Article 30 trader-traceability obligation applies to online marketplaces — covered in platform-responsibility analysis — [Columbia Platform Responsibility in EU](https://resolve.cambridge.org/core/services/aop-cambridge-core/content/view/AA3D55C57B0F6A7C18F5CAEF25146557/9781009438629c3_20-40.pdf/platform-responsibility-in-the-european-union.pdf)

### Inferences
- Multi-tenant SMM SaaS running tenant billing itself acts as a payment facilitator for card-network purposes. If tenants dispute to end users, the card scheme chases the SaaS merchant-of-record, cascading KYC/AML duties downward.
- Pure licensing model (software only, tenant brings their own processor) shields the SaaS from this cascade — this is why PerfectPanel sells software, not SaaS tenancy with payments.

### Gaps
- No specific FinCEN or FCA guidance addressing SMM platform category.

---

## Sanctions — Russia / CIS Exposure

### Takeaway
A US or EU founder cannot lawfully source panel software from OFAC-designated CIS entities. The June 2024 OFAC determinations (EO 14071) restrict US persons from providing IT consultancy/support/SaaS "for enterprise management and design/manufacturing software" to Russia — SMM panel software is not clearly inside that definition but using Russia-origin SaaS tooling is restricted by BIS SaaS rules (effective Sep 12, 2024). Competing *against* Russian panel operators is allowed; *buying from* them (PerfectPanel licensing) carries risk if the licensor or beneficial owner becomes SDN.

### Cited Findings
- OFAC EO 14071 determination June 2024: US persons barred from IT consultancy/design, IT support, and SaaS cloud for enterprise-management and design/manufacturing software to Russia — [Lowenstein client alert](https://www.lowenstein.com/news-insights/publications/client-alerts/new-prohibitions-on-providing-saas-services-to-russia-global-trade); [Wiley Rein alert](https://www.wiley.law/alert-New-US-Sanctions-and-Export-Controls-on-Russia-Target-Foreign-Financial-Institutions-Business-Software-Critical-Industries)
- OFAC cloud-based services definition explicitly includes SaaS — [OFAC FAQs](https://ofac.treasury.gov/faqs/1186)
- Internet access and DNS carve-outs preserved — [OFAC FAQs](https://ofac.treasury.gov/faqs/1188)
- BIS Commerce SaaS restriction effective Sep 12, 2024 — [Lowenstein PDF](https://lowenstein.com/media/g2kevmd3/20240802-gtns-new-prohibitions-on-providing-saas-services-to-russia.pdf)
- June 2024 OFAC action added 300+ SDNs — [Treasury press release](https://home.treasury.gov/news/press-releases/jy2404)
- Russian IT SMEs are being hit by subsequent action rounds — [Intellinews](https://www.intellinews.com/russian-it-sector-hit-by-latest-round-of-us-sanctions-smes-in-the-front-line-343558/)

### Inferences
- PerfectPanel (Russia/CIS origin, per user-provided context) is not confirmed on OFAC SDN in this research, but a US founder licensing from CIS-based entity needs: (a) OFAC screening of the licensor, (b) OFAC screening of all CIS-domiciled tenants, (c) sanctions-compliance clause in tenant ToS. One SDN event on the licensor would freeze the whole stack.
- EU founder: EU 12th sanctions package has analogous IT-services restrictions; same posture required.

### Gaps
- Could not verify PerfectPanel ownership or SDN status in this research.

---

## Active vs. Theoretical Risks (summary matrix)

- **Active now**: Meta civil litigation against operators/resellers (2019–2026 continuous); FTC Rule enforcement (2025 letters, 2026 complaints); card-processor category blocks on Stripe/PayPal/Square/Shopify Payments (continuous); Cloudflare brand-protection trademark takedowns (spiked H2 2025).
- **Active, moderate**: Hosting-provider suspensions via Hetzner/OVH after complaints; chargeback-driven acquirer terminations.
- **Theoretical/unused but plausible**: §230 claim against panel SaaS vendor; CFAA/intentional-interference theory against platform-of-record SaaS; DSA traceability enforcement against SMM marketplace; OFAC SDN of PerfectPanel.
- **Theoretical/unlikely near-term**: Valve/Steam civil suit; YouTube/Google civil suit against operator; TikTok US civil suit.

Sources:
- [Meta Newsroom Oct 2020](https://about.fb.com/news/2020/10/taking-action-against-fake-engagement-and-ad-scams/)
- [Meta Newsroom March 2019](https://about.fb.com/news/2019/03/sale-of-fake-accounts-likes-and-followers/)
- [Meta Newsroom April 2019](https://about.fb.com/news/2019/04/preventing-inauthentic-behavior-on-instagram/)
- [Meta Newsroom March 2022](https://about.fb.com/news/2022/03/taking-action-against-fake-customer-feedback-and-reviews/)
- [Meta Newsroom Feb 2026](https://about.fb.com/news/2026/02/meta-takes-legal-action-against-scam-advertisers/)
- [FTC Fake Reviews Rule announcement](https://www.ftc.gov/news-events/news/press-releases/2024/08/federal-trade-commission-announces-final-rule-banning-fake-reviews-testimonials)
- [FTC Devumi press release](https://www.ftc.gov/news-events/news/press-releases/2019/10/devumi-owner-ceo-settle-ftc-charges-they-sold-fake-indicators-social-media-influence-cosmetics-firm)
- [Devumi TechCrunch](https://techcrunch.com/2019/10/22/ftc-settles-with-devumi-a-company-that-sold-fake-followers-for-2-5m/)
- [DLA Piper FTC 2026 approach](https://www.dlapiper.com/en/insights/publications/2026/07/ftcs-2026-enforcement-approach-to-fake-reviews-takes-shape-takeaways-for-companies)
- [DLA Piper Oct 2026](https://www.dlapiper.com/en/insights/publications/2026/11/ftcs-actions-against-fake-reviews)
- [Crowell FTC Rule client alert](https://www.crowell.com/en/insights/client-alerts/keeping-it-real-ftc-targets-fake-reviews-in-first-consumer-review-rule)
- [Inside Privacy FTC Rule warning letters](https://insideprivacy.com/united-states/federal-trade-commission/ftc-issues-warning-letters-for-violations-of-consumer-reviews-rule/)
- [Venable FTC Rule](https://www.venable.com/insights/publications/2025/12/ftc-signals-heightened-enforcement-of-new)
- [Lowenstein OFAC SaaS alert](https://www.lowenstein.com/news-insights/publications/client-alerts/new-prohibitions-on-providing-saas-services-to-russia-global-trade)
- [Wiley Rein OFAC alert](https://www.wiley.law/alert-New-US-Sanctions-and-Export-Controls-on-Russia-Target-Foreign-Financial-Institutions-Business-Software-Critical-Industries)
- [OFAC FAQ 1186](https://ofac.treasury.gov/faqs/1186); [OFAC FAQ 1188](https://ofac.treasury.gov/faqs/1188)
- [Treasury press release June 2024](https://home.treasury.gov/news/press-releases/jy2404)
- [Stripe Restricted Businesses FAQ](https://support.stripe.com/questions/prohibited-and-restricted-businesses-list-faqs)
- [NOWPayments crypto processor page](https://nowpayments.io/crypto-payment-processor)
- [CoinGape NOWPayments review](https://coingape.com/nowpayments-review/)
- [CCBill merchants](https://ccbill.com/merchants)
- [Braintree/Visa dispute monitoring](https://developer.paypal.com/braintree/articles/risk-and-security/card-brand-monitoring-programs/visa-programs/visa-dispute-monitoring-program)
- [Moneris chargeback program thresholds](https://www.moneris.com/-/media/files/downloadable_guides/visa-and-mastercard-fraud-and-chargeback-program-thresholds.pdf)
- [Clearhaus Visa fraud rules](https://www.clearhaus.com/blog/visa-fraud-rules-updated-thresholds)
- [Visa Verifi high-risk](https://verifi.review.visa.com/in-the-news/are-you-a-high-risk-business.html)
- [Primer Payments Unfiltered 014](https://www.primer.io/blog/payments-unfiltered-episode-014)
- [Twitch suit PCWorld](https://www.pcworld.com/article/415302/twitch-fights-view-inflating-bot-makers-with-lawsuit.html)
- [Meta vs. Holper default judgment, The Register](https://www.theregister.com/offbeat/2022/11/28/metas-default-judgement-against-alleged-insta-likes-seller/)
- [Cloudflare abuse](https://www.cloudflare.com/abuse/copyright/)
- [Cloudflare 1H 2025 Transparency Report](https://cf-assets.www.cloudflare.com/slt3lc6tev37/5DiewkfYlBVgef9zHC00ib/42d5fadccefce6be832b0d7cdfe7d26c/1H_2025_Cloudflare-s_Transparency_Report_Abuse_V3.pdf)
- [Hetzner DSA page](https://hetzner.com/legal/digital-services-act)
- [Columbia Global Freedom of Expression — Commonwealth v. Meta](https://globalfreedomofexpression.columbia.edu/cases/commonwealth-v-meta/)
- [Fortune AI chatbot §230](https://fortune.com/2025/10/08/ai-chatbot-section-230-meta-social-media-legal-shield-no-protection/)
- [YouTube Fake Engagement policy](https://support.google.com/youtube/answer/3399767?hl=en)
- [StratCom CoE Manipulation for Sale](https://stratcomcoe.org/publications/social-media-manipulation-for-sale-experiment-on-platform-capabilities-to-detect-and-counter-inauthentic-social-media-engagement/311/)
- [Weizenbaum DSA risk paper](https://ojs.weizenbaum-institut.de/index.php/wjds/article/view/5_2_6/199)
- [Uniwide Seychelles guide](https://www.uniwide.com/seychelles-company-formation-the-ultimate-guide/)
- [Savory & Partners offshore 2026](https://www.savoryandpartners.com/blog/best-countries-offshore-company-formation)
- [Cyprus Mail Seychelles 2026](https://cyprus-mail.com/2026/10/30/what-online-founders-should-know-before-choosing-a-seychelles-company)
