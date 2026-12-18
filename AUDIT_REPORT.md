# OFTS saved-evidence report card

Audit UTC: 2026-12-18T16:39:50.162698+00:00
Market as-of: 2026-12-17; qualified cohorts: 45; cohort rows: 6918; attempts retained: 227.
Outcome counts: {'MATURE': 15298, 'PENDING': 11237, 'CORPORATE_ACTION_REVIEW': 136, 'MISSING_SESSIONS': 59, 'INELIGIBLE_DATA': 7860}.
Saved-data freshness gate: {'passed': False, 'required_stale': ['NXTC'], 'fresh': 125, 'selected': 215}.
Cycle ledger: {'complete_signal_cohorts': 45, 'pending_entries': 0, 'open_positions': 32, 'closed_trades': 70, 'benchmark_pairs': 70, 'review_trades': 0}.
Validated BUY threshold: NONE. Production gate: RESEARCH_ONLY_NO_GO.
Hypothetical next-open entry, price returns excluding dividends, 0.20% round-trip costs.
Rejected candidates are controls. Overlapping horizons are not independent trades.

| Horizon (sessions) | Mature | Pending | Data-ineligible | Other errors | First exit date |
|---|---:|---:|---:|---:|---|
| 5 | 5204 | 118 | 1572 | 24 | 2026-10-16 |
| 10 | 4578 | 724 | 1572 | 44 | 2026-10-23 |
| 20 | 3354 | 1927 | 1572 | 65 | 2026-11-06 |
| 30 | 2162 | 3122 | 1572 | 62 | 2026-11-20 |
| 60 | 0 | 5346 | 1572 | 0 | 2027-01-06 |

By model, horizon and score band: see latest_audit.json. Unavailable average gains/losses, net returns, adverse excursions and SPY comparisons are null, not zero.

## Frozen v2.3 baseline quality leaders (not current keepers or BUY recommendations)
Cohort recorded: 2026-12-12T12:10:39.446398+00:00; model: a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b.
Score distribution: {'theoretical_scale_min': 0, 'theoretical_scale_max': 100, 'observed_min': 12.416303247842965, 'observed_max': 62.21094057522518, 'scored_rows': 99, 'distribution': {'BELOW_40': 14, '40_TO_49_999': 41, '50_TO_59_999': 40, '60_TO_69_999': 4, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}, 'validated_buy_threshold': None, 'system_actionability_gate': 'RESEARCH_ONLY_NO_GO', 'gate_reason': 'OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED'}.
| Symbol | Frozen score | Frozen classification |
|---|---:|---|
| TLN | 62.211 | CANDIDATE |
| GLXY | 61.855 | CANDIDATE |
| ALKT | 60.968 | CANDIDATE |
| GAP | 60.324 | CANDIDATE |
| SGML | 59.637 | CANDIDATE |
| SPGI | 59.631 | CANDIDATE |
| WRBY | 59.055 | CANDIDATE |
| CNM | 58.963 | CANDIDATE |
| BOLT | 58.659 | CANDIDATE |
| ESNT | 58.644 | CANDIDATE |
| GFR | 58.532 | CANDIDATE |
| TRNS | 58.308 | CANDIDATE |
| YARW | 58.116 | CANDIDATE |
| RITM | 57.576 | CANDIDATE |
| NXTC | 57.431 | CANDIDATE |
| RMBS | 57.316 | CANDIDATE |
| WYFI | 57.313 | CANDIDATE |
| LEN | 57.226 | CANDIDATE |
| DCH | 57.180 | CANDIDATE |
| DNLI | 57.161 | CANDIDATE |
| CD | 57.111 | CANDIDATE |
| DNA | 57.052 | CANDIDATE |
| GLSI | 56.942 | CANDIDATE |
| SMP | 56.792 | CANDIDATE |
| ASAN | 56.695 | CANDIDATE |

## Source failures
- NXTC: ValueError: EMPTY_PROVIDER_RESPONSE
- DCX: ValueError: EMPTY_PROVIDER_RESPONSE
- PCRX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MS.PRE: ValueError: EMPTY_PROVIDER_RESPONSE
- OGN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ROKU: ValueError: EMPTY_PROVIDER_RESPONSE
- BLFS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- HZO: ValueError: EMPTY_PROVIDER_RESPONSE
- NWE: ValueError: EMPTY_PROVIDER_RESPONSE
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
- ALDF: ValueError: EMPTY_PROVIDER_RESPONSE
- MGPI: ValueError: EMPTY_PROVIDER_RESPONSE
- ITGR: ValueError: EMPTY_PROVIDER_RESPONSE
- VSME: ValueError: EMPTY_PROVIDER_RESPONSE
- IBO: ValueError: EMPTY_PROVIDER_RESPONSE
- KAZR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KNRX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LXFR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SSTI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ARI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CLGN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PTLE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- UTZ: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- IPFX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BOW: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PASG: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- VAL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BNT: ValueError: EMPTY_PROVIDER_RESPONSE
- TECH: ValueError: EMPTY_PROVIDER_RESPONSE
- AES: ValueError: EMPTY_PROVIDER_RESPONSE
- DSGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ACHV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- EZRA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- JATT: ValueError: EMPTY_PROVIDER_RESPONSE
- KPTI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LAB: ValueError: EMPTY_PROVIDER_RESPONSE
- TCBI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- OMEX: ValueError: EMPTY_PROVIDER_RESPONSE
- ALIS: ValueError: EMPTY_PROVIDER_RESPONSE
- PSNL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CRMT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PBK: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- FULC: ValueError: EMPTY_PROVIDER_RESPONSE
- JACS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- RPID: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GWH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SLE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CCHH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- RUBI: ValueError: EMPTY_PROVIDER_RESPONSE
- WFF: ValueError: EMPTY_PROVIDER_RESPONSE
- ZNB: ValueError: EMPTY_PROVIDER_RESPONSE

Immutable predictions, signals, fingerprints and attempts verified unchanged; rotation cursor unchanged.
