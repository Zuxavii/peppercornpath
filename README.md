# Peppercorn Path — Lease Extension Toolkit (UK)

Static single-page app: lease extension premium estimator, process timeline, all-in cost breakdown, and a downloadable solicitor brief (PDF via jsPDF, with text fallback).

## Branding
Originally built as "LeaseClear" — renamed 25 Dec 2026 after discovering LeaseClear is an
existing AI lease-analysis tool from Levels Property Management (UK), which would have
sabotaged the SEO-first growth plan. Chosen replacement: **Peppercorn Path**
(peppercorn = the nominal ground rent the new law creates; path = the guided process).
Verified clear: no UK company of that name at Companies House, `peppercornpath.co.uk`
unregistered at check time. "LeaseLift" and "ExtendMyLease" were rejected (domains taken);
"LeaseLoom" rejected (Loom Leasehold Limited, active leasehold company, Cheltenham).
Domain purchased 25 Dec 2026: **peppercornpath.co.uk**. Still to do: UK trade mark search
(IPO) for "Peppercorn Path". `CNAME` file is pre-set for GitHub Pages; other hosts ignore it.

## Files
- `index.html` — the whole app (self-contained; jsPDF loaded from cdnjs CDN).
- `terms.html` — Terms of use & Privacy policy (consumer-law + UK GDPR basics; operator details filled in; ICO registration due before paid reports launch).
- `lease-extension-toolkit-spec.md` — full product spec (copy in workspace root).

## Going live (free hosting)
The site is fully static — any of these work at £0/month:
1. **Cloudflare Pages** (recommended): push this folder to a GitHub repo, connect the repo,
   add your custom domain in the Pages dashboard. Fastest free tier, free SSL, no build step.
2. **GitHub Pages**: push folder, enable Pages, add a `CNAME` file containing your domain,
   then set a `CNAME` DNS record at your registrar pointing to `<youruser>.github.io`.
3. **Netlify**: drag-and-drop the folder, or connect the repo.
DNS: at your registrar add a `CNAME` record `www` → host's target, and an `A`/`ALIAS` record
for the apex domain per the host's instructions. SSL is issued automatically (allow up to 24h).

## Run
Open `index.html` in any browser, or serve the folder:
```
python -m http.server 8080
```

## Estimator model (planning figures — NOT a valuation)
- Market-anchored midpoints: premium as % of flat value by years remaining
  (125yr ≈ 3%, 90yr ≈ 10%, 80yr ≈ 15%, 70yr ≈ 23%, 50yr ≈ 38%), linearly interpolated.
- Range = midpoint × 0.80 / × 1.25.
- New-law mode: marriage value abolished (extra ~15% reduction under 80 yrs), ground rent → peppercorn.
- Old-law mode: ground rent capitalised at 8% annuity over remaining term; marriage-value warning under 80 yrs.
- All outputs carry visible disclaimers; formal premium requires a RICS valuation.

## Before launch (from spec)
1. Verify commencement status of the Leasehold and Freehold Reform Act; adjust regime labels/defaults.
2. Have the estimator assumptions reviewed (leasehold solicitor or RICS surveyor, even informally).
3. Add the SEO content pages (see spec §3 F6) and Stripe/Gumroad link when charging for the full report.

## Roadmap
- v1: estimator + timeline + costs + brief (done — this folder).
- v1.1: SEO pages, report checkout (£24), deadline tracker.
- v2: retrofit/grant navigator (shares the estimator plumbing).