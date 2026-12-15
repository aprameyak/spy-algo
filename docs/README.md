# Documentation Index

Navigation index for all empirical studies, diagnostics, and strategy writeups in `spy-algo`.

## Overarching Studies & Findings

| Document | Scope | Source Script |
| --- | --- | --- |
| [Findings Summary](findings.md) | Consolidated out-of-sample results across all 5 evaluation phases | `run_all.py` |
| [Diagnostics Study](diagnostics.md) | Cost sensitivity, 1-bar entry delay, long/short attribution, and regime breakdown | `run_diagnostics.py` |
| [Compression Breakout Study](compression_study.md) | Deep-dive audit, matched-random simulations, and block-bootstrap intervals for `compression_v1` | `run_compression_study.py`, `run_compression_signal.py` |
| [Approaches Index](approaches/README.md) | Side-by-side summary of all 22 tested intraday approaches | `make_docs.py` |
| [Results Directory](../results/README.md) | Generated CSV/JSON artifacts across studies | — |

## Individual Strategy Approaches (`docs/approaches/`)

See [docs/approaches/README.md](approaches/README.md) for brief descriptions, or jump directly to an individual report:

| Category | Approaches |
| --- | --- |
| Opening Range & Levels | [orb](approaches/orb.md) · [drive](approaches/drive.md) · [retest](approaches/retest.md) · [levels_first15](approaches/levels_first15.md) · [levels_first30](approaches/levels_first30.md) · [levels_body](approaches/levels_body.md) · [levels_mid](approaches/levels_mid.md) · [levels_prevday](approaches/levels_prevday.md) · [levels_premarket](approaches/levels_premarket.md) |
| VWAP, Sweep & Consolidation | [vwap_pullback](approaches/vwap_pullback.md) · [vwap_revert](approaches/vwap_revert.md) · [sweep](approaches/sweep.md) · [trend_pullback](approaches/trend_pullback.md) · [inside_bar](approaches/inside_bar.md) · [compression](approaches/compression.md) · [failed_breakout](approaches/failed_breakout.md) |
| Gap, Momentum & Indicators | [gap_go](approaches/gap_go.md) · [gap_fade](approaches/gap_fade.md) · [premarket_gap](approaches/premarket_gap.md) · [late_momentum](approaches/late_momentum.md) · [rsi_revert](approaches/rsi_revert.md) · [ema_trend](approaches/ema_trend.md) |
