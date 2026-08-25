# SaaS Sim

A browser-based SaaS business simulation game. Play as a founder taking a company from Seed to Series A over 6 quarters — allocate strategic points across four tracks (Product, Sales & Marketing, Customer Success, Ops/Efficiency), navigate firedrills and macro events, and try to clear the Series A gate before you run out of cash.

**Play it:** open `index.html` in any browser, or visit the live GitHub Pages demo (link TBD once Pages is enabled).

Single-file HTML, zero dependencies, zero build step.

## Series A Gate

To raise, you need all four at once by quarter 6:
- $1.2M+ ARR
- 15%+ QoQ growth
- 100%+ NRR
- 50+ investor confidence

## Current status

Phase 0 prototype — feature-complete through several rounds of playtesting. See `CLAUDE.md` for full project context, design history, and what's next; the short version:

- Core loop, allocation tracks, firedrills, macro events, and the Series A gate are built and balance-tested.
- Company Vitals panel (cash tank, runway forecast, persistent gate-status chips), a 5-page quarter-close review slideshow with QoQ deltas throughout, full P&L/balance sheet, and delta previews on all allocation-influenced metrics are all shipped.
- Sales-led, Product-led, and Customer-led strategies all clear the gate in playtesting. Sales-led clears early (Q5) and there's little real cash tension in any strategy — both are known, deliberately deferred balance findings. The plan is to address them through a new **allocation-outcome variability system** (introducing execution-risk noise on allocation outcomes) rather than direct rebalancing.

## Repo structure

```
index.html   — the game (single file, no build step)
README.md    — this file
CLAUDE.md    — full project context for AI-assisted development
```

## Local development

No build tooling required. Just open `index.html` in a browser, or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

Static hosting only — GitHub Pages, Netlify, or similar. No server-side component.
