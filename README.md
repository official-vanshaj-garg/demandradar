<div align="center">

# 📡 DemandRadar

</div>

**Status: functional local prototype under development.** DemandRadar explores hyperlocal demand in Bengaluru. The goal is to help entrepreneurs investigate what a neighborhood is missing.

For example, a student might report that they need a quiet place to study after 9 pm. DemandRadar turns that description into a card, places it on a map and groups it with similar reports. A founder can inspect those reports to decide what to investigate next. Whether nearby study spaces already meet the need, or students would pay for one, still requires research.

## Run locally

Install [Bun](https://bun.sh/), then clone the repository and start the development server. If you already have a checkout, start with `bun install` in the repository root.

```bash
git clone https://github.com/official-vanshaj-garg/demandradar.git
cd demandradar
bun install --frozen-lockfile
bun run dev
```

The default SVG map and local classifier need no environment file or provider credentials. For an explicit local configuration, copy [`.env.example`](.env.example) to `.env.local` if you don't already have one, keep `VITE_DEMANDRADAR_MAP_PROVIDER=svg` and restart Vite. Keep `.env.local` out of Git. Values exposed through `VITE_*` are public to the browser.

Open the URL printed by Vite (normally [http://localhost:8080](http://localhost:8080)). **Use fictional examples only.** Avoid personal details in the description and landmark. Browser geolocation is optional.

## Explore the prototype

- **`/report`**: Describe a need, choose a Bengaluru area, preview a Demand Card and submit it in this browser.
- **`/dashboard`**: Browse cards, inspect the area and category breakdown, and toggle local support with “I need this too”.
- **`/map`**: Filter markers by category and minimum urgency. Select a marker to inspect the report.
- **`/insights`**: Open a cluster to read its member summaries and compare illustrative opportunity scores.

These views share the same [report model](src/domain/demand/types.ts). The [store](src/lib/data/store.ts) combines [sample reports](src/lib/data/seed.ts) with reports saved in this browser. There is no shared report database, account system or live community feed.

## How it works

### From description to card

The [classifier](src/lib/ai/mockClassifier.ts) uses deterministic keywords, rules and templates. It suggests a category, urgency, affected group, actor and action. No remote AI service runs, and the app does not send reports to the suggested actor. Strength, confidence and estimated similar-report counts are heuristic outputs. They do not establish that anyone else reported the need.

The [report form](src/routes/report.tsx) gives the classifier text and an area or landmark label. The app resolves the location separately through [`resolveLocation()`](src/lib/location/resolveLocation.ts). The selected area supplies the canonical label. Manual pins use an offset from the area center based on the report ID. Optional GPS coordinates bypass that offset. The [Bengaluru resolver](src/lib/location/providers/internalBengaluru.ts) rounds coordinates to three decimal places. The classifier does not supply or overwrite those coordinates.

### Map and deployment status

The [map view model](src/lib/map/buildDemandMapViewModel.ts) prepares markers, area counts and labels for the [renderer](src/components/map/renderers/DemandMapRendererBoundary.tsx). The default SVG map is schematic. Hotspots and labels use fixed positions that can differ from projected marker locations.

An optional Mappls renderer exists, but live operation and account entitlement are unverified. The [demo content security policy](src/lib/securityHeaders.ts) blocks the external SDK. Use SVG for the demo.

The app uses React, TypeScript, TanStack Start, Vite and Tailwind CSS. The [Worker entry point](src/server.ts) handles server-rendered responses and applies the demo headers. To preview the SVG build locally, run `bun run build` followed by `bunx wrangler dev --local` as described in the [Worker preview instructions](docs/PUBLIC_DEMO_DEPLOYMENT.md#local-worker-preview). A public deployment and production performance have not been verified.

### How to read the scores

[Clustering](src/lib/clustering/buildDemandClusters.ts) compares normalized descriptions within the same area and category. A candidate must match every existing member. For non-exact matches, two descriptions must share at least two tokens, including one meaningful token, and reach either 0.42 Jaccard similarity or 0.75 containment. Cluster IDs depend on the area, category and sorted member IDs.

[Insights](src/lib/analytics/buildInsightsViewModel.ts) shows up to six clusters with at least two reports. It rounds each cluster's average signal strength, then ranks by that average multiplied by the report count. The first four receive a separate display score:

```text
score = min(100, round(0.6 * roundedAverageStrength + 8 * reportCount))
```

**Report count is not a count of independent contributors.** Two identical submissions from one browser can form a cluster. Sample and local reports can also cluster together. Support clicks do not enter the formula. The score measures neither local supply nor commercial viability.

## Privacy and storage limits

- The classifier masks some email, phone and long-number patterns in the description. The landmark can appear in generated text and saved records without those checks. A `Privacy: clean` label does not guarantee that personal information is absent. Rounded coordinates can still reveal a location.
- The [local repository](src/lib/data/localDemandRepository.ts) uses browser `localStorage` for reports, support and a local session identifier. Data does not sync between browsers. Clearing site data removes local changes.
- A failed save can still show a success screen. A failed or malformed read followed by a write can overwrite existing records. Support updates across storage keys use best-effort rollback and can be partially applied. Do not rely on the prototype as the only copy of important information.

## Tests and validation

Run both commands from the repository root:

```bash
bun test
bun run validate
```

`bun test` discovers the full [test suite](tests), including classifier, storage, clustering, analytics and header tests. `bun run validate` runs the formatting check, lint, TypeScript and production build separately from the tests.

On pull requests targeting `main` and pushes to `main`, [GitHub Actions](.github/workflows/ci.yml) runs `bun test` after the frozen install in the required `Build` job, followed by the four validation steps. A nonzero test exit fails the job.

See [engineering decisions](docs/DECISIONS.md) for the reasoning behind these boundaries.

---

## 👤 Author & Contact

**Vanshaj Garg**

- **Email:** [official.vanshaj.garg@gmail.com](mailto:official.vanshaj.garg@gmail.com)
- **GitHub:** [@official-vanshaj-garg](https://github.com/official-vanshaj-garg)
- **Repository:** [https://github.com/official-vanshaj-garg/demandradar](https://github.com/official-vanshaj-garg/demandradar)

---

<div align="center">

**Built with pride by [Vanshaj Garg](mailto:official.vanshaj.garg@gmail.com) • Crafted with precision for Bengaluru • Built for Hyperlocal India**

[Back to Top ↑](#-demandradar)

</div>
