# Finca La Uvita — Real Estate Landing Site

![Finca La Uvita](public/HERO%20TK.webp)

Marketing site for **Finca La Uvita** — 100 acres of development land for
sale in Tamarindo, Costa Rica. Ocean views, private well, full permits,
sold direct from the owner with no commissions.

Live: https://ckonrai.com/

## Stack

- **Next.js 14** (App Router) + React 18 + TypeScript
- **Tailwind CSS 4** + shadcn/ui (Radix) components
- **Supabase** — contact/consultation form submissions
- **GSAP + Lenis** — scroll animations and smooth scrolling
- **Embla** carousels

## Development

```bash
npm install
npm run dev        # http://localhost:3000
```

## Build & run

```bash
npm run build
npm start
```

## Environment variables

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase public (anon) key |

## Project layout

- `app/` — pages (home, blog, privacy policy) + SEO files (`sitemap.ts`,
  `robots.ts`, `manifest.ts`)
- `sections/` — landing-page sections (Hero, Properties, Gallery, Services,
  WhyCostaRica, Consultation, FAQ, Stats, Owner…)
- `components/` — shared UI components
- `data/blog.ts` — blog posts content
- `lib/supabase.ts` — Supabase client
- `public/` — images, icons, `llms.txt`

## SEO

The site is built for search: metadata and Open Graph in `app/layout.tsx`,
sitemap and robots routes, `llms.txt`, and audit reports in
`seo-audit-report.md` / `seo-audit-report-v2.md`.

## Credits

Developed by [Kreaticx](https://kreaticx.com) · [github.com/kreajaes](https://github.com/kreajaes)
