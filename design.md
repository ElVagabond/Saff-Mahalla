# Domain & UI/UX Design Specification — Mahalla

> **Methodology:** Matt Pocock Skills (`/domain-modeling`, `/grill-me`, `/to-spec`) + **Impeccable** (`pbakaus/impeccable` — OKLCH tokens, surface-mode discipline, anti-slop guardrails, `/audit` & `/polish` loop)
> **Design Goal:** Quiet, high-trust civic craft built to compete for BuildGood's **Best Design** bonus award—distinctive, zero AI slop, and 100% shippable in 5 days.

## 1. Ubiquitous Domain Language & TypeScript Model (Matt Pocock `/domain-modeling`)

Every file, API route, database table, and UI component MUST use these exact domain terms and strict discriminated unions—no loose strings or ambiguous booleans.

```ts
// src/domain/types.ts

export type SalahAnchor =
  | 'after_fajr'
  | 'after_dhuhr'
  | 'after_asr'
  | 'after_maghrib'
  | 'after_isha'
  | 'fixed_time';

export type JanazahVerificationState =
  | { status: 'reported'; confirmationsCount: 0 | 1 }
  | { status: 'confirmed'; confirmationsCount: number } // >= 2
  | { status: 'mosque_verified'; verifiedByLabel: string };

export interface JanazahCard {
  id: string;
  deceasedName: string;
  mosqueName: string;
  locality: string;
  coordinates: { lat: number; lng: number };
  salahAnchor: SalahAnchor;
  prayerTimeIso: string;
  posterUrl?: string;
  verification: JanazahVerificationState;
  attendingCount: number; // Tracks toward 40 / 100 Sunnah quorum
  createdAtIso: string;
}

export type FitrNeedCategory =
  | 'ration_kit'
  | 'zakat_ul_fitr_cash'
  | 'medical_aid'
  | 'rent_relief';

export type FitrHouseholdStatus = 'open' | 'partially_funded' | 'fulfilled';

export interface FitrHousehold {
  id: string;
  anonymousCode: string; // e.g. "CBE-04" — NEVER store/render recipient name or photo
  locality: string;
  familySize: number;
  needCategory: FitrNeedCategory;
  amountNeededInr: number;
  amountPledgedInr: number;
  verifierLabel: string; // e.g. "Verified by Ukkadam Mahalla Volunteer"
  status: FitrHouseholdStatus;
}

// Exhaustive 4-state Halal classification — pork or alcohol ALWAYS forces 'not_halal'
export type HalalClassification =
  | {
      status: 'not_halal';
      reasons: ReadonlyArray<'serves_pork' | 'serves_alcohol'>; // Non-empty
      proofUrl?: string;
      confirmationsCount: number;
    }
  | {
      status: 'verified_halal';
      certBody?: string;
      certPhotoUrl?: string;
      supplierNote?: string;
      muslimOwned: boolean;
      lastVerifiedIso: string;
    }
  | {
      status: 'community_reported';
      muslimOwned: boolean;
      claimNote?: string;
      lastVerifiedIso: string;
    }
  | {
      status: 'unverified';
    };

export interface HalalSpot {
  id: string;
  name: string;
  locality: string;
  coordinates: { lat: number; lng: number };
  servesPork: boolean;
  servesAlcohol: boolean;
  classification: HalalClassification;
  checkinsCount: number;
}
```

### Pure Domain Invariants (Unit-Tested First via Matt Pocock `/tdd`)
1. `deriveHalalClassification(spot)`: If `servesPork || servesAlcohol`, return `{ status: 'not_halal', reasons: [...] }` unconditionally—even if `certPhotoUrl` or `muslimOwned` is true.
2. `deriveJanazahStatus(confirmationsCount, isMosqueRep)`: `isMosqueRep` → `'mosque_verified'`; else `confirmationsCount >= 2` → `'confirmed'`; else `'reported'`.
3. `calculateFitrTotal(familySize, stapleRatePerPerson)`: Pure deterministic integer math (`Math.max(1, familySize) * stapleRatePerPerson`).
4. `computeQuorumProgress(attendingCount)`: Targets `40` first (Sunnah milestone), then expands progress bar to `100` once `>= 40` is reached.

## 2. Stated Point of View & Surface Modes (Impeccable `/shape`)

**Point of View:** *A neighborhood masjid noticeboard elevated into a modern civic instrument.* Solemn, legible in bright sunlight outside a mosque, zero visual noise, and immediately scannable by someone opening a WhatsApp link on a 4G phone.

