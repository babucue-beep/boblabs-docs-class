# BobLabs — Behind-the-Scenes Documentary Class
## Voiceover Narration Scripts (`step-1.mp3` → `step-6.mp3`)

> **Voice recommendation:** Natural female Indian English (`en-IN`) voice, warm documentary pacing (~145–155 words/min), crisp pauses between sentences.
> **Output folder:** Export each track to `docs-class/audio/step-1.mp3` through `docs-class/audio/step-6.mp3`.
> **Auto-fallback:** When `docs-class/index.html` is opened before these MP3s exist, it automatically falls back to browser speech synthesis (preferring `en-IN` voices).

---

### `step-1.mp3` — Chapter 1: Planning & Positioning
Welcome behind the scenes of BobLabs — an Applied AI Systems and Document Intelligence Studio built by Ram Bob in Chennai. Before a single React component or API route was written, the project started with disciplined planning. Instead of scattering brand copy, links, and theme settings across dozens of files, everything lives inside dedicated config modules: `config/site.config.ts`, `config/themes.config.ts`, and `config/why-bob.config.ts`. That single source of truth enforces strict positioning rules: every engagement is custom-scoped with zero public rate cards, private client repositories stay private, and older routes like `/why-us` permanently redirect to `/why-bob` inside `next.config.ts`. The goal was clear from day one — deployed software, not slide decks.

---

### `step-2.mp3` — Chapter 2: Frontend & UI Architecture
Step two is the storefront and interactive workspace. BobLabs runs on Next.js 15.3 with React 19.1, TypeScript 5.8, and Tailwind CSS v4. Instead of heavy component suites, it composes lightweight primitives from Radix UI Dialog and Slot, Lucide icons, Motion animations, `cmdk` command menus, and `minisearch` for instant client-side search. Its signature trick is a five-theme CSS-variable engine in `config/themes.config.ts`, led by Architectural Slate & Cobalt — allowing the entire site and font pairing to switch cleanly without editing individual UI components. Every real route serves a focused job: the Problem Diagnostic hero on `/`, proof and deliverables on `/why-bob`, `/attic`, `/updates`, `/pitch`, `/styleguide`, dynamic case studies under `/projects/[slug]`, and an auto-generated `sitemap.ts`.

---

### `step-3.mp3` — Chapter 3: Backend & AI API Routes
Step three is where plain-English problems turn into structured action plans. Rather than spinning up a separate microservice for the portfolio site, BobLabs uses Next.js App Router API routes right beside the frontend. The first endpoint, `POST /api/diagnose`, validates user input with Zod, generates a readable reference code like `BL-INVOICE-RECEIPT-482`, and calls the Google Gemini REST API using `gemini-2.5-flash` with live Google Search grounding. If the primary model returns a `404` or hits a `429` rate limit, it gracefully falls back to `gemini-3.5-flash-lite`. Before replying, it parses strict JSON with Zod and strips all grounding metadata so internal search queries never leak to the browser. The second endpoint, `/api/briefs`, handles saving and managing client briefs with a constant-time `timingSafeEqual` check on the `x-control-key` header.

---

### `step-4.mp3` — Chapter 4: Database, Content & Storage
Step four handles persistence and knowledge. Client diagnostic briefs flow into Supabase PostgreSQL through `@supabase/supabase-js` using a server-only service role key with `persistSession: false`. Inserts use `upsert` on `ref_id` conflict, so clicking "Save Brief" twice never creates duplicate rows. Editorial pages and project write-ups stay lightweight with `gray-matter` and `next-mdx-remote`, avoiding an unnecessary headless CMS. Across the wider BobLabs portfolio, the same pragmatic storage mindset scales up: Row-Level Security protects student progress in Scholara X, while the Chennai Cadastral Survey Pipeline pairs PostgreSQL and PostGIS spatial geometries with Neo4j lineage graphs.

---

### `step-5.mp3` — Chapter 5: Hosting, Security & Deploy
Step five takes BobLabs from laptop to live internet. The Next.js frontend and serverless API routes deploy directly on Vercel — powering `boblabs-flame.vercel.app` alongside live demos for ClearDeed and Scholara X. Where heavy Python and FastAPI document-extraction pipelines are needed, services run separately on Render so compute stays isolated. Quality checks combine ESLint, TypeScript `tsc --noEmit`, and in sibling builds like Scholara X, Playwright end-to-end tests inside GitHub Actions. Privacy-friendly Umami analytics stay strictly opt-in behind an environment variable. And this documentary class itself is static HTML, ready to host at zero cost on Cloudflare R2 or GitHub Pages.

---

### `step-6.mp3` — Chapter 6: Smart Planning Takeaways
Let's close with the big architectural takeaways you can reuse on any AI project. First, let LLMs extract and propose, while deterministic code — Zod schemas, Pydantic models, SQL rules, and human review — decides what actually saves. Second, keep every secret server-side and compare admin keys in constant time to block timing attacks. Third, always design a graceful fallback path — just like `/api/diagnose` stepping down from `gemini-2.5-flash` to `gemini-3.5-flash-lite` on `404` or `429`. Fourth, build only the infrastructure your stage demands: Next.js routes plus Supabase beat a premature Kubernetes cluster every time. Plan smart, ship clean, and keep full ownership of every line you deploy.
