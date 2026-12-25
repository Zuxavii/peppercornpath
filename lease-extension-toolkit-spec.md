# Lease Extension Toolkit — Product Spec

**Working title:** LeaseClear (or "990 Years")
**One-liner:** Everything a UK leaseholder needs to understand, cost and start a lease extension — without racking up solicitor hours.

---

## 1. Why this, why now

- Google UK autocomplete shows live demand: "lease extension **calculator uk**", "lease extension **cost**", "lease extension solicitors near me", "lease extension **new law**".
- The Leasehold and Freehold Reform Act creates a once-in-a-decade reset: 990-year extensions, marriage value abolished, standardised terms, fewer upfront costs. Every leaseholder is re-learning the rules at once.
- Transaction stakes are high (premiums £1k–£20k+, solicitor bills £1.5k–£3k), so a £19–29 report is trivial money by comparison.
- Free calculators exist but are standalone; **nobody offers the complete toolkit** (estimate + timeline + solicitor brief + tracker).

> **Pre-build research task (must do):** confirm the current commencement status of the Leasehold and Freehold Reform Act provisions. If commencement has slipped, position the product as "ready for the new rules" and keep the old-rules estimator as a fallback mode. Do not hard-code assumptions about dates that haven't been verified.

---

## 2. Target user

- UK flat owner (leaseholder), roughly 70–125 years left on lease, considering extending by 990 years or buying the freehold.
- Stressed, cost-anxious, doesn't know what questions to ask a solicitor.
- Secondary: shared owners, and leaseholders already mid-process who are losing the plot.

---

## 3. MVP feature set (build in this order)

### F1. Premium estimator (the hook — free)
Inputs: property value, years remaining on lease, ground rent (annual), lease type.
Output: estimated premium **range** with plain-English assumptions shown.
- Uses the standard deferment/capitalisation approach; marriage value = £0 under the new regime (flag when old rules would apply).
- **Hard disclaimer:** estimate only — a formal extension requires a RICS valuation and legal advice. This is information, not regulated advice (keeps us clear of SRA/FCA territory).

### F2. Process timeline (free)
Visual stage-by-stage: eligibility check → valuation → informal approach → formal notice (s42) → negotiation window → tribunal risk → completion.
Show expected duration per stage and "what can go wrong" notes. Under the new rules several steps change — keep both rule-sets switchable.

### F3. Total-cost breakdown (free teaser, paid detail)
Premium + valuation fee + solicitor + stamp duty + tribunal contingency. Shows the *true* all-in range, which is what shocks people and motivates the paid report.

### F4. Solicitor Brief Generator (the paid core — £19–29)
One-page PDF the user can email to any solicitor:
- Property facts, estimator outputs, questions to ask, what they've already researched.
- **Selling point: saves billable hours.** Solicitors charge £200–400/hr; a clean brief visibly saves them an hour. That's the pitch, and it's honest.

### F5. Deadline & progress tracker (paid add-on or included)
For users who've started: stage tracking, response-deadline reminders (negotiation windows are statutory — missing them is costly), document checklist.

### F6. Content/SEO layer (grows with traffic)
Pages targeting long-tail queries: "lease extension cost [year]", "lease extension with 90 years left", "lease extension 80 years", "ground rent doubling", "new leasehold law explained". Each page ends with the free estimator.

---

## 4. What NOT to build (v1)

- No user accounts, no backend, no payments infrastructure beyond a simple checkout link (Stripe Payment Link or Gumroad) for the report.
- No legal advice, no case handling, no solicitor marketplace (later, if traction).
- No Scotland (different system — separate product decision).

---

## 5. Build plan (solo, ~3 weeks to launch)

| Week | Work |
|---|---|
| 1 | Estimator logic + timeline (static web app, plain JS or light framework). Reuse jsPDF experience from JobInvoice for the PDF report. |
| 2 | Solicitor Brief PDF generator + Stripe/Gumroad checkout + disclaimers reviewed. |
| 3 | 5–8 SEO pages, landing page, soft-launch in forums (see §6), feedback loop. |

Stack suggestion: static HTML/JS + jsPDF (matches existing JobInvoice toolchain — same PDF patterns, same i18n if you want Welsh later). Hosting: any static host, near-zero cost.

---

## 6. First users / channel

1. **Forums (fastest):** r/ukpersonalfinance, r/HousingUK, r/UKProperty, leasehold Facebook groups ("Leasehold Support UK" and similar). Answer questions genuinely, mention the tool. Do not spam — these communities reward usefulness.
2. **SEO (the compounding channel):** the long-tail queries above are high-intent and low-competition. 20 good pages in 3 months = steady organic.
3. **Later, if traction:** conveyancers and progressive letting/management agents as referral partners (they meet leaseholders at the right moment).

---

## 7. Pricing & revenue math

- Estimator + timeline: free (lead magnet, SEO entry).
- Full report (estimate + brief + checklist PDF): **£24** one-time. Launch price £15.
- Rough model: 1,000 visits/mo × 3% conversion × £24 ≈ **£720/mo**. SEO growth to 5k visits/mo ≈ £3,600/mo. Not lottery money — but compounding, low-maintenance, and the content assets keep paying.
- Upside later: solicitor referral fees (only if it stays user-first).

---

## 8. Risks & honest caveats

| Risk | Mitigation |
|---|---|
| New-law commencement timing uncertain | Build both rule-sets; verify status before launch; position as "ready for the new rules" |
| Free calculators exist | Differentiate on the *complete* toolkit + solicitor brief, not the calculator alone |
| Estimator accuracy challenged | Show assumptions, ranges not points, disclaimers; invite surveyor feedback |
| Regulated-advice boundary | Information + estimation only; never "you should"; visible disclaimer on every output |
| One-off users, no repeat | Content + tracker create return visits; the report is the product, SEO is the funnel |

---

## 9. Success criteria (90 days)

- Live and indexable by week 4.
- 10 organic visits/day by day 60.
- First 10 paid reports by day 90 (forums + organic).
- If <3 sales by day 90: iterate pricing/copy, or pivot the toolkit shape toward the retrofit navigator idea.