# Implementation Plan & Engineering Spec — Mahalla

> **Methodology:** Superpowers (`writing-plans` + `test-driven-development`) + Matt Pocock (`/to-tickets` vertical slices) + gstack (`/plan-eng-review`)
> **Build Window:** Tuesday, Dec 8 → Sunday, Dec 13, 2026 (11:59 PM EST)
> **Rule:** Zero GenAI calls. Every vertical slice ships with unit/integration verification before moving to the next slice.

## 1. Repository Structure (Fresh Repo)

```text
mahalla-app/
├── src/
│   ├── app/
│   │   ├── layout.tsx                  # Mobile-first shell + 3-tab nav + PWA meta
│   │   ├── page.tsx                    # Tab 1: Janazah Radar
│   │   ├── janazah/[id]/page.tsx       # Shareable public Janazah Card (WhatsApp target)
│   │   ├── fitr/page.tsx               # Tab 2: Zakat-ul-Fitr Calculator + Households + LaunchGood
│   │   ├── halal/page.tsx              # Tab 3: Coimbatore Halal Transparency Pilot
│   │   ├── login/page.tsx              # Email/Password + 1-click Demo Judge Login
│   │   └── api/
│   │       ├── campaigns/route.ts      # Server-side LaunchGood API proxy + 15m token cache
│   │       └── og/route.tsx            # Dynamic 1200x630 WhatsApp OpenGraph card
│   ├── domain/
│   │   ├── types.ts                    # Strict discriminated unions (from design.md)
│   │   ├── rules.ts                    # Pure functions: halal auto-flag, quorum, fitr math
│   │   └── rules.test.ts               # Vitest unit tests (RED -> GREEN -> REFACTOR)
│   ├── lib/
│   │   ├── supabase/client.ts          # Browser client
│   │   ├── supabase/server.ts          # Server client
│   │   ├── launchgood.ts               # Token cache + GET /campaigns + sample fallback
│   │   └── whatsapp.ts                 # Deterministic WhatsApp share text builder
│   └── components/
│       ├── BottomNav.tsx
│       ├── JanazahCard.tsx
│       ├── JanazahPostModal.tsx
│       ├── MapPicker.tsx               # Dynamic-imported Leaflet (ssr: false)
│       ├── FitrCalculator.tsx
│       ├── HouseholdCard.tsx
│       ├── LaunchGoodStrip.tsx
│       └── HalalSpotCard.tsx
├── supabase/
│   ├── schema.sql                      # Tables, triggers, RLS policies
│   └── seed.sql                        # Pre-seeded Coimbatore + global demo data
├── public/
│   └── manifest.json                   # PWA manifest
└── vitest.config.ts
```

## 2. Database Schema, Triggers & RLS (`supabase/schema.sql`)

Run this directly in the Supabase SQL Editor on Day 1. Core business invariants (2-person Janazah confirmation and pork/alcohol auto-disqualification) are enforced at the database layer so no client bug can bypass them.

