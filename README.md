# Bayan Specialty Hospital

> **Fictional.** Bayan Specialty Hospital is an invented UAE-style specialty hospital. Any resemblance to a real provider is coincidental.
>
> This repository is the canonical demo fixture for the **MAQ Technologies AI Voice Receptionist** self-serve SaaS. It serves two purposes:
>
> 1. A representative target the SaaS scraper points at when validating the wizard's repo-input path.
> 2. The starting template for the Phase B bi-directional editor — content is wrapped in `<!-- maq:section -->` markers so the SaaS can splice generated updates without touching layout.

## What's in this repo

| File | Purpose |
|---|---|
| `index.html` | The complete single-page hospital site. Tailwind via CDN. ~33 KB of content. Contains 18 specialties, 6 consultants, 6 health packages, 15 insurance partners, 5 accreditations, 8 languages, 3 locations, leadership, footer. |
| `package.json` | Tiny — just an `npm run serve` script (uses `npx serve .`). No build step. |
| `LICENSE` | MIT. |
| `.gitignore` | Node + editor + OS noise. |

## Local preview

```bash
# Option 1 — serve over HTTP (recommended; SPA-friendly origin)
npm run serve         # uses npx serve . on port 3000

# Option 2 — open the file directly
start index.html      # Windows
open index.html       # macOS
xdg-open index.html   # Linux
```

The site is fully static. No build, no dependencies. Tailwind comes from `https://cdn.tailwindcss.com` at runtime.

## How this connects to the MAQ SaaS

### Today — read-only roundtrip

1. Start the MAQ iyaada-platform locally (`docker compose up -d`, `pnpm dev` in `apps/web`).
2. Open http://localhost:3002/get-started in your browser.
3. Paste either:
   - The **deployed URL** of this site (Vercel/Netlify/your hosting), OR
   - The **repo path**: `OdaiAlabsi02/bayan-specialty-hospital`
4. The wizard scrapes (Playwright on the URL, GitHub API on the repo path), extracts a structured `BusinessProfile`, and auto-generates an AI receptionist tuned for Bayan — categorised as `clinic`, with `service_needed` + `preferred_time` lead-capture fields, "always offer human handoff" stance, professional brand voice.
5. Click "Start a demo call →" to talk to the live agent. Calls cap at 6 minutes; transcripts persist to the iyaada-platform's `services/voice/.calls/` folder.

### Tomorrow — bi-directional editing (Phase B, in design)

The `<!-- maq:section-name -->` HTML comments in `index.html` define edit-boundaries:

```html
<!-- maq:hero -->
... content the SaaS dashboard can rewrite ...
<!-- /maq:hero -->
```

Phase B of the SaaS roadmap (in [`ok-lets-start-agile-summit.md`](https://github.com/OdaiAlabsi02) — internal) will let Bayan staff edit content from the MAQ dashboard. Edits land as commits or PRs on this repo via a GitHub App install. The HTML outside the markers is the customer's untouched template — layout, styling, branding stay theirs.

## Stack

Plain HTML + Tailwind CDN. Deliberately not a framework — most SMB customers ship static sites, and the SaaS scraper handles rendered HTML perfectly via Playwright. Adding Next.js or Astro would be optimising for the wrong customer.

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

Bayan Specialty Hospital is fictional. Phone numbers, doctor names, packages, prices, and accreditation statements are invented for demonstration purposes. **Do not use this content as a basis for medical decisions, insurance claims, or contractual relationships.**
