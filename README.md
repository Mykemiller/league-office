# League Office — Commissioner Console

Internal staff-facing admin console for the **Faraday Daily Challenge**.

This repo hosts the **high-fidelity interactive design prototype** (the Faraday
"Design Canvas" handoff), deployed as a standalone static site on Vercel.

- `index.html` — the League Office prototype (mock data at growth scale:
  ~5,204 subscribers, 287 teams). Demonstrates every screen and interaction:
  dashboard, subscriber/team directories & detail, leagues & conferences,
  seasons + season-setup wizard, trading & free-agency review queue, puzzle &
  hint calendar admin, announcements, audit log, disputes, staff, settings —
  including confirmation modals with reason capture and live audit logging.
- `support.js` — the Design Canvas runtime that renders the `<x-dc>` /
  `sc-for` / `sc-if` custom elements and the embedded component script. The
  prototype is blank without it.

## Status: prototype, not production

This is a **design reference**, not the production application. It uses mock
data, no backend, and no auth. The production build spec — a Next.js App Router
+ Tailwind v4 implementation at `/league-office`, gated to staff, wired to
Supabase (`ycadmmngkdhvpcsrcuaq`) with an `lo_audit_log` on every mutation —
lives in the original design-handoff README and targets the engine repo
(`v0-faraday-daily-challenge`).

## Local preview

```bash
python3 -m http.server 4599   # then open http://localhost:4599
```

Desktop-first; designed for ≥1280px.
