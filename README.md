# AI Factory: MT5 backtest automation and AI agent orchestration

AI Factory is a local, Windows-native platform I built to automate MetaTrader 5 strategy testing and to coordinate AI
coding agents (Claude Code, OpenAI Codex, Antigravity). It takes a request in plain language, turns it into MT5 jobs,
runs them one at a time, checks the results against the MT5 tester's own output, and writes evidence-linked reports.

This repository is a **portfolio showcase**: architecture, feature status and screenshots of the real application.
The source code, strategies and data are private and not published here.

| | |
|---|---|
| Status | Core in daily use as an MT5 backtest/optimisation runner; feature development frozen since 20 Nov 2026 |
| Development | Sep–Nov 2026, ~450 commits |
| Size | ~65k lines of Python application code, ~66k lines of tests |
| Tests | ~3,100 automated tests (last full regression: 3,108 passed, 14 skipped) |
| Platform | Windows 10/11, Python 3.11, SQLite, MetaTrader 5 |

---

## Contents

- [Problems it solves](#problems-it-solves)
- [Architecture](#architecture)
- [Feature status](#feature-status)
- [MT5 automation in detail](#mt5-automation-in-detail)
- [Validation and evidence](#validation-and-evidence)
- [Example workflow](#example-workflow)
- [Screenshots](#screenshots)
- [Technology stack](#technology-stack)
- [How it was built: Claude Code and Codex](#how-it-was-built-claude-code-and-codex)
- [Lessons learned](#lessons-learned)

## Problems it solves

| Problem in manual MT5 research | What AI Factory does |
|---|---|
| Tester configuration written by hand for every run | Generates the tester `.ini` from a structured job spec (symbol, timeframe, model, period, deposit, leverage, inputs) |
| One terminal, many runs, no queue | Durable job queue: one MT5 job at a time, cancel per job or per task, survives restarts |
| Long runs killed or left hanging | Runner owns the terminal process; a supervisor ends a job only for inactivity (no CPU, no tester-log growth), never for being long |
| Broker history too short or with gaps | Imports Dukascopy tick archives into MT5 custom symbols and verifies every imported month |
| "Did the tester really use my settings?" | Reads effective deposit, leverage, inputs and period back from the MT5 report and log and compares them with the request |
| Results scattered across tester folders | Per-task evidence folder with SHA-256 hashes, MT5 report, logs, charts and an HTML/Markdown summary |
| Code changes to EAs and tooling | AI coding workflow with tests and an independent review by a second AI provider before anything is accepted |

## Architecture

```mermaid
flowchart TB
    UI["Web UI<br/>(Python http.server)<br/>submit · dashboard · task page<br/>MT5 jobs · reports · market data · disk"]
    CO["Coordinator<br/>durable state in SQLite<br/>tasks · stages · checkpoints · attempts"]
    AI["AI provider adapters<br/>Codex CLI · Claude Code CLI · Antigravity CLI<br/>model routing · usage limits · handoff"]
    OR["Orchestrator (Auto task)<br/>natural-language request → plan<br/>readiness → backtest / sweep → report"]
    RQ["Exclusive resource queue<br/>one MT5 job at a time<br/>own runner processes (Job Objects)"]
    MD["Market data manager<br/>Dukascopy CSV → MT5 custom symbols<br/>import · verify · readiness"]
    MT["MetaTrader 5 terminal<br/>EA compile · backtest · native optimisation"]
    EV["Evidence & reports<br/>SHA-256 of report/log/ini · effective settings read back<br/>MT5 Research Summary · optimisation report"]

    UI --> CO
    CO --> AI
    CO --> OR
    OR --> RQ
    MD --> MT
    RQ --> MT
    MT --> EV
    EV --> UI
```

Design principles:

- **State survives restarts.** Tasks, stages, attempts, provider availability and MT5 jobs live in SQLite. After a
  crash an uncertain outcome is marked for explicit resolution instead of being silently re-run.
- **AI sessions never wait for MT5.** Backtests run in AI Factory's own runner processes; the task continues by itself
  when its jobs end.
- **Numbers come from MT5, not from models.** Reports quote the MT5 report, trade list and logs. A value without
  evidence is shown as `N/A`, never estimated.
- **Least privilege for agents.** Planning and review phases run read-only; afterwards the repository is checked
  against the checkpoint, and any write fails the attempt.

## Feature status

Legend: ✅ working (verified in MT5 or in regular use) · 🧪 experimental / partially verified · ❌ implemented but not
reliable · ⏸ disabled by decision · 🗓 planned (backlog, not scheduled while development is frozen)

### MT5 execution and data

| Feature | Status | Notes |
|---|---|---|
| Single MT5 backtest from a task | ✅ | Repeat of an earlier job reproduced the result to the cent, with identical evidence hashes |
| Native MT5 optimisation (complete and genetic) | ✅ | One native optimisation job; pass count estimated = observed = reported |
| Multi-symbol backtest (one EA, several symbols, one shared account) | ✅ | Per-symbol P&L extracted from the MT5 trade list |
| MT5 job queue (one at a time, cancel, inactivity supervision) | ✅ | The most robust part of the system |
| EA compilation with provenance (source file + commit) | ✅ | |
| Tick data import (Dukascopy CSV → MT5 custom symbols) | ✅ | See [MT5 automation in detail](#mt5-automation-in-detail) |
| Instruments | ✅ | XAUUSD, US 500 index, AUDJPY, EURCHF verified in the market-data registry; EURUSD used in earlier workflows |
| Cost model (spread from ticks, commission profile) | ✅ | |
| Disk guard and disk-hygiene page | ✅ | Jobs wait below 20 GB free; nothing is deleted automatically |
| Historical swap model | 🧪 | Tester swap only |
| Reading EA enum inputs from source headers | 🧪 | Enum inputs currently passed as numeric values |
| Session/news calendar | 🗓 | |

### Task management, AI and research

| Feature | Status | Notes |
|---|---|---|
| Durable task queue, checkpoints, restart recovery | ✅ | |
| "Auto" task: natural-language request → structured MT5 job plan | ✅ | Backtests and in-sample parameter sweeps; planner budget shown on the task page |
| Coding workflow: plan → implement → commit → tests → independent review → max. 2 fix rounds | ✅ | Used intensively Oct–Nov 2026 |
| Multi-provider routing, handoff on usage limits | ✅ | Another provider continues the same task and role from the checkpoint |
| Reports: task report, MT5 Research Summary, optimisation report | ✅ | |
| Research campaigns (IS → validation → OOS with phase gates and budgets) | ❌ | End-to-end smoke test ended INCOMPLETE; gate and budget defects |
| AI research supervisor: planning and **re-planning** between runs | ❌ | Never worked reliably; this analyst role is done by a human with an AI assistant |
| Holdout protection outside campaigns | 🧪 | A plain task accepts any period |
| Edge statistics on MT5 results (false-positive control) | 🧪 | Calibrated on synthetic data only |
| Forex Research and Market Regime Research workflows | 🧪 | Implemented; used once or not verified live |
| Web search / literature register for agents | 🧪 | Not verified live |
| Gemini as code writer, Meta Muse as reviewer | ⏸ | Disabled after evaluation |

**Bottom line:** MT5 execution, data handling and result verification are reliable. Autonomous research (planning a
campaign, judging intermediate results, re-planning) is not, and has been replaced by a semi-automated loop: an AI
assistant proposes and analyses, I decide, AI Factory executes.

## MT5 automation in detail

**Backtests.** A job spec (EA source and commit, symbol(s), timeframe, tick model, period, deposit, leverage, inputs)
is compiled into a tester configuration. The runner starts the terminal in its own process group, watches CPU and
tester-log activity, collects the HTML report, trade list, charts and logs, and keeps Windows awake while a job runs.

**Optimisation.** Parameter sweeps run as one native MT5 optimisation job (complete or genetic), not as a loop of
single backtests. The expected number of passes is computed in advance and checked against the passes MT5 actually
reported; results are summarised in an optimisation report.

**Tick data import.** Dukascopy CSV archives (GMT+2 with EU daylight saving) are imported into MT5 custom symbols by
an MQL5 script driven from Python. Each month gets a canonical SHA-256 digest that is recomputed inside MT5 after
import (read-back), so a partial or shifted import is detected. Contract specifications are mapped from the broker's
symbol, missing periods and low feed density are recorded, and a readiness check runs before every backtest.

**Multiple instruments.** One EA can trade several custom symbols in a single tester run on one shared account; the
report splits P&L per symbol and records the exact portfolio as part of the experiment's identity.

## Validation and evidence

- Effective **deposit, leverage, inputs and period** are read from the MT5 report and tester log and compared with
  the requested values.
- Every evidence file (report, logs, tester `.ini`, charts) is **hashed with SHA-256**; the task page shows whether
  the full check passed.
- **Reproducibility check:** re-running a recorded job spec produced an identical result to the cent.
- Reports separate three sources for every value: MT5 (report, trades, log), AI Factory (computed) and the plan
  (assumed).
- Holdout periods are labelled (IS / validation / OOS / frozen) on every job.
- For code changes: project tests must pass and a **different AI provider** must approve the commit; a reviewer that
  wrote anything cannot approve.

## Example workflow

The semi-automated research loop as I use it today:

1. **Hypothesis and protocol.** Periods (in-sample, validation, out-of-sample), parameters and cost variants are
   written down and frozen before testing.
2. **EA.** Written in MQL5 and code-reviewed by a second AI model.
3. **Submit an Auto task**, for example:
   > *Run one native MT5 backtest of EA X at commit abc1234 on XAUUSD_2 + USA_500_Index_2 (one shared account), M1,
   > real ticks, 2013-10-16..2025-12-31, deposit 10,000 USD, leverage 1:30, inputs …*
4. **AI Factory** checks data readiness, compiles the EA, writes the tester configuration, queues the job and runs it.
5. **Verification.** Effective settings are read back from MT5; evidence files are hashed.
6. **Report.** MT5 Research Summary with data provenance, per-symbol results, costs and links to the evidence.
7. **Analysis and next step.** With an AI assistant: extend the parameter grid, stop, or move to validation; then back
   to step 3.

## Screenshots

All screenshots come from the running application. They show real runs of a private research EA; the EA name,
project, inputs and local paths are redacted. The figures are examples of what the reports contain, not a
performance claim.

**Dashboard:** task submission, workflow choice, provider availability and usage limits.
![Dashboard](docs/images/01-dashboard.png)

**Task page:** plan stages, SHA-256 evidence check, review result, MT5 job and report links.
![Task page](docs/images/02-task-backtest.png)

**MT5 job queue:** running, queued and finished jobs with results, cancellation and disk guard.
![MT5 jobs](docs/images/03-mt5-jobs.png)

**MT5 Research Summary** (generated in Polish, the operator's language): task, data provenance per symbol, conclusions
and verified runs with evidence links.
![MT5 Research Summary](docs/images/04-mt5-research-summary.png)

**Market Data Manager:** registered custom symbols, imported tick ranges, verification status, gaps and feed density.
![Market data](docs/images/05-market-data.png)

**Reports index:**
![Reports](docs/images/06-reports.png)

**Balance curve exported by the MT5 tester** for an example multi-symbol run (balance only; equity drawdown is reported
separately in the summary).
![MT5 balance curve](docs/images/07-mt5-balance-curve.png)

## Technology stack

| Area | Technology |
|---|---|
| Language | Python 3.11, standard library only, plus `pywin32` |
| State | SQLite (tasks, stages, attempts, jobs, providers, resource locks) |
| Web UI | Built-in `http.server` (threaded), server-rendered HTML, no front-end framework |
| Process control | Windows Job Objects, process supervision, keep-awake while jobs run |
| Trading platform | MetaTrader 5 terminal and strategy tester, MQL5 scripts (tick import, verification, time probe) |
| Market data | Dukascopy tick archives (GMT+2 / EU-DST), MT5 custom symbols |
| AI agents | OpenAI Codex CLI (`codex exec --json`), Claude Code CLI, Antigravity CLI; subscription login only, no API keys stored |
| Testing | `unittest`, ~3,100 tests; full regression gate before deployment |
| Version control | Git; every agent attempt is checkpointed against the repository |

## How it was built: Claude Code and Codex

AI Factory was developed with AI coding agents under my direction.

- **Claude Code**: architecture, specifications, independent code review, analysis of test runs and MT5 results.
- **OpenAI Codex**: implementation of most stages; it also reviewed changes written by Claude.
- **Cross-review rule**: no change was accepted on its author's own review. Each stage needed passing tests and an
  approving review from the other model; findings were fixed at the level of the broken invariant, not the symptom.
- **My role**: product owner, operator and QA. I wrote requirements and acceptance criteria, ran the approval gates,
  verified results in MT5, ran regressions, and stopped features that did not converge.
- **Budget discipline**: one implementation agent per task, deterministic scripts for long computations, and usage
  limits treated as an engineering constraint.

The same agents are also runtime components: AI Factory calls them to plan tasks, write code and review it.

## Lessons learned

- Deterministic execution (queue, runner, evidence) can be made reliable; AI judgement between runs (what to test
  next, when to stop) could not, with the models available in 2026.
- Every claimed number needs a traceable source. A defect where MT5 runs did not use the requested deposit and
  leverage was fixed, and the effective values are now always read back from the MT5 report and log.
- Process status is not a test result. A job that MT5 reported as COMPLETED but whose evidence said FAILED was once
  accepted as a finished stage; stage success is now gated on the evidence outcome.
- Independent review by a different model family found defects that self-review missed, but it does not replace
  regression tests and real MT5 runs.

---

*Source code, strategies, parameters and market data are private. This repository contains documentation and
screenshots only. © 2026 Piotr Waligóra. All rights reserved.*
