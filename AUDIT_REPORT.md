# OFTS saved-evidence report card

Audit UTC: 2026-12-11T17:17:09.642857+00:00
Market as-of: 2026-12-10; qualified cohorts: 44; cohort rows: 6719; attempts retained: 209.
Outcome counts: {'MATURE': 12950, 'PENDING': 13034, 'CORPORATE_ACTION_REVIEW': 110, 'MISSING_SESSIONS': 46, 'INELIGIBLE_DATA': 7455}.
Saved-data freshness gate: {'passed': True, 'required_stale': [], 'fresh': 130, 'selected': 208}.
Cycle ledger: {'complete_signal_cohorts': 44, 'pending_entries': 0, 'open_positions': 43, 'closed_trades': 58, 'benchmark_pairs': 58, 'review_trades': 0}.
Validated BUY threshold: NONE. Production gate: RESEARCH_ONLY_NO_GO.
Hypothetical next-open entry, price returns excluding dividends, 0.20% round-trip costs.
Rejected candidates are controls. Overlapping horizons are not independent trades.

| Horizon (sessions) | Mature | Pending | Data-ineligible | Other errors | First exit date |
|---|---:|---:|---:|---:|---|
| 5 | 4603 | 606 | 1491 | 19 | 2026-10-16 |
| 10 | 3983 | 1207 | 1491 | 38 | 2026-10-23 |
| 20 | 2773 | 2404 | 1491 | 51 | 2026-11-06 |
| 30 | 1591 | 3589 | 1491 | 48 | 2026-11-20 |
| 60 | 0 | 5228 | 1491 | 0 | 2027-01-06 |

By model, horizon and score band: see latest_audit.json. Unavailable average gains/losses, net returns, adverse excursions and SPY comparisons are null, not zero.

## Frozen v2.3 baseline quality leaders (not current keepers or BUY recommendations)
Cohort recorded: 2026-12-11T12:01:00.150813+00:00; model: a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b.
Score distribution: {'theoretical_scale_min': 0, 'theoretical_scale_max': 100, 'observed_min': 9.093825339131268, 'observed_max': 63.715543243490444, 'scored_rows': 94, 'distribution': {'BELOW_40': 15, '40_TO_49_999': 38, '50_TO_59_999': 32, '60_TO_69_999': 9, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}, 'validated_buy_threshold': None, 'system_actionability_gate': 'RESEARCH_ONLY_NO_GO', 'gate_reason': 'OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED'}.
| Symbol | Frozen score | Frozen classification |
|---|---:|---|
| ASAN | 63.716 | CANDIDATE |
| GAP | 62.783 | CANDIDATE |
| GLXY | 61.718 | CANDIDATE |
| TU | 61.602 | CANDIDATE |
| SGML | 61.000 | CANDIDATE |
| ALKT | 60.942 | CANDIDATE |
| TLN | 60.912 | CANDIDATE |
| CCCC | 60.791 | CANDIDATE |
| SPGI | 59.666 | CANDIDATE |
| WRBY | 59.331 | CANDIDATE |
| CNM | 58.857 | CANDIDATE |
| GFR | 58.853 | CANDIDATE |
| ESNT | 58.572 | CANDIDATE |
| TRNS | 58.336 | CANDIDATE |
| YARW | 58.220 | CANDIDATE |
| EAT | 58.218 | CANDIDATE |
| LEGN | 57.880 | CANDIDATE |
| DNA | 57.816 | CANDIDATE |
| BOLT | 57.583 | CANDIDATE |
| RITM | 57.475 | CANDIDATE |
| WYFI | 57.215 | CANDIDATE |
| CD | 57.132 | CANDIDATE |
| LEN | 57.113 | CANDIDATE |
| GLSI | 56.996 | CANDIDATE |
| SMP | 56.880 | CANDIDATE |

## Source failures
- NWE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- DV: ValueError: EMPTY_PROVIDER_RESPONSE
- ALL.PRH: ValueError: EMPTY_PROVIDER_RESPONSE
- ATKR: ValueError: EMPTY_PROVIDER_RESPONSE
- WFC.PRY: ValueError: EMPTY_PROVIDER_RESPONSE
- UUU: ValueError: EMPTY_PROVIDER_RESPONSE
- SVA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WPRT: ValueError: EMPTY_PROVIDER_RESPONSE
- DYNC: ValueError: EMPTY_PROVIDER_RESPONSE
- BKH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BIPC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GSL.PRB: ValueError: EMPTY_PROVIDER_RESPONSE
- BWMN: ValueError: EMPTY_PROVIDER_RESPONSE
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
- ADIL: ValueError: EMPTY_PROVIDER_RESPONSE
- CCXI: ValueError: EMPTY_PROVIDER_RESPONSE
- GNTA: ValueError: EMPTY_PROVIDER_RESPONSE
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
- ACH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- IPFX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BOW: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PASG: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- VAL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BNT: ValueError: EMPTY_PROVIDER_RESPONSE
- TECH: ValueError: EMPTY_PROVIDER_RESPONSE
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- AES: ValueError: EMPTY_PROVIDER_RESPONSE
- DSGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SCNI: ValueError: EMPTY_PROVIDER_RESPONSE
- SNTI: ValueError: EMPTY_PROVIDER_RESPONSE
- SOS: ValueError: EMPTY_PROVIDER_RESPONSE
- ACHV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- EZRA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- JATT: ValueError: EMPTY_PROVIDER_RESPONSE
- KPTI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LAB: ValueError: EMPTY_PROVIDER_RESPONSE
- TCBI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- OMEX: ValueError: EMPTY_PROVIDER_RESPONSE

Immutable predictions, signals, fingerprints and attempts verified unchanged; rotation cursor unchanged.
