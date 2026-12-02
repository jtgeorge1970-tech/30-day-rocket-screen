# OFTS saved-evidence report card

Audit UTC: 2026-12-02T17:59:17.332273+00:00
Market as-of: 2026-12-01; qualified cohorts: 37; cohort rows: 5378; attempts retained: 188.
Outcome counts: {'MATURE': 9669, 'PENDING': 12153, 'CORPORATE_ACTION_REVIEW': 78, 'MISSING_SESSIONS': 25, 'INELIGIBLE_DATA': 4965}.
Saved-data freshness gate: {'passed': True, 'required_stale': [], 'fresh': 125, 'selected': 183}.
Cycle ledger: {'complete_signal_cohorts': 37, 'pending_entries': 6, 'open_positions': 43, 'closed_trades': 45, 'benchmark_pairs': 45, 'review_trades': 0}.
Validated BUY threshold: NONE. Production gate: RESEARCH_ONLY_NO_GO.
Hypothetical next-open entry, price returns excluding dividends, 0.20% round-trip costs.
Rejected candidates are controls. Overlapping horizons are not independent trades.

| Horizon (sessions) | Mature | Pending | Data-ineligible | Other errors | First exit date |
|---|---:|---:|---:|---:|---|
| 5 | 3764 | 608 | 993 | 13 | 2026-10-16 |
| 10 | 3149 | 1205 | 993 | 31 | 2026-10-23 |
| 20 | 1950 | 2398 | 993 | 37 | 2026-11-06 |
| 30 | 806 | 3557 | 993 | 22 | 2026-11-20 |
| 60 | 0 | 4385 | 993 | 0 | 2027-01-06 |

By model, horizon and score band: see latest_audit.json. Unavailable average gains/losses, net returns, adverse excursions and SPY comparisons are null, not zero.

## Frozen v2.3 baseline quality leaders (not current keepers or BUY recommendations)
Cohort recorded: 2026-12-01T22:07:19.338984+00:00; model: a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b.
Score distribution: {'theoretical_scale_min': 0, 'theoretical_scale_max': 100, 'observed_min': 11.404127546471294, 'observed_max': 68.00694323349053, 'scored_rows': 94, 'distribution': {'BELOW_40': 17, '40_TO_49_999': 32, '50_TO_59_999': 38, '60_TO_69_999': 7, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}, 'validated_buy_threshold': None, 'system_actionability_gate': 'RESEARCH_ONLY_NO_GO', 'gate_reason': 'OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED'}.
| Symbol | Frozen score | Frozen classification |
|---|---:|---|
| MWH | 68.007 | CANDIDATE |
| GAP | 63.155 | CANDIDATE |
| TRNS | 62.982 | CANDIDATE |
| WRBY | 62.873 | CANDIDATE |
| ASAN | 62.223 | CANDIDATE |
| CCCC | 60.002 | CANDIDATE |
| YARW | 59.427 | CANDIDATE |
| SPGI | 59.254 | CANDIDATE |
| COUR | 59.182 | CANDIDATE |
| AMRZ | 59.074 | CANDIDATE |
| ALKT | 59.009 | CANDIDATE |
| GLXY | 58.609 | CANDIDATE |
| JOE | 58.448 | CANDIDATE |
| SGML | 58.445 | CANDIDATE |
| ESNT | 58.283 | CANDIDATE |
| LEGN | 58.040 | CANDIDATE |
| SMP | 57.755 | CANDIDATE |
| G | 57.680 | CANDIDATE |
| SMPL | 57.610 | CANDIDATE |
| EDU | 57.585 | CANDIDATE |
| SCM | 57.465 | CANDIDATE |
| TLN | 57.081 | CANDIDATE |
| CLSK | 57.023 | CANDIDATE |
| VSAT | 56.859 | CANDIDATE |
| CD | 56.774 | CANDIDATE |

## Source failures
- WPRT: ValueError: EMPTY_PROVIDER_RESPONSE
- DYNC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BKH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BIPC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GSL.PRB: ValueError: EMPTY_PROVIDER_RESPONSE
- BWMN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SB.PRD: ValueError: EMPTY_PROVIDER_RESPONSE
- MET.PRA: ValueError: EMPTY_PROVIDER_RESPONSE
- WKEY: ValueError: EMPTY_PROVIDER_RESPONSE
- ACVA: ValueError: EMPTY_PROVIDER_RESPONSE
- CBZ: ValueError: EMPTY_PROVIDER_RESPONSE
- MIMI: ValueError: EMPTY_PROVIDER_RESPONSE
- BZH: ValueError: EMPTY_PROVIDER_RESPONSE
- NATH: ValueError: EMPTY_PROVIDER_RESPONSE
- WALD: ValueError: EMPTY_PROVIDER_RESPONSE
- LRHC: ValueError: EMPTY_PROVIDER_RESPONSE
- WFC.PRL: ValueError: EMPTY_PROVIDER_RESPONSE
- INDV: ValueError: EMPTY_PROVIDER_RESPONSE
- MAMK: ValueError: EMPTY_PROVIDER_RESPONSE
- MS.PRF: ValueError: EMPTY_PROVIDER_RESPONSE
- PSKY: ValueError: EMPTY_PROVIDER_RESPONSE
- ALL.PRI: ValueError: EMPTY_PROVIDER_RESPONSE
- USB.PRH: ValueError: EMPTY_PROVIDER_RESPONSE
- ACA: ValueError: EMPTY_PROVIDER_RESPONSE
- QRVO: ValueError: EMPTY_PROVIDER_RESPONSE
- PERF: ValueError: EMPTY_PROVIDER_RESPONSE
- GAM.PRB: ValueError: EMPTY_PROVIDER_RESPONSE
- SPG.PRJ: ValueError: EMPTY_PROVIDER_RESPONSE
- GS.PRA: ValueError: EMPTY_PROVIDER_RESPONSE
- NVNI: ValueError: EMPTY_PROVIDER_RESPONSE
- SB.PRC: ValueError: EMPTY_PROVIDER_RESPONSE
- SLP: ValueError: EMPTY_PROVIDER_RESPONSE
- WBD: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LNAI: ValueError: EMPTY_PROVIDER_RESPONSE
- KVUE: ValueError: EMPTY_PROVIDER_RESPONSE
- ADIL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CCXI: ValueError: EMPTY_PROVIDER_RESPONSE
- GNTA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ALDF: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MGPI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ITGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- VSME: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- IBO: ValueError: EMPTY_PROVIDER_RESPONSE
- KAZR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KNRX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LXFR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SSTI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ARI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CLGN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PTLE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- UTZ: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- VABK: ValueError: EMPTY_PROVIDER_RESPONSE
- ACH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- IPFX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- SCNI: ValueError: EMPTY_PROVIDER_RESPONSE
- SNTI: ValueError: EMPTY_PROVIDER_RESPONSE
- SOS: ValueError: EMPTY_PROVIDER_RESPONSE
- BOW: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- TGHL: ValueError: EMPTY_PROVIDER_RESPONSE

Immutable predictions, signals, fingerprints and attempts verified unchanged; rotation cursor unchanged.
