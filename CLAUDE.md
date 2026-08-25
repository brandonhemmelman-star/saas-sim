# CLAUDE.md — SaaS Sim project context

This file exists so any Claude Code session (or future Claude conversation) picking up this repo has the design history and current state without the designer having to re-explain it. Read this before making changes.

## What this is

A single-file, dependency-free HTML browser game: `index.html`. Player is a startup founder taking a company from Seed to Series A over 6 quarters. Brandon is the sole designer/director; Claude has been the primary builder across many sessions, both in chat (artifacts) and now, going forward, via this repo.

**Keep it single-file.** No build step, no bundler, no framework. This is a deliberate constraint that's made rapid iteration and easy playtesting-link-sharing possible. Don't introduce a build pipeline without discussing it first.

## Core mechanics

- **Starting state:** $1.6M cash, $15K MRR (~$180K ARR), tech debt 20/100, NPS 50/100, investor confidence 60/100, 30 customers at $500/mo ARPA.
- **4 allocation tracks**, 3 points/quarter, cumulative and sticky: Product, Sales & Marketing, Customer Success, Ops/Efficiency.
- **Neglect decay:** a track with zero new investment for 2 consecutive quarters erodes 1 level (floored at 1). The real rule validated through playtesting: any strategic emphasis is viable as long as every track is touched at least every other quarter — it's not "well-rounded only," and it's not "specialists get a narrow path" either.
- **Series A gate at quarter 6:** $1.2M+ ARR, 15%+ QoQ growth, 100%+ NRR, 50+ investor confidence, all four at once. Compressed from the real ~2.2-year seed-to-Series-A gap into 6 quarters for playability.
- **10 firedrills** (weighted by current weaknesses, e.g. outage risk scales with tech debt) and **4 macro events** (rate hike/cut, sector tailwind/headwind). ~45% firedrill chance, ~30% macro chance per quarter.
- **P&L drives cash for real:** Revenue − COGS (hosting 8% of revenue + CS cost) = Gross Profit − OpEx (R&D/S&M/G&A, discounted up to 20% by the Ops track) = Operating Income, which moves cash. Also modeled: CAC, LTV, LTV:CAC, CAC payback, GRR alongside NRR, Churn Rate.
- **Light balance sheet:** Cash is the only modeled asset, $0 liabilities (no debt modeled), Equity = Common Equity & APIC (fixed at amount raised) + Retained Earnings (= Cash − Common Equity). Balances by construction.
- **Postmortem is rule-based and reason-aware:** on loss, the proximate cause is always "ran out of cash," but the postmortem correctly distinguishes a genuine cash-out from a quarter-6 gate failure with healthy cash (names the actual blocking criteria instead).

## Shipped feature history (chronological, high-level)

1. Core loop, 4 tracks, firedrills, macro events, Series A gate.
2. P&L and GTM/unit-economics metrics (real income statement, CAC/LTV/GRR).
3. Stat → event feedback loops closed (investor confidence, tech debt, NPS all feed back into event odds and each other, not just one-way).
4. UX polish: live projected P&L while planning, staged "time passing" animation on Commit & Advance.
5. Full-panel live projections (GTM + Growth/Retention, not just P&L), single-line log entries, neglect decay.
6. Company Vitals panel: cash tank SVG, runway forecast graph, ARR-vs-gate bar.
7. Quarter-close review modal → evolved into a 5-page paginated slideshow (Overview w/ events, Growth & Retention, GTM & Unit Economics, Quarterly P&L, Company Vitals).
8. Delta previews on allocation-influenced metrics (Tech Debt, NPS, Investor Confidence, Churn Rate, and all GTM/P&L figures) showing pending impact before commit.
9. Event ordering fixed: firedrills/macro events appear before quarterly results in both the log and review modal (was silently backwards due to unshift-ordering).
10. Two severe firedrills extended to touch strategic allocation directly: `emergency_board`'s board-pivot choice moves one point from your highest track to your lowest; `missed_window`'s rush choice costs one point of next quarter's budget. Both floor-guarded.
11. Postmortem misattribution bug fixed: gate failures with healthy cash no longer get a false "ran out of cash" narrative; a per-criterion gate checklist (✓/✗, actual vs. bar) now shows on every failed run.
12. Reset points button, commit warning on unspent points (requires a second click to confirm).
13. Layout redesign: Strategic Allocation as the centered column; Growth & Retention + GTM/Unit Economics left, P&L + Balance Sheet right, Log as a full-width footer. Mobile keeps Strategic Allocation first via CSS `order`.
14. Web Audio SFX layer (synthesized, no external files) + visual polish (button feedback, modal pop-in, stat highlight flash, "Series A Raised" glow).
15. Investor Confidence delta preview (mirrors the real formula including carried-over `confidenceDrift`).
16. Churn Rate exposed as its own Growth & Retention metric.
17. Quarter review rebuilt as the 5-page slideshow described above (was a single scrolling modal before).
18. QoQ deltas throughout the entire review slideshow, against **last quarter's actual value** (distinct from the live dashboard's "if I commit now" deltas). Needs `s.prevQuarterSnapshot`, captured before `finishQuarterMath()` mutates state.
19. **Series A Gate status made persistently visible** (this one mattered — see below): all four gate criteria now show as compact pass/fail chips under the ARR bar, on both the live Vitals panel and the review slideshow, via `gateStatusCompactHtml()` reusing the same `gateChecklist()` logic as the postmortem screen.

