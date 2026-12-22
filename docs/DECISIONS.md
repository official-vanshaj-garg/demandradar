# DemandRadar Engineering Decisions

## Decision 001 — Startup-first product

DemandRadar is a startup-first product. Hackathon submissions are secondary packaging paths.

## Decision 002 — Product positioning

DemandRadar is not a complaint app.

Positioning:
Google Maps shows what exists. DemandRadar reveals what is missing.

## Decision 003 — Build one layer at a time

We will complete one layer properly before starting the next.

Current plan:

- Layer 0: Product lock
- Layer 1: UI shell audit and cleanup
- Layer 2: DemandRadar domain model
- Layer 3: Local end-to-end core loop
- Layer 4: Supabase/database persistence
- Layer 5: AI Signal Engine
- Layer 6: Clustering + opportunity score
- Layer 7: Dashboard insights
- Layer 8: Deployment + hackathon packaging

## Decision 004 — Lovable UI shell is a starting point only

The paid Lovable-generated UI shell gives us a strong visual foundation, but we will clean and harden the codebase ourselves.

## Decision 005 — No backend, database, or AI in Layer 1

Layer 1 is only for frontend shell cleanup and repo hygiene.

## Decision 006 — Location is app-owned

Location fields must be controlled by app-owned location logic such as resolveLocation().

AI/classify() must never return or overwrite:

- area_label
- location_text
- latitude
- longitude

## Decision 007 — Keep Bun as package manager

We will keep Bun as the package manager for now.

Reason:

- The Lovable-generated project already included bun.lock.
- Installing Bun is a smaller change than migrating to npm.
- The local dev server works with bun run dev.
- Avoiding package-manager migration keeps Layer 1 focused and reduces unnecessary risk before de-Lovable extraction.

## Decision 008 — Map provider config stays app-owned

The active map renderer remains the SVG renderer.

The provider config exists only to protect a future Mappls integration from leaking into routes, domain logic, or the SVG renderer.
Missing, empty, invalid, or unsupported provider config falls back to SVG.

**Mappls SDK loader:**

- Uses the official static-key `access_token` mechanism (`sdk.mappls.com`).
- The browser static key (`VITE_MAPPLS_STATIC_KEY`) must be domain-restricted in the Mappls console.
- Frontend `client_secret` is prohibited.
- SVG remains the strict fallback for all failure paths.
- Real Mappls map rendering has not yet been verified with a valid key.

## Decision 009 — Demand card presentation is app-owned

DemandCard and DemandCardDrawer render from a pure DemandCardViewModel instead of shaping display text directly from DemandReport in JSX.

The ViewModel centralizes card-only presentation details such as display IDs, category metadata, actor labels, affected-group labels, and coordinate text. Interaction state, store methods, analytics, map data, and domain DemandCard remain outside this presentation boundary.

## Decision 010 — Dashboard and insights analytics are app-owned

Dashboard and insights projections are pure app-owned ViewModel boundaries over DemandReport arrays.

They centralize current aggregation, ranking, matrix, cluster, and opportunity-score calculations without adding a backend analytics engine, duplicate-demand similarity, real AI, or provider-specific map logic.

## Decision 011 — Demand clustering is deterministic and conservative

Insights clusters are built by a pure app-owned deterministic clustering boundary before they enter the insights ViewModel.

Clustering stays within the same confirmed area label and demand category, uses lightweight normalized text similarity, and never infers location or exposes individual coordinates. Missing backend analytics, embeddings, vector search, and real AI clustering are intentionally deferred.

The seeded demo intentionally includes a small number of independently worded corroborating reports so conservative clustering is visible without weakening thresholds. Broad area/category coincidence alone is not treated as a cluster.

## Decision 012 — Cluster details are presentation-only

Cluster detail inspection is an analytics presentation layer over existing deterministic clusters.

The clustering engine remains unchanged, and no backend, persistence migration, or cluster deep-linking is added. Cluster detail presentation excludes exact coordinates and exposes only compact member summaries needed for the Insights UI.

## Decision 013 — AI signal engine stays a single local boundary

The existing classify(ClassifyInput) boundary is sufficient while DemandRadar has one local deterministic classifier.

No provider adapter hierarchy is introduced yet. Direct contract tests protect deterministic classification, privacy redaction, and app-owned location isolation; a remote-provider boundary will be reconsidered only when a real second implementation is approved.

## Decision 014 — Browser-local persistence is isolated and untrusted

Browser-local demand persistence is isolated behind a small local repository module.

Persisted reports and upvote state are treated as untrusted data and validated before entering the application. Seed fixtures remain canonical during ID conflicts, duplicate user reports resolve with the newest timestamp winning or the first valid occurrence winning for identical timestamps, and multi-key upvote writes use best-effort rollback on partial failure. No backend-shaped or remote repository abstraction has been introduced; a remote repository will be reconsidered only when remote persistence is approved.

## Decision 015 - Product truth and demo integrity

The current prototype presents `seed-*` records as sample data and all other current reports as saved in the active browser. Sample records start with zero support and a neutral workflow state; visible support is labeled "I need this too" and remains browser-local.

The current classifier and clustering are deterministic. No production AI model, shared public engagement, or live public pilot is claimed. A DemandReport provenance migration is not needed while canonical seed IDs remain the presentation boundary.

## Decision 016 - Public demo deployment stays SSR-first and noindex

Cloudflare Workers is the public-demo host while TanStack Start SSR remains the application runtime. Security and noindex headers are applied at the Worker response boundary.

The public build explicitly uses the SVG renderer. `VITE_*` values are browser-public, generated `dist/server/.dev.vars` is local preview output that must not be manually published, and no database, auth, production AI, or map-provider work is added in this layer.

## Decision 017 - Run unit tests in the required Build check

The existing `Build` job runs `bun test` after the frozen install on pull requests to `main` and pushes to `main`. A failing test fails the required check without changing branch protection.

Keep the test step separate from `bun run validate` so failures are visible in CI. Run both commands locally. The README describes demonstrated prototype behavior and distinguishes it from unverified deployment and commercial claims.
