# My Village My Dream Foundation — website

React 19 + Vite site for the MVMD NGO (Chandrapur / Wardha, Maharashtra), with a **Village Market**:
a directory where buyers find villagers selling milk, grains, home-made foods, tailoring and services,
then call or WhatsApp them directly. No cart, no payments, no inventory.

## Run locally

```bash
npm install && (cd api && npm install)
npm run dev            # http://localhost:3000
```

`npm run dev` also serves the API (`/api/*`) from an embedded Postgres (PGlite, stored in `.pglite/`),
seeded from `db/seed.sql`. Locally you are always an admin: open `http://localhost:3000/admin`.
Delete `.pglite/` to reset local data.

## Village Market

| Page | URL |
|---|---|
| All categories + search | `/#/market` |
| Product (villagers selling it, call/WhatsApp, reviews) | `/#/market/milk` |
| Villager profile + all their reviews | `/#/market/villager/<id>` |
| CMS (villagers, products, priority order, review moderation) | `/admin` |

**Ordering on a product page:** villagers marked *Recommended* come first, then the order set in
CMS → *Priority order*. **Unlisting:** switch off *Listed* (whole villager) or *Shown* (one product only).
Reviews publish immediately; admins can hide or delete them.

## Architecture

```
Azure Static Web App
├── /            Vite build (dist/)
├── /api/*       Azure Functions (api/) — one catch-all function, routing in api/src/router.js
│   ├── /api/market/*   public: catalog, reviews, images
│   └── /api/cms/*      admin role only (staticwebapp.config.json + checked again in code)
└── /.auth/*     built-in sign-in (Microsoft / GitHub); admins are invited with role "admin"
        │
        ▼
Azure Database for PostgreSQL — database `mvmd` (schema: db/schema.sql)
```

Uploaded photos are resized in the browser and stored in Postgres (`images` table), served from
`/api/market/images/<id>` with long-lived caching.

## Data

- `db/seed-source.txt` — the villager/product list as received. Edit, then `node scripts/build-seed.mjs`.
- `db/seed.sql` — generated. Inserts never overwrite rows, so re-seeding is safe after CMS edits.
- `DATABASE_URL='postgres://…' node scripts/db-setup.mjs` — applies schema + seed to a real database.

## Deploy (Azure Static Web Apps)

**Just push to `main`.** GitHub Actions (`.github/workflows/azure-static-web-apps.yml`) builds once and
deploys the site + API to both Static Web Apps:

| SWA | Resource group | Serves |
|---|---|---|
| `dox` | `dox-prod-centralus` | **www.myvillagemydream.org** (GoDaddy `www` CNAME → white-meadow-025996210.7.azurestaticapps.net; bare domain redirects to www) |
| `mvmd-site` | `mvmd-rg` | agreeable-river-0f331ff10.1.azurestaticapps.net |

Don't use `swa deploy` by hand: on its own it updates only one of the two sites.
Watch a deploy: `gh run watch` (or the repo's Actions tab).

- App location `/`, output `dist`, API location `api`.
- App settings on **both** SWAs: `DATABASE_URL` (the `mvmd` database, `?sslmode=require`), `CMS_PASSWORD`, `CMS_SESSION_SECRET`.
  Change one, change both.
- GitHub secrets: `AZURE_STATIC_WEB_APPS_API_TOKEN` (mvmd-site), `AZURE_STATIC_WEB_APPS_API_TOKEN_DOX` (dox).
- To end up with one site: point the GoDaddy `www` CNAME at mvmd-site, move the custom domain in Azure,
  then delete the "Deploy to dox" step.
