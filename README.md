# FlagIQ 🚩

> **"Don't deploy an AI decision strategy because it looks intelligent — or even because a single accuracy metric wins. Experiment via Flagsmith, verify downstream error guardrails, and ship only when safety passes."**

FlagIQ is an **evidence-driven experimentation and safety-gating platform** for automated & AI GitHub issue triage built for **Toggle Wars 2026 (WeMakeDevs × Flagsmith, Track 1 — Test Something Real)**.

### Too Long To Read (15-Second Jury Overview)

- **Problem:** Shipping an automated triage rule or AI policy without proving downstream safety leads to confident wrong answers (`54%+` false-answer rates on real bugs) and wasted engineering time.

- **How Flagsmith Powers It:** Every ticket hits Flagsmith's `triage_strategy` flag (`answer_first` vs. `clarify_first` 50/50 split), logging `$flag_exposure` and `decision_correct` conversions (`379` screened issues + `5` smoke checks = `384` benchmark-run, reaching `391` exposures with `40` vs `60` conversions unchanged after live `demo/` UI tests — `"demo_human_approval"` isolated).

- **Headline Finding (`ROLLBACK_SAFETY`):** `clarify_first` wins primary accuracy (`30.5%` vs `20.6%`, `P = 98.6%` local), **yet FlagIQ blocks deployment** because both policies violate the pre-registered `20%` `false_answer` limit (`54.2%` / `67.2%`) and fail all `5` Leave-One-Repo-Out folds.

- **Why Deterministic Baseline + Flagsmith Control Plane:** Zero-LLM heuristics ([flagiq/decision.py](flagiq/decision.py)) remove LLM stochasticity, while paired counterfactuals (`--local-preview`) carry more statistical power on static replay without split variance; Flagsmith serves as the live runtime control plane (dynamic routing, `$flag_exposure`, conversion tracking, instant rollback). Swapping in an LLM arm is an architectural seam, **not yet implemented or tested**.