## Known balance findings (deliberately unresolved — read before touching balance)

**Sales-led clears the gate early.** Verified via automated harness (4 trials/strategy, decay-safe rotations): Sales-led clears all 4 gate conditions at quarter 5 in 4/4 trials, making quarter 6 a formality. Balanced, CS-led, and Product-led all resolve only at quarter 6. Root cause: Sales is the only track with a *direct* linear bookings term (`t.sales × 3000`/quarter); once an earlier softening pass eased the over-extension penalty and boosted Product/CS's indirect paths, Sales still compounds fastest.

**No real cash tension.** 0/12 bankruptcies across all four strategies in harness testing (4 trials each), regardless of strategy or proximity to the gate. Same root cause family as above — the softening pass that made every specialization viable also removed most real cash risk.

**Both findings are explicitly deferred to the same fix: an allocation-outcome variability system**, not a targeted nerf. Idea: introduce execution-risk noise into allocation outcomes (a marketing dollar doesn't always convert the same way) rather than a fixed, direct result per point invested. Open design questions, unresolved as of this writing:
- Where does variance apply — one core output (e.g. bookings) or every stat a track touches?
- Does variance shrink as a track levels up (representing process maturity)?
- How does a third noise source interact with the two that already exist (firedrills, macro events) without making the game harder to reason about or harness-test?
- Should variance width key off an existing stat (e.g. NPS or tech debt affecting variance, not just the mean) so it reinforces current systems rather than adding a fully separate one?

Both the Sales-led early-clearance finding and the no-cash-tension finding are explicit test criteria for whatever this system ships as. **This is the next major system to design and build.**

## Known simplifications (flagged, not urgent)

- Churn/growth are flat quarterly rates, not compounding monthly (source benchmarks are monthly).
- Firedrill/macro pools are static lists, not a scaling difficulty curve.
- No persistent "reputation" carry-over between a firedrill choice and future firedrill odds beyond the stats it already touches.
- LTV:CAC runs high (13–17x for winning strategies) vs. the real "3x is healthy" benchmark — not rebalanced since it isn't gate-relevant yet.

## On hold / backlog (do not build without discussing first)

- **Milestone 2: event tiering + multi-firedrill quarters.** Small/medium/large impact tiers, more than one firedrill per heavier quarter. On hold pending more playtesting. Related design note already captured for whenever this resumes: future *positive* events should still force a real decision (a tempting "yes" that can pull against the player's chosen strategy, a "no" that costs something real now) rather than being a free-upside button — `viral_moment` is the only existing opportunity event today and only partially fits this.
- **Heads of Function.** The person in a seat (VP Sales, Head of Product, etc.) modifies that track's effectiveness. Open questions: hiring cost model (one-time vs. ongoing salary), what makes a hire good/bad, firing consequences.
- **Company Morale.** Would be the game's first *multiplicative* stat (amplifies/decays initiative effectiveness) — every other stat today is additive. Needs careful bounding. Explicitly parked until prototyped in isolation.
- **HR consolidation idea.** Heads of Function + Company Morale are two views of the same underlying surface (who's in the seats, how the people side is doing) — worth a single HR function eventually, kept backlog-only for now.
- **Deeper allocation agency:** sub-choices within a track (e.g. Sales motion = outbound/inbound/partnerships), pricing as an active lever, fundraising as a player-initiated decision, product roadmap targeting choices.
- **Event variety / Black Swan tier:** a genuinely rare (~0.01%) existential event, plus Heads of Function unlocking their own event pools.
- **QBR-style periodic review:** a multi-quarter look-back with trend lines, distinct from the existing single-quarter close review. Open question: fixed-cadence checkpoint vs. on-demand history view.
- **Post-Series-A dedicated strategies (PLG/SLG/CLG)** and **department skill trees** — both linked to a possible arc extension past the current 6-quarter Seed→Series A scope.
- **Cheeky SaaS flavor text** — logged as a next-milestone polish item, not scoped yet.
- **VC and Outside Hire player modes** — explicitly parked until the Founder-mode vertical slice is proven out. Not a cut, just sequencing; the engine was designed to support them later.

## Working conventions

- Prefer single, targeted edits over multi-part batch edits when modifying this file — large diffs against a 1,600+ line single-file HTML app are easy to get subtly wrong.
- Balance changes belong behind harness testing, not gut-feel — the project has a documented history of "fix the obvious lever" backfiring (see the P&L/GTM rebalance and the well-rounded-play investigation in project history) until root-caused with an automated multi-trial harness.
- Don't apply a direct nerf to the Sales bookings term to fix early clearance — that's explicitly deferred pending the variability system (see above). Revisit only if variability doesn't land or doesn't fully resolve it.
- This project's fuller history (every playtesting round, every rebalance, rationale for design calls) lives in Notion, not in this repo. If you need deeper context than this file provides, ask the designer rather than guessing.
