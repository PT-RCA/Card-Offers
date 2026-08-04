# Hosting Card Offers — going fully live

By default the app runs in **seed-only mode**: with no backend keys set, `api/offers.js`
serves the bundled offers in `data/offers.js` so the site always works. This guide takes
it to **live mode** — real offers fetched from the web, structured by AI, and cached in a
database.

Stack used here is the **lean, free-tier path**:

- **Supabase** — hosted Postgres, caches offers + tracks freshness.
- **Google Gemini** (2.0 Flash) — searches the web and pulls offer text (primary fetch).
- **OpenRouter** (Llama 3.3 70B `:free`) — turns that text into structured offers.

Tavily and Firecrawl (the fallback search/scrape path) are **not** required for this
path and can be added later. With just the three above, the primary pipeline runs end to end.

---

## How it behaves once live

```
Pick card ─▶ api/offers.js ─▶ Supabase: fresh cache for this card?
                                   │
                        yes ◀──────┤ (< OFFERS_CACHE_DAYS old)  ─▶ return cached  (source: "cache")
                                   │
                        no  ───────┴─▶ aiSearch(): Gemini fetches ─▶ Llama formats
                                          │
                                          ├─ save to Supabase, mark searched
                                          └─▶ return offers            (source: "live")

any failure / empty ─▶ bundled seed (data/offers.js)                  (source: "builtin")
```

The `source` field in the API response tells you which path served the request. `"builtin"`
after setup means a key is missing or wrong — see Troubleshooting.

---

## Step 1 — Create the accounts (all free)

| Service | Sign up at | You'll copy |
| --- | --- | --- |
| Supabase | https://supabase.com | Project URL + `service_role` key |
| Google AI Studio (Gemini) | https://aistudio.google.com/app/apikey | `GEMINI_API_KEY` |
| OpenRouter | https://openrouter.ai/keys | `OPENROUTER_API_KEY` |

---

## Step 2 — Set up the Supabase database

1. Create a new Supabase project. Pick a region close to your Vercel region (`bom1` / Mumbai
   for this project) to keep latency low.