Impeccable enforces **mode by surface** rather than one uniform "app vibe":

| Surface | Impeccable Mode | Layout & Behavioral Rule |
| :--- | :--- | :--- |
| **Tab 1: Janazah Radar (`/`)** | **Act (Urgent Dispatch)** | Zero hero banner or marketing copy. Active funerals appear immediately above the fold, sorted by soonest prayer time. One primary tap target (`I'm Attending`) + instant map link. |
| **Tab 2: Fitr & Sadaqah (`/fitr`)** | **Decide & Give** | Calm numeric clarity with `tabular-nums`. Calculator sits cleanly above anonymous verified households; no guilt-inducing countdown flashes or cluttered badges. |
| **Tab 3: Halal Pilot (`/halal`)** | **Verify** | Evidence-first scanning. Defaults to **Halal-Safe Only**; toggling **Show Flagged** exposes red `Not Halal` cards with explicit menu-fact pills (`Serves Pork` / `Serves Alcohol`). |
| **Public Card (`/janazah/[id]`)** | **Read & Share** | Single-column, zero-distraction notice card designed for WhatsApp recipients with no login wall. |

## 3. Anti-Slop Guardrails (Impeccable Quality Floor)

Hard rules enforced across every component before shipping:
- **No `Inter` for everything:** Use a deliberate editorial-civic pairing (`Newsreader` + `Instrument Sans` + `IBM Plex Mono`).
- **No nested cards (card-in-card):** Strictly 1 elevation level (`canvas → surface card → subtle 1px hairline divider`). Never wrap a sub-card inside a card.
- **No decorative icon tiles above headings:** No generic rounded-square colored icon boxes sitting above every section title.
- **No gray text on colored fills:** Every tinted status pill uses deep same-hue ink (`>= 7:1` contrast) rather than washed-out gray.
- **No purple-blue gradients, glassmorphism, or neon glow:** Flat, tactile paper-and-ink surfaces only.
- **Concentric radii:** Outer card `rounded-2xl` (`16px`) with `16px` padding → inner controls/badges `rounded-lg` (`8px`).
- **Strict heading hierarchy:** One `h1` per route, sequential `h2` → `h3` with zero skipped levels.
- **Intentional motion only:** 150ms `ease-out` tactile feedback on RSVP/Confirm/Pledge toggles; honor `prefers-reduced-motion: reduce`; zero gratuitous entrance bounces.

## 4. OKLCH Color System & Typography Tokens (Impeccable `/colorize` & `/typeset`)

All tokens defined in `oklch()` with exact hex fallbacks and WCAG `>= 4.5:1` body contrast:

| Role | CSS Token | OKLCH Value | Hex Fallback | Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Canvas** | `--bg-canvas` | `oklch(0.982 0.006 95)` | `#FAF9F5` | Warm parchment-alabaster page ground |
| **Surface** | `--bg-surface` | `oklch(1 0 0)` | `#FFFFFF` | Single-level cards with `1px solid var(--border-subtle)` |
| **Hairline Border** | `--border-subtle` | `oklch(0.905 0.008 95)` | `#E6E3DC` | Card edges & internal section dividers |
| **Primary Ink** | `--ink-primary` | `oklch(0.205 0.015 155)` | `#141C18` | Headings, deceased names, key figures |
| **Muted Ink** | `--ink-muted` | `oklch(0.465 0.014 155)` | `#56615B` | Timestamps, locality captions (canvas/white only) |
| **Masjid Emerald** | `--brand-primary` | `oklch(0.395 0.088 158)` | `#0F5132` | Primary CTAs, active tab, Mosque Verified pill |
| **Verified Ink / Fill** | `--ok-ink` / `--ok-bg` | `oklch(0.38 0.11 150)` / `oklch(0.94 0.04 150)` | `#14532D` / `#DCFCE7` | `confirmed`, `mosque_verified`, `verified_halal` |
| **Pending Ink / Fill** | `--warn-ink` / `--warn-bg` | `oklch(0.44 0.12 68)` / `oklch(0.95 0.05 82)` | `#78350F` / `#FEF3C7` | `reported`, `community_reported`, `partially_funded` |
| **Not Halal Ink / Fill** | `--danger-ink` / `--danger-bg` | `oklch(0.42 0.17 25)` / `oklch(0.94 0.04 22)` | `#991B1B` / `#FEE2E2` | Auto-flagged `not_halal` (`Serves Pork` / `Serves Alcohol`) |
| **Brass Accent** | `--accent-brass` | `oklch(0.64 0.10 82)` | `#A88332` | Subtle hairline accent for Sadaqah Jariyah strip |