```sql
-- 1. JANAZAHS
create table public.janazahs (
  id uuid primary key default gen_random_uuid(),
  deceased_name text not null check (char_length(deceased_name) between 2 and 120),
  mosque_name text not null,
  locality text not null,
  lat double precision not null,
  lng double precision not null,
  salah_anchor text not null check (
    salah_anchor in ('after_fajr','after_dhuhr','after_asr','after_maghrib','after_isha','fixed_time')
  ),
  prayer_time timestamptz not null,
  poster_url text,
  status text not null default 'reported' check (
    status in ('reported','confirmed','mosque_verified')
  ),
  attending_count int not null default 0,
  confirmations_count int not null default 0,
  created_by uuid references auth.users(id),
  created_at timestamptz not null default now()
);

create table public.janazah_rsvps (
  janazah_id uuid not null references public.janazahs(id) on delete cascade,
  attendee_key text not null, -- anonymous localStorage UUID or auth user ID
  created_at timestamptz not null default now(),
  primary key (janazah_id, attendee_key)
);

create table public.janazah_confirmations (
  janazah_id uuid not null references public.janazahs(id) on delete cascade,
  user_id uuid not null references auth.users(id) on delete cascade,
  created_at timestamptz not null default now(),
  primary key (janazah_id, user_id)
);

-- Auto-increment confirmations and upgrade status at >= 2
create or replace function public.sync_janazah_confirmation() returns trigger as $$
begin
  update public.janazahs
  set
    confirmations_count = (select count(*) from public.janazah_confirmations where janazah_id = new.janazah_id),
    status = case
      when status = 'mosque_verified' then 'mosque_verified'
      when (select count(*) from public.janazah_confirmations where janazah_id = new.janazah_id) >= 2 then 'confirmed'
      else 'reported'
    end
  where id = new.janazah_id;
  return new;
end;
$$ language plpgsql security definer;

create trigger trg_janazah_confirm
after insert on public.janazah_confirmations
for each row execute function public.sync_janazah_confirmation();

-- 2. ZAKAT-UL-FITR ANONYMOUS HOUSEHOLDS (No recipient PII!)
create table public.fitr_households (
  id uuid primary key default gen_random_uuid(),
  anonymous_code text not null unique, -- e.g. 'CBE-04'
  locality text not null,
  family_size int not null check (family_size between 1 and 20),
  need_category text not null check (
    need_category in ('ration_kit','zakat_ul_fitr_cash','medical_aid','rent_relief')
  ),
  amount_needed_inr int not null check (amount_needed_inr > 0),
  amount_pledged_inr int not null default 0 check (amount_pledged_inr >= 0),
  verifier_label text not null,
  status text generated always as (
    case
      when amount_pledged_inr >= amount_needed_inr then 'fulfilled'
      when amount_pledged_inr > 0 then 'partially_funded'
      else 'open'
    end
  ) stored,
  created_by uuid references auth.users(id),
  created_at timestamptz not null default now()
);

create table public.fitr_pledges (
  id uuid primary key default gen_random_uuid(),
  household_id uuid not null references public.fitr_households(id) on delete cascade,
  donor_id uuid not null references auth.users(id),
  amount_inr int not null check (amount_inr > 0),
  created_at timestamptz not null default now()
);

create or replace function public.sync_fitr_pledge() returns trigger as $$
begin
  update public.fitr_households
  set amount_pledged_inr = (
    select coalesce(sum(amount_inr), 0) from public.fitr_pledges where household_id = new.household_id
  )
  where id = new.household_id;
  return new;
end;
$$ language plpgsql security definer;

create trigger trg_fitr_pledge
after insert on public.fitr_pledges
for each row execute function public.sync_fitr_pledge();

-- 3. HALAL TRANSPARENCY PILOT (Auto-disqualifies pork/alcohol!)
create table public.halal_spots (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  locality text not null,
  lat double precision not null,
  lng double precision not null,
  serves_pork boolean not null default false,
  serves_alcohol boolean not null default false,
  menu_proof_url text,
  muslim_owned boolean not null default false,
  cert_body text,
  cert_photo_url text,
  supplier_note text,
  status text generated always as (
    case
      when serves_pork or serves_alcohol then 'not_halal'
      when cert_photo_url is not null or supplier_note is not null then 'verified_halal'
      when muslim_owned then 'community_reported'
      else 'unverified'
    end
  ) stored,
  checkins_count int not null default 1,
  last_verified_at timestamptz not null default now(),
  created_by uuid references auth.users(id),
  created_at timestamptz not null default now()
);

-- Enable RLS: Public read on all feeds; authenticated write
alter table public.janazahs enable row level security;
alter table public.janazah_rsvps enable row level security;
alter table public.janazah_confirmations enable row level security;
alter table public.fitr_households enable row level security;
alter table public.fitr_pledges enable row level security;
alter table public.halal_spots enable row level security;

create policy "Public read janazahs" on public.janazahs for select using (true);
create policy "Auth insert janazahs" on public.janazahs for insert with check (auth.uid() is not null);
create policy "Public read rsvps" on public.janazah_rsvps for select using (true);
create policy "Public insert rsvps" on public.janazah_rsvps for insert with check (true);
create policy "Auth confirm janazah" on public.janazah_confirmations for insert with check (auth.uid() = user_id);
create policy "Public read households" on public.fitr_households for select using (true);
create policy "Auth pledge" on public.fitr_pledges for insert with check (auth.uid() = donor_id);
create policy "Public read halal_spots" on public.halal_spots for select using (true);
create policy "Auth insert halal_spots" on public.halal_spots for insert with check (auth.uid() is not null);
```

