# F1b-1 plan: protocol contract (walk-forward and statistics)

**Amended on 2026-12-22: section m wins over sections c to j.**

Plan only (no code, no contract). Written by Claude in chat on 2026-11-27 against main `e2d4688`. F1b-1 is the first F1b sub-phase (decision 93): the protocol contract as a document, before any F1b code (spec Rollout 3). Every claim is labelled **tested** (how, how many), **taken over** (from where) or **reasoning**. Paths are relative to `experiments/strategy-destruction-filter` unless they start with `docs/`. Inputs: `docs/factory-spec-f1.md` (Robust evaluation, Rollout 3, D3, D4), ledger I60, I75, I84, I85, I89, I90, decisions 17-23, 37, 57, 93, and the prior-art report `docs/f1/f1b-prior-art.md` (commit 944dd22, taken over; reviewed by Claude on 2026-11-26).

## a. Scope

F1b-1 locks, in `docs/f1/f1b-1-contract.md`: the accounting that turns trades into one daily equity series per trial (I75 a), the walk-forward calendar with purge and warm-up (D3), the plateau selection rule, the statistics and their degenerate cases (D4), effective N, the trial key and history (I60), the kill layers and their precedence with `inconclusive` (decision 20, I75 F12, I84 b), the null-campaign and planted-edge design, the library rule, and which sub-phase each open gate blocks. Out of scope: code (F1b-2 to F1b-5), any look at holdout data, any data download. The contract is written before results and is never tuned on them (spec).

Sub-phases (decision 93): F1b-2 statistics with Python fixtures; F1b-3 walk-forward and trial registry; F1b-4 null campaigns and planted edge (CPU, memory); F1b-5 H3a futures 4h rerun with the spot diff. Each gets its own plan, estimate, Due at 1.5x and lookback.

## b. Code facts the contract replaces (tested on `e2d4688`)

Tested by reading the source and parsing the files with Node in the chat sandbox (one pass per file):

