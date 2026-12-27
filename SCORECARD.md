# Competition Scorecard (`SCORECARD.md`)

> **规则**：由 `gate1-scout.mjs <slug> --out SCORECARD.md` 自动生成。禁止篡改 Gate 0/1 锁死字段与 `gate1_fingerprint`。

## Gate 0: 选场 EV 与预算帽
- **slug**: `u-zbgdsb-one-image-the-cat-who-definitely-didn-t-0fe2977a`
- **category**: `Growth`
- **track_type**: `OTHER`
- **assigned_model_tier**: `STRONG`
- **required_track_skill**: `N/A (general-bounty)`
- **override_strong_proof**: `false`
- **prize_total_usd**: `2.00`
- **paid_places**: `10`
- **min_prize_at_paid_line_usd**: `0.02`
- **entry_fee_usd**: `0.00`
- **current_submissions**: `292`
- **opens_at_cst**: `2026-12-27 16:05 CST`
- **accepting_submissions**: `true`
- **build_session_start_cst**: `TODO fill: first build-session start, must be >= opens_at_cst`
- **deadline_cst**: `2026-12-30 16:05 CST`
- **budget_cap_usd**: `1.00`

## Gate 1: 评分函数与 SOTA 摸底（目标 = `Rank #paidPlaces`，非 baseline）
- **scoring_formula**: `judge (program/v1) — TODO: fill exact formula from rules`
- **tie_break**: `bytes (lower)`
- **judge_visibility**: `blind_swiss`
- **leader_1_score**: `BLIND_WITHHELD`
- **leader_1_detail**: `BLIND_WITHHELD (check prior series finals)`
- **paid_line_score**: `BLIND_WITHHELD`
- **paid_line_detail**: `BLIND_WITHHELD (check prior series finals)`
- **house_baseline_score**: `not in top 0`
- **gate1_verdict**: `GO`
- **gate1_fingerprint**: `58da3afc1e975989`

## Gate 2: 本地评测与消融记录
- **local_eval_cmd**: `n/a image blind`
- **our_local_score**: `n/a image blind`
- **gap_to_paid_line**: `n/a image blind`
- **token_cost_usd**: `0.00`

| Round | Hypothesis / Change | Local Score | Gap to `#paidPlaces` | Token Cost ($) | Keep? |
|---|---|---:|---:|---:|---|
| v1 | `n/a image blind` | `n/a image blind` | `n/a image blind` | `0.00` | `n/a image blind` |

## Gate 3: 终审签批（pre-review → 总包 → final preflight）
- **submission_commit**: `PENDING_LOCK`
- **review_round**: `1`
- **dead_ui_and_exploit_tested**: `n/a image blind`
- **manager_verdict**: `PENDING`
- **manager_notes**: `n/a image blind`
