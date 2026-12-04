# keiba system status

generated_at: 2026-12-04T21:22:45 (JST)
STATUS: WARN

## collection
latest_snapshot_date: 20261205
latest_snapshot_count: 14
latest_snapshot_mtime: 2026-12-04T21:00:29
days_since_latest: 0.02
max_gap_minutes: 61
nonempty_files: 13
latest_racecard_date: 20261205

## push
autopush_log_mtime: 2026-12-04T21:22:45
hours_since_push_log: 0.0
autopush_last_result: h FAILED rc=128 - run "gh auth login" in PowerShell, then this task heals itself

## evaluation
pipeline_result_mtime: 2026-12-03T04:33:21
verdict: No-Go継続 (最大ΔR²test=0.0006) [best=ctrl_market_pi]
last_run_at: 2026-12-02T19:33:20Z
last_run_tag: monthly_auto
races_train: 9572
races_test: 1223
market_r2_test: 0.391229
total_runs_recorded: 8
max_d_r2_test: 0.000624
top3_d_r2_test:
  ctrl_market_pi         +0.0006
  ag3_kick               +0.0001
  dist_change            +0.0001

## issues
WARN: 直近のpushが失敗 (gh auth login が必要な可能性)

---
判定ライン: >=0.0178 Benter水準 / >=0.010 有望 / >=0.005 弱い / <0.005 中止ライン / <=0.001 捨てる
このファイルは集計値のみ。レースデータ・オッズ・コード・認証情報は含まない。