## 3. LaunchGood API Server Proxy (`/api/campaigns`)

- **Base URL:** `https://api2.launchgood.com`
- **Env Vars (server-only):** `LAUNCHGOOD_CLIENT_ID`, `LAUNCHGOOD_CLIENT_SECRET`
- **Caching:** Cache OAuth bearer token in module memory for 14 minutes (API tokens expire at 15 min).
- **Endpoints Used:**
  - `GET /api/campaigns?mode=sadaqah_jariyah` → proxies `GET /campaigns` filtered for water/food/relief to embed on every Janazah Card.
  - `GET /api/campaigns?mode=zakat` → proxies `GET /campaigns?zakatVerified=true` for Tab 2.
- **Fallback Behavior:** If env vars are unset or upstream returns non-200, return `{ source: 'sample', campaigns: SAMPLE_CAMPAIGNS }` matching the exact LaunchGood schema, with a subtle UI badge so nothing breaks during testing.

## 4. Vertical-Slice Tickets & 5-Day Checklist (`/to-tickets` + `/tdd`)

### Day 1 — Tue, Dec 8 (Tonight): Foundation & Domain TDD
- [ ] **T1.1:** Initialize fresh Git repo + Next.js App Router + Tailwind + Vitest + Leaflet (`npx create-next-app@latest`).
- [ ] **T1.2 (TDD):** Write `src/domain/rules.test.ts` first (RED), then implement `src/domain/rules.ts` (GREEN) verifying:
  - `servesPork: true` or `servesAlcohol: true` always outputs `not_halal` even when `muslimOwned: true` or `certPhotoUrl` exists.
  - `confirmationsCount: 2` upgrades `reported` → `confirmed`, while `mosque_verified` never downgrades.
  - `calculateFitrTotal(4, 120) === 480`.
- [ ] **T1.3:** Run `supabase/schema.sql`, configure `.env.local`, create `judge@demo.app` user, and wire 1-click **Demo Judge Login** on `/login`.
- [ ] **T1.4:** Build `BottomNav` + 3-tab shell + `/api/campaigns` LaunchGood proxy with sample fallback.
- **Day 1 Verification:** `npm test` passes; live deployment URL opens cleanly on mobile with 3 working tabs and 1-click judge login.

### Day 2 — Wed, Dec 9: Slice 1 — Janazah Radar (End-to-End)
- [ ] **T2.1:** Build `JanazahCard` with live countdown timer, verification badge, 40/100 Sunnah quorum bar, and `Open in Maps` link.
- [ ] **T2.2:** Build `JanazahPostModal` (15-sec form + dynamic-imported Leaflet `MapPicker` + optional poster upload to Supabase Storage).
- [ ] **T2.3:** Wire anonymous `I'm Attending` toggle (`janazah_rsvps`) and authenticated `Confirm Notice` (`janazah_confirmations` trigger).
- [ ] **T2.4:** Build `/janazah/[id]` public card page + `/api/og` dynamic image + 1-tap `Share to WhatsApp` formatted text + embedded `LaunchGoodStrip` (Sadaqah Jariyah).
- **Day 2 Verification:** Post a Janazah as Demo Judge → open `/janazah/[id]` in incognito → tap `I'm Attending` → confirm count increments → copy WhatsApp share text.