- `src/engine.mjs:444-520` `statsForTrades`: returns are per-trade `netR`; `sharpe = mean/sd*sqrt(trades)` (a t-statistic over trades, not a per-period Sharpe); `deflatedSharpe` is the proxy `sharpe - sqrt(2 ln N) * sqrt((1+0.5 sharpe^2)/(n-1))`, labelled `approximate_proxy`; max drawdown is taken over the closed-trade R sequence; no capital, no calendar.
- `src/engine.mjs:235-262`: one in/out split at 70 % of the candles, with purge and embargo counted in bars. Taken over (I75 a, engine.mjs:402-420): every signal is simulated as an independent trade, so trades overlap.
- `results/variant-registry.jsonl`: 400 rows; 399 distinct candidate + symbol + timeframe (one exact rerun); every row has period research 2021-10-18..2025-10-17; keys `utcTime, candidateId, variantId, params, symbol, timeframe, entryMode, costs, risk, maxBars, identity, candidateFamily, period, manifestSha256, engineSha256, metrics`; no market or instrument field; no daily series (metrics: trades, expectancyR, profitFactor, maxDrawdownR).
- The spec's "919 spot trials" is not a registry count: `src/run-queue.mjs:33` sets `trialCount = max(config floor, historical distinct variants + full queued batch)`; the 2026-10-17 queue run (`results/queue-run-2026-10-17.md`, line 7, and its JSON) has 521 historical distinct variants (union over earlier reports) + 398 queued items = 919, described there as a "conservative cross-family proxy, not formal DSR".
- `config.default.json` gates: minSample 80, minOutOfSampleSample 20, minDeflatedSharpe 0.35 (proxy scale), minProfitFactor 1.15, minExpectancyR 0.05, minOutOfSampleExpectancyR 0.01, maxDrawdownR 18, maxWorstSliceExpectancyR -0.25; costs fee 4 + slippage 3 bps per side (the spec's F1 futures cost is 5 + 3).
- `package.json`: 0 dependencies, 0 devDependencies.

## c. Calendar (tested by computation, Python `datetime`, one run)

Research window [2021-10-18 00:00, 2025-10-17 00:00) UTC = 1,460 days (the holdout starts 2025-10-17, F1a-2/F1a-4). With windows anchored on the 18th: first training [2021-10-18, 2022-10-18) 365 days; first test [2022-10-18, 2023-01-18) 92 days; last test [2025-07-18, 2025-10-17) 91 days (cut at the research end); 12 tests, 1,095 stitched out-of-sample days. This matches the spec text "12 test windows from 2022-10-18 to 2025-10-17".

## d. Size of the bar (tested by computation, scipy, 5 cases)

Assumptions: noise trials (variance of trial Sharpes V = 1/T), normal returns (skewness 0, kurtosis 3), T = 1,095 daily returns, DSR >= 0.95. Smallest daily Sharpe that passes, and the same times sqrt(365) for orientation only:

| Effective N | s0 (daily) | Minimum daily Sharpe | x sqrt(365) |
| ---: | ---: | ---: | ---: |
| 1 | 0 | 0.050 | 0.95 |
| 10 | 0.048 | 0.097 | 1.86 |
| 100 | 0.077 | 0.126 | 2.41 |
| 1,000 | 0.098 | 0.148 | 2.83 |
| 2,000 | 0.104 | 0.154 | 2.95 |

Reasoning: the bar depends on N mostly through the first factor of ten; how history without daily series is counted (P5, P6) moves N by hundreds and therefore matters. Real trial dispersion V larger than 1/T raises the bar further.

## e. Choices for Tomas (options and recommendation)

Each choice is one question; (a) is the recommendation. Numbers marked "proposal" are parameters the grill-me and the second opinion check before the contract.

**P1 Accounting (I75 a).**
- (a) One account per trial (a trial is one symbol, P6). Fixed reference capital and a fixed risk per trade on that capital, no compounding (Sharpe, DSR and all R metrics are then independent of both numbers). At most one open position per trial; a signal while a position is open is skipped and counted (`skipped_open_position`). Notional = risk / stop distance; peak and mean leverage reported; no cap and no liquidation (spec: F1 does not model liquidation). Daily mark at 00:00 UTC with the close of the 23:59 1m candle (the same trade-price proxy as funding); a missing mark is never forward-filled across a day (the day is unresolved, P7 L1). Daily return = change of marked equity / reference capital; every UTC day of the evaluated span counts, a flat day is 0. Costs 5 bps taker + 3 bps slippage per side on notional, every report also at 2x. Funding per the spec and the F1a-4 contract L2 event order (a fill within 15 s of a settlement counts on the side that pays; a missing proxy minute makes the payment unresolved). A position open at a window end closes at the last 1m close of that window. R gates (expectancy, PF) use executed trades in units of the fixed risk, costs and funding included; max drawdown <= 18 R is measured on the daily marked equity (the closed-trade drawdown is reported beside it).
- (b) As (a), but up to 3 concurrent positions per trial, each with the fixed risk.
- (c) Every signal its own position with the fixed risk, unlimited overlap (closest to today's engine; exposure is unbounded, so the series is not one tradable account).
- Why (a) (reasoning): the simplest account a person could trade; daily returns and R gates describe the same trades. Cost: the trade set differs from the current engine, so the spot side of the F1b-5 diff must be recomputed under the same accounting. A later family that needs concurrent positions gets a contract amendment.

**P2 Walk-forward calendar, purge and warm-up (D3).**
- (a) Calendar windows as in section c (anchor the 18th, 00:00 UTC; last test cut at the research end). Training metrics drop a trade whose natural exit falls after the training end (purge by event time, not a bar gap). A test window starts flat, nothing carries over from training; indicators of the selected variant warm up on the data before the test start; a position open at the test end closes there. Stitched result = the 12 test windows' daily returns in order (1,095 days); a test window without a selected variant is flat. Expanding sensitivity: training [2021-10-18, test start), same tests, reported only. Minimum trade counts (proposal): stitched out-of-sample >= 80 (config minSample); a window counts for consistency with >= 5; a slice is judged with >= 20, else greyed.
- (b) As (a), but training trades that cross the training end are closed at the training end instead of dropped.
- (c) Windows by fixed bar counts (library splitters) instead of calendar months.
- Why (a): literal spec; the prior art (Q3) found no splitter that purges by trade event time, and calendar months are not fixed bar counts.

**P3 Plateau selection inside training (D3).**
- (a) Neighbour = one grid step in exactly one ordered parameter (categorical values have no neighbours across values). A variant qualifies when it and every existing one-step neighbour pass the training filter (trades >= minimum, expectancy after costs > 0, PF >= 1.15). Among qualifying variants pick the highest minimum of training daily Sharpe over the variant and its neighbours (maximin). Tie: lower index in the frozen grid order. None qualifies: `nothing_qualifies`, the test window is flat and counted.
- (b) Same qualification; pick the highest own training Sharpe.
- (c) Geometric centre of the largest connected region of passing variants.
- Why (a): it prefers a stable neighbourhood over a single peak and is fully deterministic; (c) needs a distance on mixed parameter scales (reasoning; no source defines this, prior art Q9 gap 3).

**P4 Statistics and degenerate cases (D4).**
- (a) Daily Sharpe = mean / standard deviation (ddof 1) of the stitched daily returns, not annualized. PSR and DSR with the paper formulas (prior art Q1). Skewness and ordinary kurtosis as biased sample moments (fixed in F1b-2 by fixtures). V = variance (ddof 1) of the daily Sharpes of all trials with a daily series over the same 1,095 out-of-sample days (each fixed variant run over all test windows), so s and V share one period. Effective N < 2 gives s0 = 0 with a flag. Serial dependence: when the lag-1 autocorrelation r1 of the daily returns is > 0, T is replaced by T (1 - r1) / (1 + r1) (never raised when r1 <= 0); both T are reported. Degenerate cases (T < 30, zero variance, non-finite moments, a denominator <= 0, V = 0 with N >= 2) give `inconclusive` with a reason code, never a pass, never clamped.
- (b) As (a), without the autocorrelation adjustment (T = days; r1 reported only).
- (c) As (a), but V from each trial over the full research window.
- Why (a): multi-day holds make daily returns autocorrelated, and the adjustment only makes the bar stricter (reasoning: AR(1) effective sample size; no primary source read in F1b, check in the second opinion). It is not in D4's wording, so it needs a decision row.

**P5 Effective N (D4).**
- (a) One more attempt (at most two tries, open sources only, no paid access) to read the ONC primary text (Lopez de Prado and Lewis, 2019) by a web-research agent document; if readable, ONC as specified; if not, deterministic agglomerative clustering (average linkage on distance sqrt((1 - rho)/2), number of clusters chosen by the mean silhouette, no random restarts). In both cases the bar uses the larger of the clustering N and the eigenvalue estimates (Nyholt, Li-Ji, Galwey; prior art Q2), so a stricter estimate wins; raw N is reported beside it. Correlations on the common 1,095 days. Trials without a daily series: recompute those with a reproducible identity (the 400 registry rows have params, costs, risk, manifest and engine hashes) under P1 on their own market; count the rest (legacy report variants) 1:1 as independent.
- (b) As (a), clustering only, no eigenvalue maximum.
- (c) Eigenvalue estimates only (no clustering; departs from D4's wording).
- Why (a): ONC is named by the spec but unread (prior art Q2: two failed retrievals); the maximum guards against a method that understates N; counting unknowns 1:1 never lowers the bar silently.

**P6 Trial key and history (I60).**
- (a) Trial key = sha256 of canonical JSON of {family, rule-code hash over every imported module (I75 b), params, symbol, timeframe, instrument (exchange, market, contract), entry mode, exit and risk params}. Not in the key: data window (the same rule on new data is the same trial, a new evaluation), cost multiple (2x is a report), accounting version (a recomputation is not a new trial). Exact rerun (same key, manifest and engine hash) = technical repeat, not counted. Raw N = distinct evaluated keys over the full registry history, spot included; reserved grid size reported, not counted. An engine change that leaves every trade identical (shown by a test) keeps the key through an alias row. The 521 legacy report variants are imported as `legacy_report` rows; the number 919 is never used again.
- (b) As (a), but raw N counts the reserved grid (queued but not evaluated) as well.
- (c) Key without instrument (today's `distinctVariants`), rejected by I60.
- Why (a): it matches the spec ("an exact rerun is not a new trial"; spot trials carry over) and I60, and keeps recomputations from double counting.

**P7 Kill layers and `inconclusive` (decision 20, I75 F12, I84 b).**
- (a) Every evaluation records all reason codes. L0 invalid (data, identity, lookahead or accounting failure, unresolved input); L1 inconclusive (too few trades, insufficient history such as HYPE, degenerate statistics, unresolved marks); L2 rejected_economic (stitched expectancy after costs <= 0, PF < 1.15, max drawdown > 18 R); L3 rejected_statistical (DSR < 0.95 on effective N); L4 rejected_fragile (proposal: fewer than half of the counted test windows positive, or a judged slice with expectancy < -0.25 R). A rejection counts as proven only when the trade minimum is met. Final status: L0, else the first proven of L2, L3, L4, else L1 if any inconclusive reason, else pass. An inconclusive result is retested only on new data under a locked rule. 2x costs, the expanding sensitivity and the latest research period are reported, never gates.
- (b) As (a), and a 2x-cost expectancy <= 0 is an L4 reason.
- (c) Stop at the first failing layer (fewer reason codes).
- Why (a): decision 20 says inconclusive never overrides a proven failure; all reason codes are needed for the lookback and the kill statistics. The grill-me (I84 b) tests the layers with cases before the contract.

**P8 Null campaigns and planted edge (spec Rollout 3 acceptance).**
- (a) Unit = one complete frozen campaign through the whole funnel (walk-forward, plateau, effective N, gates, kill layers); false pass = a campaign whose procedure ends in pass. Two null types: N1 real research data with random entry times and random direction 50/50 (no edge before costs by symmetry), the family's exits, costs and sizing; N2 synthetic zero-drift paths, a stationary block bootstrap of de-meaned 1m log returns with whole-day blocks drawn jointly for all symbols, running the real H3a families. 300 campaigns per type, seeds registered before the run; acceptance per type: one-sided 95 % Clopper-Pearson upper bound <= 5 %, that is at most 8 passes of 300 (tested by computation). Effective N as in a real campaign at that time (history included); also reported with the campaign's own trials only. Planted edge in N2 paths: a known pattern followed by a fixed drift; power target >= 80 % at one effect size fixed before the run, also reported at two smaller sizes. No extension of the count after a look.
- (b) As (a), 200 per type (at most 4 passes), with an extension to 500 registered in advance.
- (c) N1 only.
- Why (a): N1 alone keeps real dependence but the random timing can still load on volatility or funding; N2 removes drift by construction (prior art Q5). 300 gives a bound that can pass with a few false passes; CPU per campaign is measured in F1b-3, and a count that does not fit is re-decided before F1b-4 starts.

**P9 Libraries (decision 17).**
- (a) Own Node code for the Normal CDF and quantile (a published algorithm with its test values in the contract), moments, Sharpe, PSR, DSR, autocorrelation, agglomerative clustering with silhouette, symmetric eigenvalues (Jacobi) and a seeded RNG; the F1 package stays at 0 npm dependencies. Python fixtures on the PC with candidate pins numpy 2.5.5, scipy 1.18.1, arch 9.0.0, scikit-learn 1.9.1 (re-checked at the F1b-2 start); vectorbt, pypbo and mlfinlab are not used (licence restrictions, prior art Q8).
- (b) jstat + ml-matrix + seedrandom pinned (0, 2 and 0 direct dependencies, prior art Q7) instead of own code for those parts.
- (c) @stdlib components.
- Why (a): independent Python fixtures check own code; no new supply chain. Risk: Jacobi on a matrix of about 1,500 trials may be slow; F1b-2 measures it and (b) for eigenvalues only is the fallback by decision.

**P10 Which sub-phase each open gate blocks (decisions 57, 93).**
- (a) F1b-1 itself settles I75 (a) (P1), I60 (P6) and the kill layers (P7, grill-me I84 b). F1b-2 uses synthetic fixtures only, no data gate. F1b-3 takes I90 as a design input and measures the memory peak before F1b-4. The first F1b step that reads real research data (an F1b-3 integration run or N1 in F1b-4, whichever comes first) waits for I85 (XRP eligibility or XRP out of F1b), I89 (E1 and E2 bars) and the Vision daily-versus-monthly part of I84 (a).
- (b) All of I85, I89, I84 (a) and I90 before F1b-2 starts (the literal reading of decision 57).
- (c) As (a), but I90 also before F1b-2.
- Why (a): F1b-2 and the F1b-3 component tests read no market data, so data gates cannot change them; (a) amends decision 57 and needs a decision row.

## f. Contract outline (`docs/f1/f1b-1-contract.md`)

Sections: 1 the choices with Tomas's approval verbatim (decision 24); 2 accounting (P1) with the event-order table; 3 calendar and purge (P2) with the 12 window boundaries; 4 plateau rule (P3) with a worked grid example; 5 statistics (P4) with formulas, estimators, statuses and one hand-computed example; 6 effective N (P5) with the history rule; 7 trial key and registry fields (P6); 8 kill layers and precedence (P7) with a case table from the grill-me; 9 null campaigns and planted edge (P8); 10 library rule and fixture list (P9); 11 gate map (P10); 12 what the contract does not claim.

## g. Prior art (decision 37)

Taken over from `docs/f1/f1b-prior-art.md`. Used as formulas: PSR and DSR (Q1, primary PDFs; Claude checked the DSR threshold and the non-annualized Sharpe against the primary PDF on 2026-11-26). Reference only: skfolio, scikit-learn, vectorbt splitters (Q3); arch SPA, StepM, MCS, PBO (Q4, not gates: DSR stays the bar under D4); accounting frameworks (Q6); Python pins (Q8). Rejected for production: vectorbt, pypbo, mlfinlab (licences). Not verified and carried as risks: ONC text (P5), White, Hansen and Pardo full texts, any erratum of the PSR or DSR papers.

## h. Review steps and order

1. Tomas answers P1-P10 (question tool); answers go into this plan as section l, then the plan is committed to main (docs only).
2. Grill-me on the kill layers and degenerate cases (I84 b): Claude writes the case list; an agent or a second model answers case by case against the plan.
3. Second opinion on the whole plan by an independent model or agent, at most 3 rounds (decision 65); its report is committed.
4. Decision rows for the choices and the amended decision 57 (P10), then the contract commit with the approval verbatim (decision 24); MAP Due line updated.

## i. Hours estimate (decisions 44, 46, 63)

Claude hours for F1b-1 (reasoning, s101 estimate kept): prior art 3 (done 11-26), this plan 8, grill-me 2, second opinion 5, decisions + contract + docs run 4; total about 22 h. Wall clock from 944dd22 (2026-11-26 22:59 UTC): about 10 days; Due at 1.5x: 2026-12-11 23:00 UTC (preliminary until this plan is approved). Main and side capacity follow decision 89; the 0b spec date is decided on 2026-11-29 (decision 92).

## j. Not verified (carried into the contract as risks)

ONC algorithm and its cluster-to-N conversion; the AR(1) adjustment's source; estimator conventions of the moments against the papers' own code; CPU per campaign and the memory peak of a trial matrix (I90); compatibility of the Python pins on the PC; whether the legacy report variants can be rebuilt; the planted-edge effect size.

## k. Ledger and decision rows to file (next docs run)

Decision rows: P1-P10 as answered; the amendment of decision 57 (P10 a); the T adjustment (P4 a) and the eigenvalue maximum (P5 a) as additions to D4's wording. Ledger: I60 and I75 (a), (d), F12 point to the contract; I90 gets "measured in F1b-3"; new item: import of the 521 legacy report variants (P6).

## l. Tomas's choices (2026-11-27 20:16 UTC, question tool in chat)

P1 (a), P2 (a), P3 (a), P4 (a), P5 (a), P6 (a), P7 (a), P8 (a), P9 (a), P10 (a): every recommendation, as written in section e. Provisional until the grill-me and the second opinion (section h); a change after them comes back to Tomas as a question.

## m. Amendment 1 after the grill-me (2026-12-22)

Source: `docs/f1/f1b-1-grill-me-2026-12-22.md` (commit 5d771d0, 48 cases, answered by the VPS agent) compared with Claude's own key written before the answers. 41 of 47 comparable answers agree; the 6 others (B3, C8, C9, C10, D7, D8) come from unclear plan text, not from arithmetic. Where this section conflicts with sections c to j, this section wins. Items m1 to m3 are choices; m4 to m21 close gaps. **Tomas approved m1, m2 and m3 one by one and m4 to m21 as a package (2026-12-22, about 13:19 UTC, question tool in chat ralph_106_plan).** Provisional until the second opinion; a change after it comes back to him as a question. The same day he removed the fixed Due date of F1b-1: correctness goes first (decision 102, to be recorded).

### Choices

- **m1 Dispersion of trials (C5, C7; changes P4 a).** V is the larger of (i) the variance (ddof 1) of the daily Sharpes of one series per cluster, the equal-weight mean of the members' daily returns, using the clusters of P5, and (ii) 1/T with T = the unadjusted number of common days. With fewer than two clusters V = 1/T, flagged. Reason: P5 counts clusters, P4 counted every variant, so near-copies lowered the bar. **Tested** in chat (Python, synthetic normal returns, 50 independent trials): 500 added clones moved s0 from 0.062-0.072 to 0.022-0.025 under the old rule and from 0.069 to 0.068-0.072 under m1 (3 seeds, average linkage and silhouette, Galwey maximum); with 200 clones the best pure-noise trial passed DSR >= 0.95 in 12.75 % of 400 repetitions under the old rule and in 0 % under m1 (cluster membership given, not estimated). The floor also makes "V = 0" and "V undefined" impossible.
- **m2 Status `not_proven` (F1; changes P7 a).** L3 splits. All of L0, L1, L2 and L4 clean and DSR < 0.95: if PSR against 0 is >= 0.95 the status is `not_proven`, otherwise `rejected_statistical`. `not_proven` never goes to the holdout, changes no bar and stays in the registry and in raw N. It says that the economics look good but the evidence does not clear the bar. Whether such a result may enter a forward-only test is a later decision. Reason, **tested** by two independent calculations: with effective N = 600, a true +0.20 R per trade and 300 trades, DSR >= 0.95 is reached in about 1 % of cases. Every L3 result reports the detection power at the observed trade count.
- **m3 Several symbols (D6; completes P1 a, P8 a).** Every symbol has its own procedure and its own status; a candidate goes on only for the symbol on which it passed. The report shows the other core symbols and the cross-checks (XRP, DOGE) beside it, without a gate. In a null campaign a pass on any core symbol makes the whole campaign one false pass.

### Kill layers

- **m4 L0 and L1 (C8, C9, C10, C11).** L0 is for wrong inputs or wrong code: checksum, identity, lookahead, an accounting identity that does not add up, a result that cannot be reproduced. A market price that does not exist is L1: `unresolved_mark` (no 23:59 close on a day that ends with an open position) or `unresolved_funding` (no proxy minute at a settlement with an open position). A day without a position needs no mark and is 0. Economic gates are computed on the trades without an unresolved item and may still reject. **Tested**: in the research entries of `manifest-f1-1m.json` BTC, ETH, SOL, XRP and DOGE miss 0 daily closes and 0 proxy minutes on the 8-hour grid.
- **m5 Drawdown (A2, A4).** A marked drawdown above 18 R is proven at any trade count, because more data cannot shrink it. The other L2, L3 and L4 reasons still need 80 stitched trades.
- **m6 Contaminated result (A10).** Under L0 the other codes are recorded as `contaminated`, never as proven. The invalid key stays in raw N; the corrected rule has a new code hash and is a new trial.
- **m7 Reruns (D8).** An exact rerun with a different result is L0 `not_reproducible`; both outputs are kept and neither replaces the other.
- **m8 Insufficient history (D7; spec D2).** Without all 12 test windows there is no stitched result: status `inconclusive`, reason `insufficient_history`, no gate is computed, the metrics are information only.
- **m9 Denominator (C3).** With biased moments of one series the PSR denominator term cannot be negative (proved independently by Claude and the agent). Zero within 1e-12 is L1; below -1e-12 is L0, a code error.

### Windows, slices, selection

- **m10 Counted windows (B1, B3).** A window counts for consistency only with at least 5 trades; a window without a selected variant does not count, its days enter the series as 0. Consistency needs at least 6 counted windows, otherwise L1 `too_few_counted_windows`. "Counted" in P3 means that such windows are reported by number.
- **m11 Training minimum (B9).** 30 trades in a 12-month training window, for the variant and for each neighbour (80 stitched trades in 36 months are about 27 a year). The expanding sensitivity uses the same rate per year.
- **m12 No neighbours (B10).** A variant without any existing neighbour may qualify; the report carries the flag `no_plateau_evidence`.
- **m13 Profit factor (B11).** Gross loss 0 with gross profit > 0 passes the PF gate; no profit and no loss fails it. A training Sharpe that is not finite does not qualify.
- **m14 Nothing selected (B4, B5).** No selection in all 12 windows: `inconclusive`, reason `nothing_qualifies`. A pass whose last selection (final 12 research months) finds nothing keeps the status pass with `no_candidate`; nothing goes to the holdout.
- **m15 Slice label (F3).** A trade belongs to the slice that was valid at its signal bar.

### Trials and time

- **m16 Procedure key (D5).** The procedure has its own typed key {type procedure, family, grid hash, selector version, calendar, symbol, timeframe, instrument}. The final status belongs to the procedure. Fixed variants get metrics and reason codes, never a pass. Raw N counts the evaluated variants plus the procedure; V and the correlations use the variants only, one series per key from its latest accounting and engine version.
- **m17 Registry snapshot (D3, D4).** A verdict uses the registry frozen after the last variant of its own campaign and stores the snapshot hash. A verdict never changes afterwards. Before a holdout look the DSR is recomputed on the registry of that day and must still be >= 0.95.
- **m18 Retests (D1, D2).** F1 has no retest: the research window is fixed and later data are sealed. New research data need a new window by decision; the retest is then judged on the whole new window and adds 1 to raw N.
- **m19 Trials without trades, small N (C4, C6).** A variant that never trades counts 1:1 in raw and effective N and is left out of V and the correlations (38 of the 400 registry rows have 0 trades, tested). With raw N >= 2 the effective N is at least 2; s0 = 0 only for raw N = 1.
- **m20 Serial dependence (C1, F2; corrects P4 a).** The adjustment stays as cheap insurance, but the reason in P4 is wrong: daily marked returns of multi-day positions on a random walk are not autocorrelated (two simulations, mean r1 between -0.003 and +0.003). It costs about 2 to 3 % of T on average. r1 = sum of lagged products of the demeaned series divided by its sum of squares, over all days. The guard T < 30 uses the adjusted T.

### Null campaigns

- **m21 (E2, E3, F3).** Every null and planted-edge report shows the full distribution of final statuses. A missed power target means that the F1b-4 acceptance "a planted edge is found" fails: stop, Tomas decides, and a changed design runs with new registered seeds. N1 entry times are drawn uniformly without replacement from the closed signal bars of the window, as many as the real family has trades, under the one-position rule.

Left to the sub-phases as spec items: canonical JSON and hash boundaries of the trial key (F1b-3); cluster count range, silhouette conventions and ties, where a tie takes the larger count (F1b-2). The silhouette count alone found only 15 to 21 of 50 independent trials (tested, 3 seeds), so the eigenvalue maximum of P5 (a) is needed, not optional.
