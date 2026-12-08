# Product & Architecture Plan — Mahalla (BuildGood Ramadan Buildathon 2026)

> **Compiled Truth** *(gbrain Layer 1 — current canonical state; append-only timeline below)*
> **Status:** Scope Locked · Fresh Repo Required · Non-GenAI Build
> **Target Event:** [BuildGood Ramadan Global Buildathon 2026](https://build.launchgood.com/guide) (Dec 7–13, 2026)
> **Submission Deadline:** Sunday, December 13, 2026 at 11:59 PM EST *(Monday, December 14 at 10:29 AM IST)*
> **Track:** **Social Good** (Primary) · Bonus Targets: **Best Design** & **Best Social Reach**

## 1. Problem & Verified Market Gap (gstack `/office-hours`)

1. **Geo-Locked Native Competitors:** Existing Janazah alert apps on Google Play—such as [Janaza: Funeral Prayer Alerts](https://play.google.com/store/apps/details?id=com.cdm.janaza&hl=en_IN) (France/EU-focused) and [Janaza Online](https://play.google.com/store/apps/details?id=com.janazaonline.janazaui&hl=en_SG) (US-focused)—display *"This item is not available in your country"* in India, leaving 200M+ Muslims without a working neighborhood alert tool. Both also gate access behind a Play Store install and account wall.
2. **WhatsApp Chaos for Urgent Collective Obligations:** In India and South Asia, burials happen within hours (anchored to the next salah: *Asr*, *Maghrib*, *Isha*). Notices circulate as unsearchable WhatsApp forwards where prayer-time updates get buried under condolence replies.
3. **Last-Minute Zakat-ul-Fitr Friction:** Every Ramadan, families scramble in the final 48–72 hours before Eid prayer to calculate local *saa'* staple-food rates (rice/wheat in INR) and route Zakat-ul-Fitr to genuinely eligible local households without violating recipient dignity.
4. **Local Halal Ambiguity (Pilot):** Without a unified Halal registry in India, Muslims routinely hesitate over local eateries and butcher shops—especially around pork/alcohol cross-service and unverified claims.

## 2. Product Wedge & Non-GenAI Scope Lock

**One-Sentence Pitch:** *A borderless, zero-install neighborhood care PWA that unifies live Janazah alerts, dignified Zakat-ul-Fitr matching, and a fact-backed local Halal transparency pilot—with zero GenAI dependencies and zero app-store geo-locks.*

| Module | Role in MVP | BuildGood Rubric Alignment |
| :--- | :--- | :--- |
| **[[JanazahRadar]]** (Tab 1) | Core Primary | **Useful + Best Social Reach:** 15-second structured post → live card with salah countdown, OpenStreetMap pin, anonymous 40/100-person Sunnah attendance bar, 2-person confirmation, WhatsApp share card, and LaunchGood Sadaqah Jariyah strip. |
| **[[FitrMatcher]]** (Tab 2) | Core Primary | **Social Good Track Core:** Local staple-food *saa'* calculator (pure math) + dignified anonymous household need cards vouched by local volunteers + live Zakat-verified campaigns via **[[LaunchGoodAPI]]**. |
| **[[HalalPilot]]** (Tab 3) | Time-Boxed Beta (Max 4h) | **Creative + Local Utility:** 15–20 pre-seeded Coimbatore spots with objective evidence chips and an automatic `Not Halal` disqualification rule when pork or alcohol service is confirmed. |

## 3. Architectural Decision Records (ADRs)

| ID | Decision | Rationale | Trade-Off Accepted |
| :--- | :--- | :--- | :--- |
| **ADR-01** | **Fresh Git Repo & New Brand (`Mahalla`)** | BuildGood FAQ disqualifies pre-existing apps/businesses for finalists. Starting fresh avoids any conflict with prior work. | Cannot reuse existing deployed database or legacy code. |
| **ADR-02** | **Zero GenAI / Pure Deterministic Stack** | Faster, 100% reliable in live judge testing, zero LLM latency/cost/hallucination risk. Structured 15-sec forms replace AI WhatsApp parsing. | Users manually enter 5 short fields instead of pasting raw WhatsApp text. |
| **ADR-03** | **Borderless Mobile-First PWA (Next.js + Supabase + Leaflet)** | Instant public URL for judges, zero Play Store geo-locks, zero Google Maps billing friction, free 1-month Replit Core hosting perk. | Web Push on iOS requires "Add to Home Screen"; core viral loop relies on WhatsApp Share + live URLs. |
| **ADR-04** | **Open Intake + Tiered Verification ([[VerificationEngine]])** | Solves cold-start immediately: anyone can post (`reported`), 2 local confirmations auto-upgrade to `confirmed`, masjid reps post as `mosque_verified`. | Unverified notices appear briefly with an explicit amber badge until confirmed. |
| **ADR-05** | **Dignity-First Anonymous Fitr Households** | Publicly exposing needy families' names, phone numbers, or photos violates Islamic adab and privacy. Households appear only as codes (`#CBE-04`) vouched by a named local volunteer/mahalla. | Donors coordinate fulfillment via the verifier contact/UPI or LaunchGood fallback rather than directly messaging recipients. |
| **ADR-06** | **Fact-Driven Auto-Disqualification in [[HalalPilot]]** | Subjective "Haram" labels invite competitor trolling and defamation risk. Instead, confirmed `serves_pork = true` or `serves_alcohol = true` (backed by menu proof or 2 confirmations) deterministically sets `status = 'not_halal'` and displays the exact factual reason pill. | Requires at least one proof link/photo or 2 confirmations before triggering `not_halal`. |
| **ADR-07** | **Server-Side [[LaunchGoodAPI]] Proxy + Sample Fallback** | LaunchGood API tokens expire every 15 minutes and secrets must never touch the browser. Caching tokens server-side with a clearly labeled sample fallback ensures the demo never breaks if API credentials are pending. | Sample fallback must be visibly badged until live credentials are added. |

## 4. Knowledge Graph & Module Links (gbrain Index)

- **[[JanazahRadar]]** → reads/writes `janazahs`, `janazah_rsvps`, `janazah_confirmations` → embeds **[[LaunchGoodAPI]]** (Sadaqah Jariyah campaigns) → shares via **[[WhatsAppShareLoop]]**.
- **[[FitrMatcher]]** → reads/writes `fitr_households`, `fitr_pledges` → computes *saa'* deterministically → embeds **[[LaunchGoodAPI]]** (`zakatVerified=true`).
- **[[HalalPilot]]** → reads/writes `halal_spots`, `halal_checkins` → enforces **ADR-06** (`serves_pork || serves_alcohol => not_halal`) via Postgres trigger.
- **[[DemoJudgeFlow]]** → 1-click `judge@demo.app` login → pre-seeded Coimbatore + global sample records across all 3 tabs so judges experience a living app in under 30 seconds.

## 5. Kill / Cut Line & Falsifiable Success Criteria (gstack `/office-hours`)

- **Hard Cut Gate (Friday, Dec 11 at 12:00 PM IST):** If **[[JanazahRadar]]** or **[[FitrMatcher]]** has any broken core flow (post, confirm, RSVP, pledge, LaunchGood feed), **freeze [[HalalPilot]] as a read-only 10-spot preview** immediately. Never sacrifice core reliability for the pilot tab.
- **Success Test (Saturday, Dec 12 at 8:00 PM IST):** A fresh incognito browser user can (1) log in with 1 click as the Demo Judge, (2) post a Janazah, confirm it, RSVP, and copy a WhatsApp share card in `< 60s`, (3) calculate Zakat-ul-Fitr for a family of 4, pledge to an anonymous household, and browse Zakat-verified LaunchGood campaigns in `< 60s`, and (4) toggle the Halal Pilot filter and watch a `serves_alcohol = true` spot auto-flag as `Not Halal`.

## 6. Append-Only Decision Timeline (gbrain Log)

- **2026-12-08 (15:19 IST):** Initial brainstorm compared Wear OS Dhikr app vs. Janazah Alert app against BuildGood Dec 7–13 rubric. Dropped Wear OS Dhikr due to live-URL judge testing friction and low differentiation.
- **2026-12-08 (15:27 IST):** Live Google Play verification confirmed both *Janaza: Funeral Prayer Alerts* and *Janaza Online* are geo-blocked ("Not available in your country") in India—locking the borderless web/PWA wedge.
- **2026-12-08 (15:30 IST):** Checked BuildGood partner APIs (Quran Foundation API + LaunchGood API); locked a 100% non-GenAI build constraint.
- **2026-12-08 (15:58 IST):** Scoped unified 3-tab product: Tab 1 Janazah Radar + Tab 2 Zakat-ul-Fitr & Downtrodden + Tab 3 time-boxed Coimbatore Halal Transparency Pilot.
- **2026-12-08 (17:37 IST):** Locked ADR-06: any shop confirmed serving pork or alcohol is automatically classified as `not_halal` by default, paired with verifiable menu-fact proof pills.
