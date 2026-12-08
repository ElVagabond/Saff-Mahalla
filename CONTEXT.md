# Saff Mahalla project context

Mahalla is a mobile-first neighborhood care PWA for the BuildGood Ramadan Buildathon. The planned stack is Next.js, Supabase, and Leaflet. The app uses deterministic rules and has zero runtime GenAI dependencies.

Janazah Radar and Zakat-ul-Fitr matching are the core MVP. The Coimbatore Halal Transparency Pilot is time-boxed to four hours. The product plan specifies a read-only pilot if the two core flows miss the cut gate. LaunchGood campaigns are fetched by a server-side proxy with a visibly labeled sample fallback.

| Document | Use |
| --- | --- |
| [Product and architecture plan](plan.md) | Scope, architecture decisions, cut gate, judge acceptance criteria, and decision history |
| [Domain and design specification](design.md) | Domain terms and types, screen design, accessibility, and visual checks |
| [Implementation draft](implementation.md) | Proposed schema, API integration, build sequence, and demo checklist |
| [Repository README](README.md) | Pinned gstack setup and development workflow |

## Engineering review · 8 December 2026

The review compared the three supplied documents across architecture, implementation, test coverage, and performance. The source documents retain their original text. Treat the SQL and checklist as drafts until the build blockers below are resolved. The repository contains planning documents and tooling instructions at this stage. There was no app, database migration, or live LaunchGood integration to exercise.

| Priority | Finding | Verification to add |
| --- | --- | --- |
| Build blocker | [ADR-06](plan.md#3-architectural-decision-records-adrs) requires menu evidence or two confirmations before publishing a Halal disqualification. The [domain rule](design.md#pure-domain-invariants-unit-tested-first-via-matt-pocock-tdd) and [draft schema](implementation.md#2-database-schema-triggers--rls-supabaseschemasql) classify directly from the flags. The draft also omits the evidence check-in model described in the plan. Keep the pilot read-only if evidence-backed moderation cannot fit the time box. | Verify that an uncorroborated claim stays pending, qualifying evidence updates the correct reason, and a read-only pilot uses reviewed or clearly labeled synthetic examples. |
| Build blocker | [Janazah verification](plan.md#3-architectural-decision-records-adrs) depends on mosque representative status or two distinct confirmations. The [draft schema](implementation.md#2-database-schema-triggers--rls-supabaseschemasql) does not define the trusted source for mosque representative status. Its confirmation key also makes the shared judge account insufficient to complete the verification walkthrough on its own. Define the role assignment and use distinct demo identities or a seeded first confirmation. | Exercise reported, confirmed, and mosque-verified paths using fixtures. Verify repeat confirmation is counted once and concurrent confirmations produce the expected final count. |
| Build blocker | [The Janazah slice](implementation.md#day-2--wed-dec-9-slice-1--janazah-radar-end-to-end) promises a reversible anonymous RSVP and live count. The [draft schema](implementation.md#2-database-schema-triggers--rls-supabaseschemasql) lists RSVP inserts and reads but omits cancellation and attendance count maintenance. Compare a scoped server operation that returns aggregate counts with a database-backed RSVP operation that maintains the counter. Settle the ownership and counting semantics before wiring the toggle. | Run add, retry, remove, and simultaneous RSVP cases and verify the public card shows the resulting aggregate. |
| Before public demo | [Fitr cards](design.md#tab-2--zakat-ul-fitr--downtrodden-fitr) promise volunteer-vouched anonymous households. [The implementation draft](implementation.md#day-3--thu-dec-10-slice-2--zakat-ul-fitr--downtrodden-end-to-end) includes an authenticated volunteer intake flow, but its schema does not specify a corresponding role or write path. The progress language also needs to distinguish a pledge from received support. | Verify volunteer-only intake, anonymous public cards, and pledge progress without implying money was received. Use checked numeric inputs and test retries. |
| Before public demo | [The LaunchGood proxy](implementation.md#3-launchgood-api-server-proxy-apicampaigns) specifies labeled sample fallback. Timeout behavior, parallel token refresh, and the live response contract are still open. | Verify both modes with fixtures for live success, missing configuration, timeout, malformed response, and upstream errors. In the live integration, confirm how cache refresh behaves under simultaneous requests. |

### First end-to-end pass once the app exists

1. In a clean mobile session, open a public Janazah link, RSVP and undo it, complete the confirmation walkthrough, and check the WhatsApp share preview.
2. Calculate Fitr for four people at ₹120 per person, submit a demo pledge, and verify the anonymous card and fallback badge.
3. If the pilot ships, compare the default filter with flagged listings and check the supporting evidence. Repeat the walkthrough at the mobile and desktop widths in the implementation draft.
