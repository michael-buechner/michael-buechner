## What I'm building

Two projects I'm working on now. Both repos are private; the demos below are public and use test or public data only.

---

### fence-quote: instant fence estimates from satellite

**Live demo:** [fence.gvbsi.com](https://fence.gvbsi.com) (pilot demo, Stripe test mode, no real charges)

A homeowner types an address. The app finds the parcel on satellite imagery, they trace the fence line on the map, and they get a price range built from the contractor's own rates. Contractors get a lead inbox, deposits and e-sign.

| Landing (390px) | Start a quote (390px) | Landing (desktop) |
|---|---|---|
| <img src="images/fence-landing-mobile.png" width="220" alt="fence-quote landing page on a phone"> | <img src="images/fence-quote-start-mobile.png" width="220" alt="fence-quote address step on a phone"> | <img src="images/fence-landing-desktop.png" width="420" alt="fence-quote landing page on desktop"> |

**How it's built**

- Grok Bot agents run the project. An Architect agent plans the work and owns the merge queue, a Product Manager agent sets scope and signs off on real 390px phone screenshots, and a QA agent writes test plans and gates releases.
- Claude Code builds each slice. CI runs on self-hosted runners on my iMac: lint, typecheck, unit, Playwright end-to-end and Postgres tests all have to pass before a merge.
- Claude Opus reviews anything that touches money or security. Fable reviews customer-facing UX.
- Every merge is checked by hand against the exact commit that passed CI.

---

### btc-desk: BTC signal desk

**Live demo:** [btc-desk-demo.michael-buechner.workers.dev](https://btc-desk-demo.michael-buechner.workers.dev/) (read-only snapshot, public Coinbase BTC-USD hourly data, not trading advice)

A signal desk for a 2x leveraged BTC ETF. It ingests BTC and ETF market data, computes sell flags and price levels, runs an offline backtest of the same rules and sends alerts. It never places orders. The demo runs the desk's own signal and backtest code on public price data, with no account, positions or orders.

| Phone (390px) | Desktop |
|---|---|
| <img src="images/btc-desk-mobile.png" width="220" alt="btc-desk demo on a phone"> | <img src="images/btc-desk-desktop.png" width="520" alt="btc-desk demo on desktop"> |

**How it's built**

- Grok Build cloud agents pick up work from the GitHub issue queue under a standing build prompt.
- Grok Bot agents run the process. A Lab agent writes specs, a QA agent writes test plans and gates PRs, and a Chief agent reviews and approves work before it's built or merged.
- Small, well-specified issues go to low-cost OpenRouter models (DeepSeek through Aider) in GitHub Actions, capped at $0.25 a run, with automated review on another low-cost model.
- The service runs on Fly.io with Supabase Postgres.
