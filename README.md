# Systematic Strategy Lab

**Does a momentum filter add value after publication delays, costs and a shared risk budget?**

The main study compares a fixed momentum allocation with a static control on five public TSP fund NAV series. The confirmation estimates leave the incremental momentum advantage inconclusive.

**Evidence.** The main study models allocations on public historical NAVs. Additional tracks include licensed aggregate results and fully synthetic experiments, with each source identified below.

[Allocation results](reports/real/REPORT.md) · [Methods](docs/METHODS.md) · [Reproduce](#reproduce-the-real-study) · [Research tracks](#research-tracks) · [Research directory](https://github.com/Mingju-Zhang-CBS/Quant)

## The result worth reading

In the **2020–2025 chronological confirmation window**, the fixed momentum allocation returned **30.69%**, versus **33.97%** for the static control using the same risk-budget procedure. The annualized paired daily log-return difference was **−0.42 percentage points**, with a 95% moving-block interval of **[−3.23, +2.33] percentage points** using 20-session blocks. The 63-session interval also contains zero. All nine predefined cost/delay scenarios produced a negative confirmation difference.

**The evidence does not establish an incremental momentum advantage.** A useful implementation can expose an economically weak hypothesis. These are modeled allocations on real fund NAVs, not observed fund trades or independently unseen future performance.

![Actual fund NAVs, modeled portfolio wealth and drawdown](reports/real/performance.png)

## Reproduce the real study

Use **Python 3.12**. Install the tested dependency closure in a fresh environment:

```bash
python -m venv .venv
# Activate .venv using your shell's standard activation command.
python -m pip install -r requirements.lock.txt
python -m pip install --no-deps -e .
python -m pip check
python -m pytest
python -m strategy_lab --real --output local-runs/real
python examples/explain_nav_transfer.py
```

The research command reads the checked-in snapshot and needs **no network, key, paid service or GPU**. Choose a new empty output folder for each run; existing results are not silently overwritten. The [checked-in report](reports/real/REPORT.md) contains four strategies, three chronological windows plus a full-period summary, 22 yearly slices, both uncertainty intervals and all nine stress scenarios. Configuration, data, code and generated-file fingerprints accompany the output.

## Research tracks

| Study | Question | Evidence and entry point |
| --- | --- | --- |
| TSP NAV allocation | Does momentum add value under a shared risk budget? | [Public historical NAV study](reports/real/REPORT.md) |
| ETF dual momentum | What does the cash gate add to relative momentum at a next-session close? | [Published WRDS-based historical findings](reports/dual-momentum/REPORT.md) |
| Portfolio construction | How sensitive is allocation to noisy return and risk estimates? | [Synthetic robust-allocation experiment](reports/allocation-synthetic/REPORT.md) |
| Regimes and breakout | Does a causal HMM gate add value beyond smoothing or volatility sizing? | [Synthetic trend](reports/regimes-synthetic/REPORT.md) and [synthetic transfer study](reports/breakout-synthetic/REPORT.md) |
| Commodity curves | Can a funded account roll or retire risk within liquidity and delivery constraints? | [Synthetic futures accounting](reports/commodities/REPORT.md) and [joint stress](reports/commodity-joint-stress-synthetic/REPORT.md) |
| Intraday execution | Which quotes were available after the signal and inside the capacity constraints? | [Source audit](docs/INTRADAY_EVIDENCE.md) and [synthetic execution results](reports/intraday-synthetic/REPORT.md) |

<details>
<summary>Read the extension designs, commands, and validation links</summary>

### ETF dual momentum / WRDS replication

The [dual-momentum study](reports/dual-momentum/REPORT.md) holds eight ETFs and
one next-session execution rule fixed. The cash gate reduced volatility and
month-end drawdown, but lagged both relative-only and trailing-exposure
controls on compound growth and excess Sharpe. The report also traces the
REM March 2020 discrepancy to distribution adjustment conventions and
keeps the daily drawdown and same-gate ranking results visible.

### Robust allocation / How much does a noisy forecast move the portfolio?

The [allocation study](docs/ALLOCATION_RESEARCH.md) compares equal weight,
minimum variance, mean–variance, Black–Litterman, bounded risk budgeting and a
defined return-tilted risk-budget model. Named views reach a return-aware
objective; common covariance, concentration limits, risk scaling and next-close
funding make the comparison inspectable. Binding caps and rejected solver
results remain explicit.

The [invented experiment](reports/allocation-synthetic/REPORT.md) retains 23
fixed specifications, all cost/cash cases, forecast perturbations, risk
contributions and paired uncertainty. Every public number and figure in this
topic uses **synthetic inputs**; current-vintage real ETF observations and all
derived real findings remain private. [Chinese learning notes](docs/ALLOCATION_LEARNING_CN.md)
· [Sources](docs/ALLOCATION_PROVENANCE.md) · [Validation](docs/ALLOCATION_VALIDATION.md).

```bash
python -m strategy_lab.allocation --demo --output local-runs/allocation
python tools/verify_allocation_run.py local-runs/allocation
```

### Daily trend / Does an online HMM add value?

The [daily regime study](docs/REGIME_RESEARCH.md) compares buy and hold, volatility
control, raw momentum, a matched EMA, Kalman momentum and Kalman with a causal
HMM gate. Training excludes today's observation; state probabilities carry
forward; frozen targets execute at the next session close in funded model
total-return units. The matched EMA makes a useful control: fixed-variance
Kalman smoothing approaches the same filter.

The [public invented experiment](reports/regimes-synthetic/REPORT.md) retains all
288 method/period/scenario metric rows, 96 paired intervals and unfavorable
outcomes. Every public figure uses **synthetic inputs**. Separate current-vintage
Yahoo ETF research, inputs and derived real results stay private; no trading
alpha or complete historical PIT claim follows. [Chinese learning notes](docs/REGIME_LEARNING_CN.md)
· [Reference and contribution](docs/REGIME_PROVENANCE.md) · [Tests](tests/test_regimes.py).

```bash
python -m strategy_lab.regimes --demo --output local-runs/regimes
python tools/verify_regime_run.py local-runs/regimes
```

### HMM transfer / Does the gate help a breakout signal?

The [breakout transfer study](docs/BREAKOUT_RESEARCH.md) freezes the existing HMM
and replaces momentum with a prior-high/low channel. A four-way comparison
separates the state gate from volatility sizing, with fixed window and pulse
sensitivities. Parent state probabilities, fitted parameters and shared control
accounts are checked against the earlier experiment.

The [invented report](reports/breakout-synthetic/REPORT.md) retains all 864 metric
rows and 480 paired intervals. **Every public figure is synthetic**; real OHLC,
models and derived findings stay private. [Chinese notes](docs/BREAKOUT_LEARNING_CN.md)
· [Sources](docs/BREAKOUT_PROVENANCE.md) · [Validation](docs/BREAKOUT_VALIDATION.md).

```bash
python -m strategy_lab.regimes.breakout --demo --parent local-runs/regimes --output local-runs/breakout
python tools/verify_breakout_run.py local-runs/breakout
```

### New study / Commodity curves: contracts before signals

An [eight-product futures accounting module](docs/COMMODITY_ACCOUNTING.md) connects
contract identity and delayed information to safe delivery exits, independent-leg
costs and a funded daily ledger. Its **public results are synthetic**: fixed near/far
requests, model collateral and deliberately retained failures. Licensed WRDS/LSEG
audit work stays private; historical commodity strategy performance is not claimed.
[Methods](docs/COMMODITY_ACCOUNTING.md) · [Results and failures](reports/commodities/REPORT.md) · [Input specification](docs/COMMODITY_INPUTS.md) · [Tests](tests/test_commodities.py)

The [exploratory research runner](docs/COMMODITY_RESEARCH.md) connects carry,
trend and basis-momentum with same-contract return histories, integer risk
allocation and stopped funding paths. It makes the scheduled-calendar and
collateral assumptions explicit. The [public demonstration](reports/commodity-research-synthetic/REPORT.md)
is entirely invented; licensed real-reference findings remain private. Run the
[signal example](examples/explain_curve_signals.py) or the complete offline study.

**Execution matters:** the [exit-first comparison](docs/COMMODITY_EXECUTION.md)
processes old-risk reductions before optional replacements, checks sustained
lagged liquidity and prevents backward maturity rolls. The original coupled
baseline is retained. [Run and inspect the invented example](reports/commodity-exit-priority-synthetic/REPORT.md);
neither a correct ledger nor a longer surviving path establishes tradable alpha.

The [paired retirement extension](docs/COMMODITY_STAGED_EXITS.md) diagnoses old
legs, latches capacity-sized reductions across days and tests a fixed early-exit
rule. [Invented results](reports/commodity-staged-exit-synthetic/REPORT.md) retain
fees, rejections and failed paths; all previous baselines remain reproducible.

The [entry/exit budget study](docs/COMMODITY_ADMISSION.md) checks total proposed
exposure before opening, using the same retirement lead and weaker-leg capacity.
[Invented results](reports/commodity-entry-budget-synthetic/REPORT.md) distinguish
admission, modeled fills and failed requests; old retirement baselines remain.

## Does the exit survive a shock?

The [post-admission stress study](docs/COMMODITY_STRESS.md) fixes next-session
capacity cuts and announced proxy-reserve increases before comparing outcomes.
Paired reductions can receive a smaller actual slice; new risk cannot bypass
an old exit. A risk-buffer breach is distinct from cash collateral shortfall.
[Invented results](reports/commodity-stress-synthetic/REPORT.md) preserve all
fixed scenarios, while the previous admission baseline remains reproducible.

### Longer outages, adverse prices and cash sufficiency

The [joint-stress study](docs/COMMODITY_JOINT_STRESS.md) extends zero offered
supply to 10/20 scheduled sessions and combines it with fixed adverse leg-price
steps and a 40% proxy reserve. It preserves paired reductions, unchanged delivery
boundaries, residual positions and simultaneous failure causes. Price offsets
persist after liquidity returns. The [72-path invented demonstration](reports/commodity-joint-stress-synthetic/REPORT.md)
retains 29 failures and distinguishes cash shortfalls from exit failures; these
are synthetic outcomes. No cross-strategy performance inference is made from
account-specific adverse worlds. Earlier baselines remain unchanged.



### Connect new risk to exit time and cash

The [joint admission buffer](docs/COMMODITY_RESILIENT_ADMISSION.md) adds a fixed
20-session outage allowance and a single portfolio cash envelope for adverse VM,
proxy collateral, funded transition/exit fees and retained cash. Expected old-position exits
release no budget; refusals preserve paired reductions. The [invented comparison](reports/commodity-resilient-admission-synthetic/policy_comparison.png)
shows completion together with control exposure, rather than ranking stopped
paths by returns. The [complete invented experiment](reports/commodity-resilient-admission-synthetic/REPORT.md)
and original joint-shock failures remain separate and reproducible.

## Intraday execution: a separate research track

[Source evidence in practice](docs/INTRADAY_EVIDENCE.md) examines nanosecond remainders, dated self-NBBO source selection, exact lot identities and the difference between a distribution schedule, an amount and a release timestamp. Official exchange listings add a separate publication clock to selected issuer amounts; alternate declaration dates remain a separately labeled sensitivity. The [invented worked report](reports/intraday-evidence-fixture/REPORT.md) shows how an apparently eligible rounded quote can precede the order. Source corrections retain the frozen trading rules and original failed accounts; the complete ten-year historical evaluation remains gated.

The [intraday study](docs/INTRADAY_RESEARCH.md) reconstructs SPY breakout logic with quote-after-signal execution, displayed capacity, funding and retained failed exits. [Six fixed offline runs](reports/intraday-synthetic/REPORT.md) use invented inputs and preserve losses. The intended licensed SPY/QQQ history has separate coverage, auction, action and cash-reference gates; no long-history real performance claim is made.

[Source clocks and independent ledger checks](docs/INTRADAY_SOURCE_AUDIT.md) now connect date-effective identity, action units, declared release evidence and a separate cash opportunity-cost benchmark. [Invented known-answer examples](reports/intraday-data-fixture/REPORT.md) show why correct dividend amounts can still be unavailable at decision time. Incomplete or stopped private replays are not promoted into completed performance evidence.

</details>

## Read the information clock before the performance curve

![Observation, publication, request and posting](assets/workflow.svg)

The signal uses observations through **t**. A complete intervening NAV session is reserved for publication, targets are frozen after it, and a request is modeled at **11:00 New York time on t+2**, before that day's NAV is known. Posting at the closing NAV is an ordinary-processing assumption. The report also shows three- and five-session delays.

Historical publication timestamps and release vintages are unavailable. This conservative lag cannot eliminate unknown historical revisions. The protocol was recorded before this implementation calculated returns; development (July 2004–2014), validation (2015–2019) and confirmation (2020–2025) remain **historical temporal checks**, not prospective proof. No setting is selected from the confirmation results. Covariance uses only trailing observations and holdings continue across window boundaries.

## Income, costs and funding

TSP share NAVs already incorporate investment income and fund expenses. The real study adds **zero separate dividends**, **zero extra fund-expense debit** and **zero extra cash-interest credit**. G is a specific reserve fund earning its observed NAV return; it is not a universally accessible cash account. Underlying dividend ex/pay dates cannot be recovered from these fund NAVs.

The base stress charges **3 bp per gross dollar bought or sold**, including the reserve leg; it is not an actual TSP commission or measured bid/ask spread. At each transfer:

```text
after-fee value + modeled fee = pre-transfer value
fee = friction rate × sum(abs(new dollar holdings − old dollar holdings))
new units = frozen target percentage × after-fee value / posting NAV
```

For example, transferring $100,000 from G to C at 10 bp per leg leaves **$99,800.20** invested and pays **$199.80**. A subsequent 2% accumulation-NAV increase produces **$101,796.20**; adding a separate 2% dividend would double-count income. See the [executable example](examples/explain_nav_transfer.py).

![Paired uncertainty, including insignificant results](reports/real/uncertainty.png)

## Scope, source and honest limits

The snapshot contains independently transcribed **public numerical facts** from the [official TSP service](https://www.tsp.gov/share-price-history/). The [rights record](DATA_RIGHTS.md) documents the factual-data/U.S.-government-work basis, attribution and exclusions; it does not invent a Creative Commons license for TSP or relicense third-party index data. Fund units are available only to eligible plan participants. Whole-percent targets and monthly transfer-count audits approximate core rules; fractional-unit rounding, exceptional processing, taxes, contributions and withdrawals are outside scope. This is not an ETF execution or complete participant-account simulator. The I Fund's benchmark changed during 2024.

The [legacy synthetic study](reports/demo/REPORT.md) remains a separately labeled accounting demonstration. Its raw-price engine tests split units, ex-date dividend receivables and delayed payments; its SPY/IEF/GLD/DBC/QQQ labels are simulated roles, not actual ETF histories. Run it with `python -m strategy_lab --output local-runs/synthetic` and `python examples/explain_accounting.py`. Its older static control has a different risk procedure and is not the real study's comparison.

## What I built, and what it demonstrates

|Capability|Concrete implementation|Why it matters|
|---|---|---|
|Investment research|Fixed momentum, a shared-risk-budget static control, C and G buy-and-hold|Compare the signal with both a fair process control and opportunity cost|
|Financial data judgment|5,639 common NAV dates, source fingerprint, rights record and explicit current-vintage limitation|A downloadable file is not automatically a point-in-time total-return dataset|
|Portfolio and risk|Long-only whole-percent targets, trailing covariance, risk scaling and a reserve sleeve|Translate a signal into a funded, constrained allocation|
|Implementation economics|Publication lag, frozen requests, later NAV posting and two-leg friction|Separate what was known from what was later paid|
|Statistical reasoning|Chronological windows, continuous holdings, yearly diagnostics and paired block intervals|Keep uncertainty, unfavorable periods and model-selection limits visible|
|Research engineering|Offline packaged snapshot, accounting tests, ledgers, source-bound manifests and CI|Make every displayed result inspectable and reproducible|

The independently written implementation covers the data contract, allocation/account engine, tests, experiment protocol, reporting and interpretation. Mingju Zhang selected the research direction; implementation, experiments and writing were AI-assisted, with personal review tracked separately. TSP supplies the public numerical NAV facts; upstream methods and Python libraries retain attribution. No employer code, recruiting task or licensed market-data feed is included.

## Continue the conversation

- [Methods and equations](docs/METHODS.md) — signal, units, risk, metrics and inference.
- [Numerical walkthrough](docs/WALKTHROUGH.md) — a request, funded transfer and NAV bridge.
- [Validation record](docs/VALIDATION.md) — leakage probes, conservation and installed-package checks.
- [Sources and contribution](docs/PROVENANCE.md) — data rights, public rules and boundaries.
- [Technical discussion](docs/DISCUSSION.md).

For investing and asset allocation, pair this with [Financial Text Validation](https://github.com/Mingju-Zhang-CBS/financial-text-validation). For markets and product risk, compare its funding logic with [Defined-Outcome Research](https://github.com/Mingju-Zhang-CBS/defined-outcome-research) and [Market Making Lab](https://github.com/Mingju-Zhang-CBS/market-making-lab).
