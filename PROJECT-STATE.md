# KamKal Project State
**Maintained by:** Funky3s Designs  
**Last updated:** 2026-04-27  
**Purpose:** Baseline context for KamKal's AI agent. Read this before any planning or ideation session.

---

## Live Products & URLs

| Product | URL | Status |
|---------|-----|--------|
| FRW Site (test) | https://kamkalclient.xyz | ACTIVE — site fixes in progress |
| FRW Site (live) | https://foreverrejuvenation.com | ACTIVE — push after review |
| iSupport Directory (test) | TBD | PENDING — platform choice needed from KamKal |
| AI Sales Outreach System | Internal | ACTIVE — Instantly + GHL + n8n |

---

## In Progress (2026-04-27 Batch)

### FRW Site Fixes — funky3s-dev-frw-fixes branch
- FIX-1: Removed period from "Forever Rejuvenation.Wellness" branding site-wide
- FIX-2: Dead space / spacing audit and CSS fixes
- FIX-4: Product card heights equalized (flexbox fix)
- FIX-6: "More ways to personalize care" section — wired or removed dead links
- FIX-5: Booking calendar investigation — verified Bianca's GHL calendar routing
- FIX-8: Partnerships page built from KamKal mockup, added to nav
- FIX-3: Landing page email opt-in form wired to GHL CRM (landing-page-optin tag)
- FIX-10: Full QA pass at 375px and 768px breakpoints

### iSupport Geocoding Fix
- Scraper FL→PA misresolution fixed
- Address normalization + components=country:US filter added
- Verified against FL test addresses

---

## Blockers — Action Required from KamKal

| Item | Why Funky3s Needs It | Priority |
|------|---------------------|----------|
| **Instantly Campaign UUIDs** — Hot Lead Follow-Up, Warm Outreach, Nurture Sequence | Activates reply monitoring in n8n. Without UUIDs, inbound lead replies are not tracked. | HIGH |
| **Square payment URLs** — $149 / $349 / $699 membership tiers | Wires FRW membership CTAs to payment. Currently blocked. | HIGH |
| **Neurotoxin terminology** — "Wrinkle Relaxers" or alternative? | Must confirm before updating all FRW pages (nav, services, booking, meta tags). | MEDIUM |
| **iSupport platform choice** — Option A, B, C, or D (see below) | Builds the business directory. Cannot start without KamKal decision. | HIGH |

### iSupport Platform Options

| Option | Platform | Timeline | Cost | Best For |
|--------|----------|----------|------|----------|
| **A** | GeoDirectory | 2–3 weeks | $229/yr | Fast launch, proven geo-directory |
| **B** | JetEngine | 4–6 weeks | $86–229/yr | Best long-term flexibility |
| **C** | Directorist | 1–2 weeks | $119/yr | Fastest launch, some scale risk |
| **D** | Custom React | 6–10 weeks | Hosting only | Maximum control, longest timeline |

**Funky3s recommendation:** Option A (GeoDirectory) — best balance of speed and capability for the iSupport use case.

---

## Coming Next (After Blockers Resolved)

- FRW-FIX-7: Membership tier comparison boxes + Square payment CTAs (blocked: Square URLs)
- FRW-FIX-9: Neurotoxin terminology update site-wide (blocked: KamKal approval)
- ISUP-BUILD: iSupport directory platform build (blocked: platform choice)
- FRW Branding Package: Logo + brand assets for Forever Rejuvenation Wellness (Funky3s visual sprint)

---

## Recently Completed (Last 30 Days)

- AI Sales Outreach System: Instantly + GHL integration, lead enrichment pipeline, reply monitoring infrastructure
- KamKal Dashboard: Real-time pipeline metrics, lead tracking, campaign performance
- iSupport Scraper: Business data collection + geocoding (FL geocoding bug now fixed)
- FRW Site Fixes: Full batch (FIX-1 through FIX-10) on funky3s-dev-frw-fixes branch

---

## Open Questions for KamKal

1. **Neurotoxin language** — "Wrinkle Relaxers" or another term? (For FRW services, nav, booking)
2. **iSupport platform** — Which option (A/B/C/D) fits your timeline and budget?
3. **Instantly UUIDs** — Can you locate the Hot Lead Follow-Up, Warm Outreach, and Nurture Sequence campaign UUIDs in your Instantly dashboard?
4. **Square URLs** — Do you have the payment page URLs for the $149/$349/$699 FRW membership tiers?

---

*This file is updated by Funky3s Designs after each sprint batch. For current project questions, reach out to Funky3s directly.*
