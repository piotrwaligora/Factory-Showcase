# AI Factory: key features (short summary)

A one-page summary of what is implemented and working. Status details are in the [README](../README.md#feature-status).

## Working

- **MT5 backtest automation**: request → tester configuration → EA compilation (source + commit) → run → report,
  trade list, logs and charts collected automatically. A repeated job reproduced its result to the cent.
- **Native MT5 optimisation** (complete and genetic) as a single tester job; expected vs. reported pass count checked.
- **Tick data import**: Dukascopy archives (GMT+2 / EU-DST) imported into MT5 custom symbols by an MQL5 script, each
  month verified by a SHA-256 digest recomputed inside MT5; readiness check before every run.
- **Multi-instrument testing**: XAUUSD, US 500 index and FX pairs; one EA trading several symbols on one shared account,
  with per-symbol P&L.
- **Task and job management**: durable SQLite queue, checkpoints, restart recovery, one MT5 job at a time, cancel per
  job or task, inactivity-based supervision, disk-space guard.
- **AI integration**: Claude Code, OpenAI Codex and Antigravity via their CLIs; natural-language requests turned into
  structured MT5 job plans; coding workflow with tests and an independent review by a different AI provider; automatic
  provider handoff on usage limits.
- **Result validation**: effective deposit, leverage, inputs and period read back from the MT5 report and log; SHA-256
  hashes of all evidence; values without evidence reported as N/A.
- **Reporting**: task report, MT5 Research Summary (data provenance, costs, per-symbol results), optimisation report.
- **Quality**: ~3,100 automated tests, full regression before each deployment, cross-model code review.

## Experimental

Edge statistics (synthetic calibration only), holdout protection outside campaigns, historical swap model,
Forex/regime research workflows, agent web search.

## Not working / stopped

Autonomous research campaigns and the AI supervisor that was meant to plan and re-plan research between runs. That
step is done by me with an AI assistant; AI Factory executes the runs.
