# MVMD — memory (living state)

## Status
- Village Market built locally (2026-10-16): /#/market, product pages, villager pages, reviews, CMS at /admin
  (villagers add/edit/unlist, recommended pin, per-product priority order, products/categories, review hide/delete, photo upload).
- Seed: 6 categories, 26 products, 42 villagers, 108 listings from the client's final list incl. Wardha additions (`db/seed-source.txt`).
- Committed + pushed 08f0ce5 to main (2026-10-16).
- Deployed to SWA `mvmd-site` (rg `mvmd-rg`, centralus, Free): https://agreeable-river-0f331ff10.1.azurestaticapps.net
  Deployed with `swa deploy ./dist --api-location ./api` (no GitHub Actions link yet).
- LIVE (2026-10-16): DB `mvmd` on hragent-db, owned by role `mvmd_app` (owns only mvmd + its public schema). Seeded: 42 villagers.
  DATABASE_URL set as mvmd-site app setting (only copy). hragent-db firewall unchanged — temp rule added by user, removed after setup.
  To run db-setup again: user adds a temp firewall rule for their IP (auto mode blocks Claude from doing it).
- Admin invite (aad, shivacharanmandhapuram@gmail.com, role admin) generated 2026-10-16, expires 2026-10-23.

## Decisions
- 2026-10-16: DB = new database `mvmd` on existing Azure Postgres flexible server `hragent-db` (rg `hragent-rg`, Central US). No extra cost.
- 2026-10-16: Hosting = new Azure Static Web App (free tier), resource group `mvmd-rg`.
- 2026-10-16: CMS login = ONE shared password (user doesn't want Microsoft/GitHub sign-in). App settings CMS_PASSWORD (user sets it) + CMS_SESSION_SECRET (random). Lockout 5/IP, 30 total per 15 min. Built-in /.auth/login providers return 404. Local dev password: admin.
- Images stored in Postgres (`images` table), not Blob Storage — keeps it to one Azure resource.
- Product images are emoji tiles until real photos are uploaded via CMS → Products.

## Next
- [ ] User accepts the admin invite and tries the CMS on the live site.
- [ ] Get real product photos (or approve sourcing free-licence ones) and villages for each seller.
- [ ] Optional: link mvmd-site to GitHub for auto-deploy on push; custom domain.

## Session log
- 2026-10-16 — Built Village Market + CMS + Azure Functions API; verified locally (reviews, priority, recommended, add villager, mobile).
- 2026-10-16 — Committed/pushed, created mvmd-rg + mvmd-site, deployed site + API. DB step blocked on firewall approval.
- 2026-10-16 — DB created + seeded, DATABASE_URL set, temp firewall rule removed. Live market verified (milk page, 12 villagers).
- 2026-10-16 — Added 26 product photos (Unsplash/Pexels, credits db/photo-credits.md) + stars beside villager names; redeployed (0119df1). Client feedback from Dr. Nikhil. Weakest photos still: jowar (mixed grains), chivda (sev namkeen), blouse-stitching (generic tailor) — swap via CMS if real photos arrive.
- 2026-10-16 — Switched CMS to shared-password login, deployed. GitHub auto-deploy workflow committed but push blocked until `gh auth refresh -s workflow` succeeds; 3+ commits waiting locally.
- 2026-10-19 — Village Market pages switched to dark magenta theme (scoped 'mkt' colour #8B1A62 in index.html); rest of site stays maroon. Deployed + pushed (58e1676). Workflow commit still local, waiting on gh workflow scope.
- 2026-11-08 — Added 'Student Voices' testimonial videos (Mizba, Saket — Indira Gandhi Vidyalaya, Padoli) on Home (after Impact in Action) + Programs (above Global Impact). components/StudentVoices.tsx, public/videos/*. First names only (minors); user confirmed go-live. Added mimeTypes .mp4 → video/mp4 in staticwebapp.config. Deployed + pushed (7d99c8a). Workflow commit still local (no gh workflow scope).
- 2026-11-25 — (new Claude account) Checked hragent-db firewall: no mvmd-setup-temp rule, nothing to remove. Workflow commit 151a8d0 still local; repo secret AZURE_STATIC_WEB_APPS_API_TOKEN exists. Push waits on user running `gh auth refresh -h github.com -s workflow` as Shivacharanmandhapuram (postponed by user).
- 2026-12-04 — FOUND: public domain www.myvillagemydream.org is NOT on mvmd-site. GoDaddy DNS (domaincontrol.com) CNAMEs www → white-meadow-025996210.7.azurestaticapps.net = older SWA `dox` (rg `dox-prod-centralus`), last deployed 2026-08-14 (no market, no CMS, no videos). Apex forwards (GoDaddy) → www; apex binding on `dox` is Unhealthy. Every deploy since 2026-10-16 went only to mvmd-site (agreeable-river), which is why the videos never showed on the real site. Fix pending user's choice: move domain to mvmd-site (GoDaddy CNAME www → agreeable-river-0f331ff10.1.azurestaticapps.net, then remove hostname from dox, add to mvmd-site).
- 2026-12-04 — GoDaddy access not available, so instead: workflow now deploys every push to main to BOTH SWAs (dox = live www domain, mvmd-site). Copied DATABASE_URL / CMS_PASSWORD / CMS_SESSION_SECRET onto dox (now 2 copies — change both). GitHub secret AZURE_STATIC_WEB_APPS_API_TOKEN_DOX added. gh token now has workflow scope. Later cleanup: move www CNAME to mvmd-site and drop the dox step.
- 2026-12-04 — Student Voices videos added at top of Gallery page (reuses components/StudentVoices.tsx). Pushed; auto-deploys to both SWAs.