2. Open **SQL Editor** → **New query** → paste the DDL from the [Appendix](#appendix--database-schema-ddl)
   below → **Run**. This creates the `offers` and `searches` tables.
3. Go to **Project Settings → API** and copy:
   - **Project URL** → this is `SUPABASE_URL`
   - **`service_role` secret** (under Project API keys) → this is `SUPABASE_SERVICE_ROLE_KEY`

> **Security:** the `service_role` key bypasses Row Level Security and can read/write
> everything. It is **server-only**. It goes into Vercel environment variables and nowhere
> else — never in frontend code, never committed to git. The app uses it only inside the
> serverless functions (`lib/supabase.js`).

---

## Step 3 — Get the AI keys

- **Gemini:** https://aistudio.google.com/app/apikey → *Create API key* → copy as `GEMINI_API_KEY`.
  The free tier is enough to start.
- **OpenRouter:** https://openrouter.ai/keys → *Create key* → copy as `OPENROUTER_API_KEY`.
  Keep the default model `meta-llama/llama-3.3-70b-instruct:free` (already the app default) —
  the `:free` suffix means no per-call charge.

---

## Step 4 — Set the environment variables in Vercel

Vercel dashboard → project **card-offers** → **Settings → Environment Variables**. Add each
for the **Production** environment (add to Preview too if you use preview deploys):

| Variable | Value | Required |
| --- | --- | --- |
| `SUPABASE_URL` | your Supabase project URL | ✅ |
| `SUPABASE_SERVICE_ROLE_KEY` | your `service_role` secret | ✅ |
| `GEMINI_API_KEY` | your Gemini key | ✅ |
| `OPENROUTER_API_KEY` | your OpenRouter key | ✅ |
| `OPENROUTER_MODEL` | `meta-llama/llama-3.3-70b-instruct:free` | optional (default) |
| `GEMINI_MODEL` | `gemini-2.0-flash` | optional (default) |
| `OFFERS_CACHE_DAYS` | `7` | optional (default) |
| `ALLOWED_ORIGINS` | `https://card-offers.vercel.app,null` | recommended |

`ALLOWED_ORIGINS` is the CORS allowlist (`null` covers the packaged mobile/WebView app).

After adding them, **redeploy** so the functions pick up the new env: Vercel →
**Deployments → … → Redeploy**, or push any commit to `main`.

---

## Step 5 — Verify it's live

Pick a card in the UI, then check the API directly:

```bash
curl -s -X POST https://card-offers.vercel.app/api/offers \
  -H "Content-Type: application/json" \
  -d '{"bank":"HDFC Bank","variant":"Millennia","network":"Visa"}' | head -c 400
```

- `"source":"live"` on the **first** call for a card → pipeline ran, offers fetched + cached.
- `"source":"cache"` on the **next** call → served from Supabase (fast). ✅ fully working.
- `"source":"builtin"` → still seed mode. A key is missing/wrong — see Troubleshooting.

You can also confirm rows landed: Supabase → **Table editor → offers**.

---

## Step 6 — Keeping offers fresh

- **Automatic:** any card whose cache is older than `OFFERS_CACHE_DAYS` (default 7) re-runs the
  pipeline on the next request and re-caches. No action needed.
- **Bulk pre-fill (optional):** `scripts/ingest.mjs` refreshes many cards at once. Note it
  currently targets `data/offers.js` / Anthropic — use it only if you want a bulk seed; the
  on-demand pipeline above is enough for live operation.

---

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `source` stays `"builtin"` | Supabase keys missing/typo'd | Re-check `SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY`, redeploy |
| Offers never refresh, always cache | `OFFERS_CACHE_DAYS` too high, or Gemini/OpenRouter key missing | Verify both AI keys; lower the cache days to test |
| `Supabase 401/403` in function logs | Wrong key or RLS with no service access | Confirm you used the `service_role` (not `anon`) key |
| Empty offers but `source:"live"` | Gemini found nothing / rate-limited | Check Vercel function logs; retry; confirm Gemini quota |
| CORS error in browser | Origin not in `ALLOWED_ORIGINS` | Add your exact site origin to the list, redeploy |

Function logs: Vercel → **Deployments → (latest) → Functions → `api/offers`**.

---

## Appendix — database schema (DDL)

Paste into Supabase **SQL Editor** and run. Column names match `lib/supabase.js`
(`offerToRow` / `rowToOffer`), including the `code` and `redeem_url` fields used for the
promo code and redeem link.

```sql
-- Offers cache -------------------------------------------------------------
create table if not exists public.offers (
  id             text primary key,
  bank           text not null,
  cards          jsonb not null default '[]',
  networks       jsonb not null default '[]',
  category       text,
  merchant       text,
  title          text not null,
  discount       text,
  description    text,
  min_spend      text,
  max_discount   text,
  reward_breakup jsonb not null default '[]',
  eligibility    text,
  how_to_avail   text,
  code           text,
  redeem_url     text,
  terms          jsonb not null default '[]',
  valid_from     text,
  valid_till     text,
  source_url     text,
  last_updated   text,
  refreshed_at   timestamptz not null default now()
);

create index if not exists offers_bank_idx on public.offers (bank);

-- Freshness ledger ---------------------------------------------------------
create table if not exists public.searches (
  card_key        text primary key,
  bank            text,
  variant         text,
  network         text,
  category        text,
  last_fetched_at timestamptz not null default now()
);

-- Lock the tables to server-side access only.
-- The service_role key used by the API bypasses RLS; with RLS enabled and no
-- policies, nothing else (e.g. the anon key) can read or write these tables.
alter table public.offers   enable row level security;
alter table public.searches enable row level security;
```

That's it — with the three keys set and this schema in place, the app fetches, structures,
caches, and serves real offers.