### Day 3 — Thu, Dec 10: Slice 2 — Zakat-ul-Fitr & Downtrodden (End-to-End)
- [ ] **T3.1:** Build `FitrCalculator` (family size stepper + rice/wheat/custom rate + instant total + scholar-check disclaimer).
- [ ] **T3.2:** Build `HouseholdCard` feed reading `fitr_households` (strictly anonymous codes, zero PII) + `Pledge Support` modal writing to `fitr_pledges`.
- [ ] **T3.3:** Build volunteer `+ Add Verified Household` form (authenticated).
- [ ] **T3.4:** Wire `LaunchGoodStrip` (`mode=zakat`) below local households.
- **Day 3 Verification:** Calculate Fitr for 5 people → pledge ₹500 to `#CBE-04` → confirm progress bar and `partially_funded` status update live from Postgres trigger.

### Day 4 — Fri, Dec 11: Slice 3 — Halal Transparency Pilot (Max 4 Hours) + Seed Data
- [ ] **Cut-Line Check (12:00 PM IST):** Confirm Day 2 & Day 3 verification steps pass with zero console errors before starting Tab 3.
- [ ] **T4.1:** Build `HalalSpotCard` with 4-state badges (`Verified Halal`, `Community Reported`, `Unverified`, and red auto-flagged `Not Halal · Serves Alcohol / Pork`).
- [ ] **T4.2:** Build `Halal-Safe Only` vs. `Show All / Flagged` filter toggle + `Still Accurate` check-in + `+ Add Spot` form (with explicit `Serves Pork` and `Serves Alcohol` checkboxes + proof URL).
- [ ] **T4.3:** Write & run `supabase/seed.sql` with realistic sample data: 4 Janazahs (2 active, 1 mosque-verified, 1 past-24h), 5 anonymous Fitr households, and 15 real Coimbatore Halal Pilot spots (including 2 flagged `serves_alcohol` / `serves_pork` examples so judges see the auto-rule in action).
- **Day 4 Verification:** Toggle `Show Flagged` on `/halal` → verify pork/alcohol spots render red `Not Halal` with factual reason pills and stay hidden under `Halal-Safe Only`.

### Day 5 — Sat, Dec 12: Polish, QA & Social Reach
- [ ] **T5.1:** Visual & mobile polish pass (contrast check, 44px tap targets, loading skeletons, empty states, PWA `manifest.json` icons).
- [ ] **T5.2:** Full incognito judge walkthrough (test every button on mobile viewport `390×844` and desktop `1440×900`).
- [ ] **T5.3:** Publish build-in-public demo post on X, LinkedIn, and local WhatsApp groups with the live link (**Best Social Reach**).

### Submission — Sun, Dec 13 (Before 11:59 PM EST / Mon 10:29 AM IST)
- [ ] **T6.1:** Record crisp **3.5-minute demo video** following this beat sheet:
  1. `0:00–0:40` — The Problem: show the India Google Play geo-lock screenshots & WhatsApp chaos.
  2. `0:40–1:45` — Live Demo Tab 1: post a Janazah, confirm it, hit the 40-person quorum bar, copy WhatsApp card, click LaunchGood Sadaqah Jariyah.
  3. `1:45–2:45` — Live Demo Tab 2: Zakat-ul-Fitr calculator, pledge to anonymous `#CBE-04` household, browse LaunchGood Zakat-verified campaigns.
  4. `2:45–3:30` — Live Demo Tab 3: Coimbatore Halal Transparency Pilot, show evidence chips + pork/alcohol auto-disqualification rule, close.
- [ ] **T6.2:** Submit live URL, `judge@demo.app` credentials, demo video, and social reach links on BuildGood, then freeze the deployment until winners are announced.
