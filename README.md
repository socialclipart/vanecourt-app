# Vanecourt App

Prototype of the web app for [Vanecourt](https://vanecourt.network), an international network for founders.

## Status
- Prototype stage: runs on **fake sample data** (`data/sample.json`), no database connected yet.
- Deployed automatically by Vercel on every push to `main`, into its **own** Vercel project `vanecourt-app`.
- ⚠️ This repo must **never** be connected to the Vercel project `vanecourt` (the website). That happened once and a push took the website offline.
- The website (vanecourt.network) is a separate project and is **not** changed by this repo.

## Brand
Everything in `brand/` is taken from the website:
- `brand/brand.css` – colours and font as CSS variables (`--green`, `--paper`, `--brass` …)
- `brand/logo/` – logo (gold), profile logo, favicon
- `brand/fonts/` – Libre Caslon Text (SIL Open Font License), served locally

| Token | Colour | Use |
|---|---|---|
| `--green` | `#0f241b` | dark background |
| `--paper` | `#f4f0e5` | light background |
| `--cream` | `#ebe5d4` | secondary surface |
| `--ink` | `#18201b` | text |
| `--muted` | `#59625b` | secondary text |
| `--brass` | `#a88a52` | gold accent |
| `--brass-soft` | `#c9ae78` | gold on dark / logo |
| `--brass-ink` | `#7f6530` | small gold text on light |

Style: classic serif, dark green + paper + brass, no rounded corners, calm and premium.

## Rules
- **This repo is public.** Never commit keys, `.env` files or real member data.
- Secrets go into Vercel → Project Settings → Environment Variables only.
- No external fonts/CDNs (e.g. Google Fonts) – privacy (GDPR). Keep assets local like the website does.

## Later: real data
The website stores data in Supabase (EU region). When the prototype is approved, the app gets connected
there (developer access via Supabase team invite). Until then: sample data only.

## People
- Owner: Alin (repo owner)
- Contributor: Bojan (prototype)