### Typographic Hierarchy
- **Display / Editorial Titles:** `Newsreader` (600 weight, tight tracking `-0.015em`) — used for page titles and deceased names on Janazah cards to convey quiet gravity.
- **UI & Body:** `Instrument Sans` (400/500/600) — clean, open apertures for fast mobile scanning.
- **Data & Timers:** `IBM Plex Mono` (`font-variant-numeric: tabular-nums`) — countdowns (`01:42:10`), anonymous household codes (`#CBE-04`), and INR totals (`₹480`).
- **Tap Targets:** Minimum `44px × 44px` on every interactive control; `16px` page gutters; `16px` card padding.

## 5. Screen-by-Screen Card Anatomy (Matt Pocock `/grill-me` Resolved)

### Tab 1 — Janazah Radar (`/`)
1. **Top Utility Bar:** Locality pill switcher (`All`, `Coimbatore`, `Bengaluru`, `Chennai`, `Global`) + solid emerald `+ Post Janazah` button.
2. **Janazah Card (Flat 1-Level Layout):**
   - **Meta Row:** Verification pill (`Mosque Verified` / `Confirmed · 3` / `Pending`) + monospace countdown (`In 1h 42m · After Asr`).
   - **Identity Block:** Deceased name (`Newsreader`, `20px`) + Masjid name & locality + inline `Directions ↗` link.
   - **Sunnah Quorum Strip:** Slim `6px` emerald bar (`28 / 40 attending`, expanding smoothly to `100` once 40 is crossed).
   - **Action Row:** `I'm Attending` (primary toggle) · `Confirm` (increments trust) · `WhatsApp` (1-tap formatted share).
   - **Sadaqah Jariyah Hairline Footer:** Separated by a `1px` top border (not a nested card!) linking to a live LaunchGood water-well/relief campaign (*"Can't attend? Give Sadaqah Jariyah in their name →"*).

### Tab 2 — Zakat-ul-Fitr & Downtrodden (`/fitr`)
1. **Fitr Calculator Surface:** Family size stepper (`-` `4` `+`), staple selector (`Rice ₹120`, `Wheat ₹90`, `Custom`), instant `IBM Plex Mono` total (`₹480`), and 1-line note to confirm local rates with a scholar/masjid.
2. **Anonymous Household Cards:** Code (`#CBE-04`), locality, family size, need tag (`Ration Kit`), verifier provenance line, funded bar (`₹1,000 / ₹1,500`), and `Pledge Support` CTA. Zero recipient PII.
3. **LaunchGood Zakat-Verified List:** Clean rows fetched from `/api/campaigns?mode=zakat` with direct external donate links.

### Tab 3 — Halal Transparency Pilot (`/halal`)
1. **Pilot Bar:** `Pilot · Coimbatore` badge + segmented toggle (`Halal-Safe Only` | `Show All / Flagged`) + `+ Add Spot`.
2. **Halal Spot Card:**
   - **If `not_halal`:** `3px` left danger stripe + bold **`NOT HALAL`** pill + objective reason pills (`Serves Alcohol`, `Serves Pork`) + `Menu Proof ↗` link.
   - **If `verified_halal` / `community_reported`:** Status pill + factual chips (`Muslim-Owned`, `Certificate Photo`, `Zabiha Supplier`, `No Alcohol`, `Checked 2d ago`) + `Still Accurate` 1-tap check-in.

## 6. Impeccable Pre-Ship Review Pass (Day 5 — Sat, Dec 12)

Run these targeted passes on the live build before recording the demo video:
1. **`/impeccable audit` (P0–P3):** Verify WCAG `>= 4.5:1` contrast, keyboard focus rings, `44px` tap targets, and zero horizontal scroll at `390px` mobile width.
2. **`/impeccable quieter`:** Strip any redundant borders, extra shadows, or noisy secondary badges on Janazah cards so the deceased name, prayer time, and directions dominate.
3. **`/impeccable harden`:** Verify empty locality states, expired Janazahs (`> 2h` past prayer time moving to collapsible *"Past 24 Hours — Make Du'a"*), LaunchGood API fallback badge, and WhatsApp `/api/og` preview rendering.
4. **`/impeccable polish`:** Final optical alignment pass on button baselines, `tabular-nums` countdowns, and concentric radii.