- **Try Live:** [flagiq-f0rn.onrender.com](https://flagiq-f0rn.onrender.com) (full 379-issue dashboard live on all 3 tabs) · [MIT License](LICENSE)

---

## Judge Quick-Start (30-Second Review)

- **Live Deployed App URL:** https://flagiq-f0rn.onrender.com *(Live Flagsmith Cloud routing on Tab 1 + full 379-issue `ROLLBACK_SAFETY`, 5-fold LOO, and experimental validity results on Tabs 2 & 3)*
- **3-Minute Demo Video URL:** https://youtu.be/jXqwvGf9hE0

### 3-Command Local Verification
```bash
bash setup.sh                                    # 1. Create .venv, install requirements.txt, init .env, run 34 tests
.venv/bin/python scripts/validate_experiment.py  # 2. Prove blind evaluation, zero post-close leakage & temporal guard
.venv/bin/python app.py                          # 3. Open http://127.0.0.1:8501 & test 1-Click Judge Demo Scenarios
```
*(Repository includes the frozen 379-issue benchmark fixtures, `excluded_unknown.json`, and `audit_sample_50.json` so Render and fresh clones display identical results; run the reproduction pipeline below to re-scrape or rerun from scratch.)*

### Exact Flagsmith & Code Touchpoints
| Capability | File & Line | What Happens |
|---|---|---|
| Live experiment flag & exposure | [`app.py#L120`](app.py#L120), [`scripts/run_experiment.py#L201`](scripts/run_experiment.py#L201) | `fs.get_experiment_flag("triage_strategy", identifier=identity)` assigns variant & records `$flag_exposure` |
| Occurrence conversion event | [`scripts/run_experiment.py#L228`](scripts/run_experiment.py#L228) | `fs.track_event("decision_correct", identifier=identity)` emitted **only** on benchmark matches (`result.correct == True`) |
| Isolated demo human approval | [`app.py#L1439`](app.py#L1439) | Interactive `demo/` evaluations emit `"demo_human_approval"` separately — never contaminating `"decision_correct"` |
| Explicit event buffer flush | [`app.py#L1441`](app.py#L1441), [`scripts/run_experiment.py#L401`](scripts/run_experiment.py#L401) | `fs.flush_events()` drains buffered events before exit (`enable_events=True`) |
| Blind decision & outcome boundary | [`flagiq/decision.py#L196`](flagiq/decision.py#L196), [`flagiq/decision.py#L226`](flagiq/decision.py#L226) | `decision` locks strictly from creation-time signals before `real_resolution` or post-close fields are accessed |
| Deployment Eligibility Gate | [`flagiq/bayesian.py#L190`](flagiq/bayesian.py#L190), [`app.py#L185`](app.py#L185) | Separates Deployment Decision (`ROLLBACK_SAFETY` priority), Statistical Winner, Modeled Economic Preference, and 5-fold LOO checks |

---

## FlagIQ × Flagsmith Architecture

```mermaid
flowchart TD
    subgraph Sources["1. Incoming Tickets (Isolated Execution Paths)"]
        HIST["1a. Historical Benchmark Replay<br/>379 Screened Closed GitHub Issues<br/>(Replay IDs — Not Live Users)"]
        DEMO["1b. Interactive Demo Ticket (UI)<br/>demo/ Isolated Namespace"]
    end

    subgraph FlagsmithAssign["Flagsmith Cloud — Experiment Assignment"]
        FLAG["2. Flagsmith Flag Lookup<br/>get_experiment_flag('triage_strategy')<br/>Logs $flag_exposure"]
        VAR_A["3a. Control<br/>answer_first"]
        VAR_B["3b. Variant (Variant_1)<br/>clarify_first"]
    end

    subgraph FlagIQTriage["FlagIQ Platform — Policy Execution & Blind Evaluation"]
        DEC["4. FlagIQ Decision Engine<br/>Executes Assigned Policy Thresholds (config/policy.yaml)"]
        EVID["5. Evidence Extraction & Decision Evaluation<br/>Creation-Time Signals Only (Locked at decision.py L196)"]
        GATE["6. Human Approval / Override Gate<br/>Interactive Demo Triage Only (Never All 379 Benchmark Issues)"]
        RESULTS["Benchmark Outcomes Log<br/>fixtures/real_issues/results.json"]
    end

    subgraph FlagsmithEvents["Flagsmith Cloud — Conversion & Demo Audit Telemetry"]
        CONV["7a. Flagsmith Conversion Event<br/>track_event('decision_correct')<br/>Benchmark Matches Only"]
        DEMO_EV["7b. Flagsmith Demo Audit Event<br/>track_event('demo_human_approval')<br/>Isolated Interactive UI Only"]
    end

    subgraph FlagIQGate["FlagIQ Platform — Bayesian Analysis & Deployment Safety"]
        BAYES["8. FlagIQ Bayesian Analyzer (flagiq/bayesian.py)<br/>Beta-Binomial P(best), 95% CI & Modeled ROI"]
        SAFE["9. Independent Safety Guardrails<br/>Max 20% false_answer Cap, Sample Floor & 5-Fold LOO"]
        VERDICT["10. Final Deployment Verdict<br/>SHIP_WINNER | GATHER_MORE_DATA | ROLLBACK_SAFETY"]
    end

    HIST -->|"Benchmark replay"| FLAG
    DEMO -->|"Live UI check"| FLAG
    FLAG --> VAR_A
    FLAG --> VAR_B
    VAR_A --> DEC
    VAR_B --> DEC
    DEC --> EVID
    EVID -->|"Benchmark match (correct == True)"| CONV
    EVID -->|"All 379 benchmark outcomes"| RESULTS
    EVID -->|"Interactive demo ticket"| GATE
    GATE -->|"Approve (isolated demo/)"| DEMO_EV
    RESULTS --> BAYES
    RESULTS --> SAFE
    BAYES --> VERDICT
    SAFE -->|"Safety overrides accuracy winner"| VERDICT

    classDef flagsmith fill:#eef2ff,stroke:#4f46e5,stroke-width:2px,color:#1e1b4b
    classDef flagiq fill:#ecfdf5,stroke:#047857,stroke-width:2px,color:#064e3b
    classDef source fill:#f8fafc,stroke:#475569,stroke-width:1.5px,color:#0f172a
    classDef verdict fill:#fef2f2,stroke:#b91c1c,stroke-width:2px,color:#7f1d1d

    class FLAG,VAR_A,VAR_B,CONV,DEMO_EV flagsmith
    class DEC,EVID,GATE,RESULTS,BAYES,SAFE flagiq
    class HIST,DEMO source
    class VERDICT verdict

    style Sources fill:#f8fafc,stroke:#64748b,stroke-width:1.5px,color:#0f172a
    style FlagsmithAssign fill:#f5f3ff,stroke:#6d28d9,stroke-width:2px,color:#2e1065
    style FlagsmithEvents fill:#f5f3ff,stroke:#6d28d9,stroke-width:2px,color:#2e1065
    style FlagIQTriage fill:#f0fdf4,stroke:#15803d,stroke-width:2px,color:#052e16
    style FlagIQGate fill:#f0fdf4,stroke:#15803d,stroke-width:2px,color:#052e16
```

Flagsmith controls experiment assignment and captures exposure and conversion events. FlagIQ executes the competing triage strategies, evaluates experimental outcomes, performs Bayesian analysis and applies independent safety guardrails before recommending deployment.

- **Flagsmith Cloud Responsibilities:** Serves randomized multivariate `triage_strategy` assignments (`Control: answer_first`, `Variant: clarify_first`), logs `$flag_exposure`, and captures `"decision_correct"` (`occurrence` metric on historical benchmark matches only) alongside isolated `"demo_human_approval"` UI audit events.
- **FlagIQ Platform Responsibilities:** Enforces zero post-close leakage (`flagiq/decision.py`), keeps interactive UI human approvals (`demo/` + Step 6 Human Review Gate) strictly isolated from the 379-issue historical benchmark replay (`scripts/run_experiment.py`), computes Beta-Binomial posteriors and modeled economics (`flagiq/bayesian.py`), and enforces independent safety guardrails (`ROLLBACK_SAFETY` when `false_answer > 20%`).

---

## Methodology & Experimental Limitations (Read First)

Before interpreting the experiment numbers below, note four structural boundaries of this evaluation:

1. **Imperfect Single-Rater Ground Truth (50-Ticket Human Audit):** Automated benchmark labels are derived deterministically from historical GitHub issue metadata and resolution signals. A stratified 50-ticket human audit (sampled by [`scripts/scrape_github_issues.py`](scripts/scrape_github_issues.py)) conducted by **one rater unblinded to the automated labels** found **`42/50` (`84%`) strict agreement overall** (`ESCALATE`: `36/37`, `DUPLICATE`: `3/3`, **`ANSWER`: `3/10`**) — treating `36/37` as an upper bound pending multi-rater IRR. Primary `decision_correct` inherits `ANSWER` uncertainty, making the `ROLLBACK_SAFETY` verdict (driven by `ESCALATE` errors) the stronger claim.
2. **Mutable GitHub Issue Bodies:** GitHub's REST `/issues` endpoint returns the latest edited issue `body` rather than an immutable creation-time snapshot (`audit_sample_50.json` tracks `body_edit_marker` hints for manual inspection).
3. **Historical Replay vs. Paired Power & Live Users:** All **`379` screened historical GitHub issues** (from a `400`-issue target after excluding **`447`** ambiguous/bot/stale/`not_planned` issues) are historical tickets, **not** 379 live end-users. On a deterministic scorer replaying fixed issues, paired `--local-preview` evaluation (`21.4%` vs `29.3%`, `88/379` disagreements) has strictly higher statistical power without 189-vs-190 allocation noise; Flagsmith A/B is used here as the **runtime experimentation and telemetry control plane** required by Toggle Wars and future live/LLM arms (untested today).
4. **Statistical Winner ≠ Deployment Eligibility:** Passing all six pipeline validity checks guarantees causal hygiene (no post-close leakage, balanced covariates, temporal isolation), not ground-truth perfection — and winning on primary accuracy (`decision_correct`) never overrides operational error caps (`max_false_answer_rate = 20%` in [`config/policy.yaml`](config/policy.yaml)).

---

## Why Flagsmith Is Essential (Not a Superficial Toggle)

| Static Config / Hardcoded Thresholds | FlagIQ Closed-Loop Flagsmith Architecture |
|---|---|
| One hardcoded policy runs blindly forever; nobody measures whether guessing hurts users or engineers. | **Dynamic Policy Routing:** Every ticket hits `get_experiment_flag("triage_strategy")` to split screened historical issues 50/50 between `answer_first` and `clarify_first`. |
| Manual scripts cannot tie individual decisions back to randomized exposure cohorts. | **Live Conversion Ingestion:** `track_event("decision_correct")` feeds Flagsmith's Bayesian warehouse alongside local `evaluate_experiment()` ([`flagiq/bayesian.py`](flagiq/bayesian.py)). |
| Changing or rolling back a failing policy requires editing YAML/code and redeploying. | **Safety-Gated Control Plane:** Flagsmith reports primary statistical lift (`96%`), while FlagIQ blocks unsafe deployment (`ROLLBACK_SAFETY`) when false answers breach `20%`. |

## Target User & Human Outcome

Built for **open-source maintainers and on-call engineering leads** managing noisy issue queues:
- **False Escalations (`$45/ticket` modeled assumption):** Routing routine questions to senior engineers burns sprint capacity.
- **False Answers (`$25/ticket` modeled assumption):** Guessing on unresolved bugs without reproduction proof misleads users and erodes trust.

FlagIQ puts **fast-deflection (`answer_first`)** and **evidence-gated (`clarify_first` — refuse to guess without stack traces/repro proof)** behind Flagsmith's multivariate `triage_strategy` flag across **379 screened historical GitHub issues** (`400`-issue target; **`447`** ambiguous closures excluded as `UNKNOWN`), separating statistical accuracy from deployment safety.

---

## Experiment Results & Reconciliation (Nov 26 Run)

### 1. Flagsmith Cloud ↔ Local Reconciliation (`Nov 26 Baseline → Nov 28 Submission Snapshot`)
![Flagsmith Cloud Win Probability Panel](assets/win_probability.png)

> **Reconciliation Note:** Flagsmith Cloud tracks exact incremental telemetry without resetting benchmark conversions:
> - **Nov 26 (`12:38 UTC`, screenshot above):** **`384` enrolled** = **`379` screened historical issues** + **`5` pre-run smoke probes (`smoke/check#1..5`)** (`190` Control / `40` conv = `21.1%` vs `194` Variant_1 / `60` conv = `30.9%`, **`+46.9%`** lift, **`96%`** win prob).
> - **Nov 26 (`13:41 UTC` check):** **`385` enrolled** (`+1` `demo/` UI probe on `Variant_1`, `0` extra `decision_correct` events). The Cloud Hypothesis was updated cleanly in-place without resetting experiment data.
> - **Nov 28 (submission snapshot):** **`391` enrolled** after **`6` additional live `demo/` UI exposure checks** via localhost/Render (`190` Control / `21.1%` vs **`201` Variant_1 / `29.9%`**, **`+41.8%`** lift, **`95%`** win prob), while **`decision_correct` conversions stayed untouched at `40` vs `60`** — proving interactive UI testing never pollutes benchmark metrics.

| Arm | Screened Benchmark (`379` issues) | Smoke (`5`) + Isolated `demo/` UI (`7`) | Expected Flagsmith Total | Flagsmith Cloud (`Nov 28` Submission) |
|---|---|---|---|---|
| `answer_first` (`Control`) | `39 / 189` (`20.6%`) | `+1` exp, `+1` conv | `190` / `40` conv (`21.05%`) | **`190`** exposures, `40` conv (**`21.1%`**) |
| `clarify_first` (`Variant_1`) | `58 / 190` (`30.5%`) | `+11` exp (`4` smoke + `7` `demo/`), `+2` conv | `201` / `60` conv (`29.85%`) | **`201`** exposures, `60` conv (**`29.9%`**) |
| **Combined** | `97 / 379` | `+12` exp (`5` smoke + `7` `demo/`), `+3` conv | **`391`** enrolled | **`391`** enrolled, **`+41.8%`** lift, **`95%`** win prob |

### 2. Three Strictly Separated Decisions
![FlagIQ Dashboard Verdict and Modeled ROI](assets/flagiq_dashboard_verdict_roi.png)

1. **Statistical Accuracy Winner — `clarify_first` (`30.5%` vs `20.6%`):**
   - Local Beta-Binomial **`P(clarify_first > answer_first) = 98.6%`** (`+9.9pp`, `+47.9%` relative lift; 95% per-arm accuracy CIs `[15.4%, 26.9%]` vs `[24.4%, 37.4%]` via [`flagiq/bayesian.py#L63`](flagiq/bayesian.py#L63)).
   - *CI Note:* Flagsmith Cloud's wider 95% interval (`[-4.6%, 96.9%]` / `[-7.6%, 91.2%]`) bounds **relative lift percentage**, whereas FlagIQ's narrower intervals (`[15.4%, 26.9%]` vs `[24.4%, 37.4%]`) bound **individual arm accuracy proportions**.
2. **Modeled Economic Preference — `clarify_first` (`-$12.53` vs `-$15.66`/ticket modeled):**
   - Net modeled values on the 379-issue benchmark are **`-$2,960` / `189` tickets** (`answer_first`) vs **`-$2,380` / `190` tickets** (`clarify_first`), a `+$3.13/issue` relative margin → **`Projected relative economic advantage: $6,260/month`** at `2,000` issues/month under pre-locked configurable cost assumptions (`$45` FE, `$25` FA, `$15` correct in [`config/policy.yaml`](config/policy.yaml)). Notice both baselines lose value in aggregate — **this is a modeled risk-weight comparison, not verified operational savings, and not a deployment recommendation.**
3. **Actual Safety & Deployment Decision — `ROLLBACK_SAFETY` (`BLOCKED`):**
   - **Both strategies breach the pre-registered `max_false_answer_rate = 0.20` (`<= 1 in 5`) safety cap** ([`config/policy.yaml#L30`](config/policy.yaml#L30): `clarify_first` **`54.2%`**, `answer_first` **`67.2%`**). Because `false_answer` checks `decision == "ANSWER" and real_resolution == "ESCALATE"` ([`flagiq/decision.py#L228`](flagiq/decision.py#L228)), `ROLLBACK_SAFETY` is grounded primarily in the `36/37`-confirmed `ESCALATE` class rather than `ANSWER`.

#### Trivial-Baseline & Paired Sanity Check (`379` Screened Issues)
Because `281 / 379` (`74.1%`) screened closed issues are true `ESCALATE` bugs, **neither heuristic clears a zero-effort `"Always Escalate"` baseline** — reinforcing why deployment safety blocks both arms:

| Policy / Run Mode | Accuracy | False Answer Rate | False Escalation Rate | Modeled Net / Issue |
|---|---|---|---|---|
| `answer_first` (Flagsmith A/B, `n=189`) | `20.6%` | `67.2%` *(FAIL >20%)* | `2.1%` | `-$15.66` (`-$2,960`) |
| `clarify_first` (Flagsmith A/B, `n=190`) | `30.5%` | `54.2%` *(FAIL >20%)* | `5.8%` | `-$12.53` (`-$2,380`) |
| Paired `--local-preview` (`n=379`, `88` diffs) | `21.4%` vs `29.3%` | `68.6%` vs `52.8%` | `1.1%` vs `6.6%` | `-$15.32` vs `-$12.90` |
| **`Always Escalate` (trivial baseline, `n=379`)** | **`74.1%` (`281/379`)** | **`0.0%` *(PASS)*** | `25.9%` *(< 35% cap)* | **`-$0.51` (`-$195`)** |

### 3. Independent 5-Fold Leave-One-Repo-Out (LOO) Evaluation (`FAIL`)
`LOO: 5 folds evaluated independently. Statistical preference is not robust at the configured 90% threshold in every fold. Safety eligibility fails across folds.`
All **five** repository-exclusion folds independently fail safety eligibility (`47.6%–60.1%` false-answer rate vs `20%` max):
- Excluding `facebook/react` (`n=146, 153`): `P=98.9%`, `false_answer=60.1%` → `ROLLBACK_SAFETY`
- Excluding `flagsmith/flagsmith` (`n=157, 162`): `P=98.5%`, `false_answer=50.0%` → `ROLLBACK_SAFETY`
- Excluding `microsoft/vscode` (`n=152, 147`): `P=100.0%`, `false_answer=47.6%` → `ROLLBACK_SAFETY`
- Excluding `python/cpython` (`n=143, 136`): **`P=74.4%`** (`<90%`), `false_answer=58.1%` → `ROLLBACK_SAFETY`
- Excluding `vercel/next.js` (`n=158, 162`): **`P=87.9%`** (`<90%`), `false_answer=55.6%` → `ROLLBACK_SAFETY`

### 4. Stratified Complexity Results & Human Audit Caveats
![FlagIQ Experimental Validity and Audit Warning](assets/flagiq_experimental_validity.png)

- **Six automated validity checks pass** ([`scripts/validate_experiment.py`](scripts/validate_experiment.py)): consistent identity hashing, covariate balance, blind evaluation (`decision` locked at [`flagiq/decision.py#L196`](flagiq/decision.py#L196) before post-close access at [`L226`](flagiq/decision.py#L226)), confidence blindness, reproducibility, and temporal peer isolation (`peer.created_at < issue.created_at`) + `UNKNOWN` exclusion. **Passing these checks does not imply perfect ground truth.**
- **50-Ticket Stratified Human Audit Breakdown:** **`42/50` (`84%`) strict agreement overall** — `ESCALATE` **`36/37`**, `DUPLICATE` **`3/3`**, **`ANSWER` `3/10` strictly confirmed**.
- **Discrete Creation-Time Score Tiers (labeled `Q1–Q4` in UI; effectively 3 populated tiers + empty `Q4`):**
  - Because `181/379` (`47.8%`) issues tie at the maximum `repro_score = 1.0`, the 75th percentile saturates at `q3 = 1.0` ([`app.py#L202`](app.py#L202)), yielding 3 populated discrete tiers rather than equal-size quartiles (`Q4 = 0`):
  - `Q1 (Low Context)`: `answer_first` **`23.3% (n=73)`** vs `clarify_first` **`14.6% (n=96)`** *(reverses overall sample ranking, though at `SE = 6.12pp` / `z = 1.42` this subgroup split is **not statistically significant** — treat as an exploratory hypothesis for future context-segmented routing, not proof of an interaction effect)*
  - `Q2 (Medium-Low)`: `answer_first` `10.0% (n=10)` vs `clarify_first` `50.0% (n=14)` *(small `n`)*
  - `Q3 (Medium-High)`: `answer_first` `19.8% (n=106)` vs `clarify_first` `46.2% (n=80)`
  - `Q4 (Rich Repro)`: `n/a` (`n = 0`; no score exceeds `q3 = 1.0`)

<details>
<summary>Evidence Gallery — All Captured Flagsmith Cloud & FlagIQ Screenshots (assets/)</summary>

| Artifact | Scope |
|---|---|
| [`assets/win_probability.png`](assets/win_probability.png) | Flagsmith Cloud summary (`384` enrolled, `Variant_1`, `96%`, `+46.9%` lift) |
| [`assets/flagsmith_analysis_conversions.png`](assets/flagsmith_analysis_conversions.png) | Flagsmith `Analysis` table (`190` / `21.1%` vs `194` / `30.9%`) & conversions |
| [`assets/flagsmith_exposures_enrollment.png`](assets/flagsmith_exposures_enrollment.png) | Flagsmith `Enrollment over time` tooltip (`190 + 194 = 384`) |
| [`assets/flagiq_live_triage.png`](assets/flagiq_live_triage.png) | Tab 1: Live Flagsmith routing, creation-time evidence & isolated `demo/` gate |
| [`assets/flagiq_dashboard_verdict_roi.png`](assets/flagiq_dashboard_verdict_roi.png) | Tab 2: `ROLLBACK_SAFETY`, 3 separated decisions, `LOO: FAIL`, modeled ROI |
| [`assets/flagiq_loo_audit_variants.png`](assets/flagiq_loo_audit_variants.png) | Tab 2: All 5 LOO folds, human-audit warning & variant accuracy/error cards |
| [`assets/flagiq_comparison_outcomes.png`](assets/flagiq_comparison_outcomes.png) | Tab 2: SVG comparison bars & per-issue outcomes table |
| [`assets/flagiq_experimental_validity.png`](assets/flagiq_experimental_validity.png) | Tab 3: Causal validity checks, audit warning & Q1–Q4 breakdown |
| [`assets/hackathon_rules_head_start.png`](assets/hackathon_rules_head_start.png) | Official Toggle Wars Rule 04 head-start & eligibility capture |

</details>

---

## Architecture Safeguards

1. **Strict `UNKNOWN` Exclusion ([`scripts/scrape_github_issues.py`](scripts/scrape_github_issues.py)):** Checks `merged_at` strictly on PRs, quarantines `stale[bot]` / `not_planned` / unmerged closures to `excluded_unknown.json` (`447` excluded), and exports `audit_sample_50.json` for spot-checking.
2. **LOO Sample Floor ([`flagiq/bayesian.py`](flagiq/bayesian.py)):** Each 4-repo LOO fold applies a configured equal-weight floor of `n >= 80/arm` (`int(100 × (K - 1)/K)`); our `379`-issue screened dataset yields `136–162/arm` per fold, clearing `80/arm` across all 5 folds.
3. **Demo vs. Benchmark Isolation ([`app.py#L1439`](app.py#L1439)):** Interactive UI clicks force `demo/` identifiers and emit `"demo_human_approval"` separately so judge tests never pollute `"decision_correct"`.
4. **Crash Recovery & Reconciliation ([`scripts/run_experiment.py`](scripts/run_experiment.py)):** `--resume` commits `results.json` atomically before `processed.json`; remote `$flag_exposure` delivery is at-least-once on hard `SIGKILL` before disk commit and reconciled post-run against Flagsmith Cloud counts (`379` benchmark + `5` smoke probes + `7` UI `demo/` evaluations = `391` by submission, keeping `40` vs `60` conversions unchanged).

---

## Development Timeline & Eligibility Disclosure

Per official Toggle Wars 2026 Rule 04 ([`wemakedevs.org/hackathons/flagsmith/rules`](https://www.wemakedevs.org/hackathons/flagsmith/rules), archived in [`assets/hackathon_rules_head_start.png`](assets/hackathon_rules_head_start.png)): *"You can get a head start: try Flagsmith and start building your idea with it before the hackathon begins. That's allowed. Submit by the deadline like everyone else."* Initial project scaffolding and deterministic heuristic design were prepared prior to kickoff, while live GitHub scraping, 50-issue human auditing, live Flagsmith Cloud experimentation, statistical reconciliation, validation, and demo preparation are executed transparently during the Nov 26–29 hackathon window.

---

## Full Experiment Reproduction

```bash
git clone https://github.com/CodeUltr0n/FlagIQ
cd FlagIQ
bash setup.sh                                         # installs dependencies into .venv, prepares .env, runs 34 tests
# Fill GITHUB_TOKEN and FLAGSMITH_ENV_KEY in .env

.venv/bin/python scripts/smoke_test_flagsmith.py      # 1. Verify live Flagsmith exposure & conversion ingestion
.venv/bin/python scripts/scrape_github_issues.py      # 2. Scrape 400-target closed issues (379 screened, 447 excluded)
.venv/bin/python scripts/run_experiment.py --local-preview # 3. Offline counterfactual comparison (not live paired users)
.venv/bin/python scripts/validate_experiment.py       # 4. Verify zero leakage, balance & temporal isolation
.venv/bin/python scripts/run_experiment.py            # 5. Run live Flagsmith A/B experiment on screened dataset
.venv/bin/python scripts/validate_experiment.py --post # 6. Stratified Q1-Q4 & 5-fold LOO sensitivity audit
.venv/bin/python scripts/check_win_probability.py     # 7. Deployment Eligibility Gate & reconciliation
.venv/bin/python app.py                               # 8. Launch local FlagIQ Web Workbench (:8501)
```

---

## Jury Design & Validity Q&A

| Jury Question | Direct Evidence-Backed Answer |
|---|---|
| **How do you know `clarify_first` didn't simply receive easier issues?** | [`scripts/validate_experiment.py`](scripts/validate_experiment.py) verifies deterministic Flagsmith hashing, creation-time covariate balance (`complexity 0.746 vs 0.764`, body length, linked PR rate), blind decision locking at [`flagiq/decision.py#L196`](flagiq/decision.py#L196) before post-close fields at [`#L226`](flagiq/decision.py#L226), zero confidence leakage, temporal peer isolation, and `447` `UNKNOWN` exclusions. |
| **Why does Flagsmith show `95%–96%` win probability while FlagIQ blocks deployment?** | Flagsmith evaluates `decision_correct` conversion lift; FlagIQ applies independent downstream error caps ([`config/policy.yaml#L30`](config/policy.yaml#L30)). Both arms exceed `max_false_answer_rate = 20%` (`54.2%` / `67.2%`), fail all 5 Leave-One-Repo-Out folds, and fail to beat the trivial `Always Escalate` bar (`74.1%`), triggering `ROLLBACK_SAFETY`. |
| **Is Flagsmith actually essential here, or just a toggle?** | Remove Flagsmith and you lose runtime `triage_strategy` routing, `$flag_exposure` logging, `decision_correct` cohort tracking, isolated UI audit telemetry (`demo_human_approval` at [`app.py#L1439`](app.py#L1439)), and zero-redeploy kill-switches across production rollouts. |
| **Isn't this just a GitHub classifier or threshold script?** | GitHub issues provide a real, public, machine-readable dataset; the harness itself is domain-agnostic and directly wraps support routing, lead scoring, or moderation pipelines behind `triage_strategy`. |
| **Why test only two strategies (`answer_first` vs. `clarify_first`)?** | Splitting `379` screened issues 50/50 (`189` vs `190`) clears our `n >= 80/arm` Leave-One-Repo-Out sample floor across all 5 repository folds; a third arm reduces statistical power per cohort (`~126/arm`). |
| **Why keep `ANSWER` labels if audit confirmed only `3/10`?** | Dropping a noisy class *after* inspecting results is post-hoc p-hacking. Keeping all `379` tickets, disclosing the single-rater audit (`42/50 = 84%` overall), and showing `ROLLBACK_SAFETY` rests on `ESCALATE` misses (`36/37` confirmed at [`flagiq/decision.py#L228`](flagiq/decision.py#L228)) keeps the verdict scientifically honest. |
| **Why run Flagsmith A/B on static replay when `--local-preview` pairs all 379 issues?** | Paired counterfactuals remove `189`-vs-`190` split variance (`21.4%` vs `29.3%`, `88/379` diffs); Flagsmith runs as the live control plane required for dynamic experimentation and future stochastic LLM prompts (an architectural seam in `run_triage()`, untested today). |

---

## Builder
**Ketan Chokkara** · Solo · AI Engineer & Data Scientist  
Toggle Wars 2026 · Track 1: Test Something Real · [github.com/CodeUltr0n/FlagIQ](https://github.com/CodeUltr0n/FlagIQ)
