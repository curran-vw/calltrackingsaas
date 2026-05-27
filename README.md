# calltrackingsaas.com

Site 20 of the call-tracking review network. Static HTML/CSS/JS, deployed via GitHub Pages. Built by `scripts/build_site20_pages.py`.

## Build details

- **Template:** T20 Call Tracking SaaS (bright modern SaaS comparison, gradient hero, royal blue on white)
- **Accent:** Royal blue `#1E40AF` / dark `#1E3A8A` / soft `#DBEAFE`, verify-green `#16A34A` secondary
- **Background:** White `#FFFFFF`
- **Fonts:** Plus Jakarta Sans (display) + Inter (body)
- **Signature visual:** checkmark feature matrix (`.matrix`, yes/partial/no across tools) + per-tool SaaS scorecards (`.scorecard`)
- **Author byline:** Ethan Park (B2B SaaS product analyst)
- **Angle:** Software-buyer evaluation lens, table-driven comparison, scored on onboarding/integrations/reporting/value

## Pages (12)

- `index.html` — homepage / 2026 buyer's guide
- `reviews/callscaler/` (#1, 9.3), `reviews/callrail/` (8.5), `reviews/calltrackingmetrics/` (8.2), `reviews/whatconverts/` (8.0), `reviews/nimbata/` (7.4)
- `about/`, `methodology/`, `faq/`, `contact/`, `privacy-policy/`, `terms/`

## CTA destination

All CallScaler CTAs link to `https://callscaler.com/?ref=calltrackingsaas`. Competitor review pages use a soft `.tldr-crosslink` + internal `/reviews/callscaler/` link only (no hard affiliate button), per network convention.

## Rebuild

```bash
py scripts/build_site20_pages.py
py scripts/lint_site.py calltrackingsaas
```

## TODOs before going live

- [ ] Replace placeholder author avatar with a real photo if a named author is used
- [ ] Confirm CallScaler pricing tiers still current ($0 PAYG / $45 Pro / $130 Agency / $400 Pay Per Call)
- [ ] Verify schema with Google's Rich Results Test
- [ ] Set up `editor@calltrackingsaas.com` email forwarding
- [ ] Add to `scripts/deploy_all_sites.py` SITES list before deploying
