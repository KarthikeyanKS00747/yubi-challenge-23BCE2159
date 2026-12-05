**Submission Header:** Problem 2 – Illiquid Asset Valuation & Uncertainty Calibration
**Candidate Name:** Karthikeyan Kakkuchiraputhenpurayil Sushimon
**Institution & Roll Identifier:** VIT Vellore | 23BCE2159
**GitHub Repository Link:** https://github.com/KarthikeyanKS00747/illiquid-bond-valuation
**Target Commit Hash:** 8fe93c458e73ab51cc929d0c13fceccf0bd7c432

### 1. Problem Definition
Most Indian corporate bonds rarely or never trade, yet need a fair value today **and an honest range**: "90%" must contain the truth 90% of the time.

### 2. Solution Approach with Use Case
1. Load bonds, prints and G-sec quotes (validated CSV, no look-ahead).
2. Get clean price, 90% band and information class (own / issuer / no prints) per bond; `quote()` prices new bonds in <1 ms.

Trade-offs: **Z-spread space** removes rate moves exactly. Closed-form Gaussian models (not MCMC) are deterministic and fast; conformal calibration restores lost flexibility.

### 3. User Interface
CLI (`demo`, `value`, `study`, `bench`, `realdata`), CSVs, and `reports/index.html`: charts, real-data results, searchable bond explorer.

### 4. System Architecture & Technical Approach
- **Curve:** daily Nelson-Siegel-Svensson, analytic Jacobian; exact day counts, stubs, end-of-month.
- **Market dynamics:** 3-factor random-walk state space (parallel, Duration-Times-Spread, rating tilt), bond effects profiled out. REML fits the variances, including a recent-regime multiplier. Old prints are rolled forward to today.
- **Per bond:** Kalman filter over its prints; noise σ(size), t-tails.
- **Cross-section:** hierarchical REML (rating P-spline, tenor, liquidity, sector; rating-dependent issuer variance). Exact BLUP/MSPE via Sherman-Morrison, O(np²).
- **Uncertainty:** cross-fitted Mondrian conformal per class. Information is hidden as it is missing in reality (last print, whole bond, whole issuer). Print noise is deconvolved by quadrature (κ ≥ 1). The shared roll-forward error cancels inside the scores, so it is added parametrically.

### 5. Invariants, Concurrency & Edge Conditions
70 automated tests:
- REML/BLUP parity with dense algebra (1e-9); vectorised pricing parity with scalar (1e-10).
- Property tests: price↔spread round trip, monotonicity.
- price_lo ≤ price ≤ price_hi; determinism; trade-order invariance.
- +100bp G-sec shock changes no spread (<0.5bp).
- No look-ahead (also on real data); matured bonds flagged.
- Unseen rating/sector/issuer: finite, wider bands.
- Fat-fingers screened; bad schemas rejected; conformal finite-sample rule holds.

### 6. Empirical Benchmarks
Simulator truth (dynamics differ from the model's). 10 seeds × 7 scenarios (~12k bonds each), 90% target:

| scenario | coverage | MAE model | MAE matrix |
|---|---:|---:|---:|
| base | 90.9% | 5.4bp | 28.2bp |
| sparse (0.3× trading) | 89.0% | 7.5 | 29.3 |
| spread shock +60bp | 90.2% | 5.8 | 36.9 |
| rate shock +100bp | 91.0% | 5.4 | 28.2 |
| fat-finger 2% | 88.1% | 6.2 | 28.2 |
| 25% dark issuers | 88.5% | 10.4 | 28.8 |
| 2× noise | 90.1% | 6.7 | 28.5 |

**Real data** (public NSE files, Sep–Dec 2026): over 10 days the model sees only earlier prints and predicts 1,698 actual prints.
- Error: 27.0bp, vs 29.5 for last print and 120 for matrix pricing (issuer-only bonds: 79 vs 110).
- Coverage: 97%, conservative. It is 98% when the last print is ≤2 days old and 93% when it is >10 days old.

Performance (Docker, 1 core/process): pricing 785k bonds/s (95× scalar); 189k Z-spread solves/s; full fit 5.8s; quote p99 0.72ms; 3× data, 1.8× time; full run ~60s.

### 7. Trade-Off Analysis & Scalability Limits
- The shared market error is one draw per snapshot, so single-day coverage swings (per-seed 82–95%).
- κ and drift are weakly identified when noise dominates; κ is floored at 1.
- Real data needs two fixes:
  - bands should condition on print age;
  - the regime multiplier needs a prior (one curve jump inflated it 26×).
- NSE publishes no ratings, so all bonds share one rating. Its thin G-sec slice jitters 20–40bp/day, so the curve pools 20 days of quotes.

At 10× scale the dense factor covariance and 15 calibration refits dominate. Remedy: Kalman smoothing (O(D)) and parallel folds; for streaming, refit nightly and serve `quote()` from cache.

### 8. AI Assistance Audit Log
Tool: Claude (Claude Code), used for design and code. Claims were validated against simulator truth. AI-introduced flaws found and fixed:
1. **Double counting** of prints in issuer and bond posteriors (67–83% coverage). Fixed with exact block BLUP and a parity test.
2. **Circular market level** biased the roll-forward. Fixed by profiling bond effects out.
3. **Drift collapsed to 0** (variance-scale noise subtracted from a MAD-scale moment). Fixed with size-class intercepts.
4. **κ instability.** Monte Carlo moved κ 13% between runs; κ < 1 gave 42% coverage under dark-issuer stress. Fixed with quadrature, multi-level matching and κ ≥ 1.
5. **Trade-order dependence**, caught by an invariance test. Fixed by canonical sorting.
6. **Collinear rating factor** on real data (one rating) inflated bands. Now disabled there, with a test.
