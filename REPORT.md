# OFTS daily research

Market session: 2026-12-04
Selected: 184; refreshed: 124; refresh errors: 73
Qualified prediction cohorts saved: 40; current coverage: 124/184
Outcome counts: {'CORPORATE_ACTION_REVIEW': 89, 'INELIGIBLE_DATA': 5970, 'MATURE': 11078, 'MISSING_SESSIONS': 31, 'PENDING': 12507}
Cycle fingerprints saved: 139/227
Signal states: BUY=1, SELL=0, NO_TRADE=226
Cycle ledger: pending entries=1; open positions=48; closed trades=49; SPY pairs=49
Cycle-speed report card: READY; closed forward trades=49; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 9.728137871955788-64.07460214346207; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 27, '40_TO_49_999': 49, '50_TO_59_999': 57, '60_TO_69_999': 6, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=2; viability NO_TRADE=136
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=106; REVIEW=33; INSUFFICIENT=88
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| TRNS | 64.075 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.145248611633328 | [9.97, 25.28, 9.15] | [13.37, 5.38, 7.42] | 1.3442016749303707 | 3 | STABLE_3_OF_3 | [6, 4, 3] | [28, 9, 12] | [6, 4, 11] | [9, 14, 4] | 0.5 | STABLE_OR_MIXED | False | 9.145248611633328 | 9.552755907511413 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 34 | 17.870775968554845 | MEDIUM |
| MWH | 61.875 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.842042335413549 | [15.21, 17.93, 9.84] | [9.76, 11.38, 13.52] | 1.3365853122913098 | 3 | STABLE_3_OF_3 | [3, 9, 5] | [9, 11, 17] | [4, 11, 2] | [12, 19, 5] | 0.3939393939393939 | STABLE_OR_MIXED | False | 9.842042335413549 | 11.421858318531408 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 47.5 | 35.23344052246027 | HIGH |
| YARW | 61.637 | CANDIDATE | NO_TRADE | DOWNTREND | 17.52360594176142 | [44.34, 47.75, 9.48] | [7.53, 10.38, 4.41] | 5.890651628669596 | 3 | STABLE_3_OF_3 | [12, 10, 3] | [5, 3, 5] | [9, 11, 6] | [5, 3, 5] | 1.9 | DISSIPATING | False | 9.478363817645574 | 15.632932826380697 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 36.5 | 45.79439252336449 | MEDIUM |
| GLXY | 61.617 | CANDIDATE | NO_TRADE | DOWNTREND | 9.783550612816239 | [23.04, 11.85, 9.78] | [7.7, 30.04, 15.35] | 0.7720866998804073 | 3 | STABLE_3_OF_3 | [6, 8, 5] | [21, 5, 4] | [3, 11, 2] | [23, 4, 6] | 0.85 | STABLE_OR_MIXED | False | 9.783550612816239 | 14.787338445490782 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 31.02357961284737 | MEDIUM |
| GFR | 60.517 | CANDIDATE | NO_TRADE | STABLE_RANGE | 4.94752503645266 | [21.29, 6.36, 4.95] | [4.37, 14.36, 2.62] | 1.4549538830900355 | 2 | UNSTABLE | [18, 6, 3] | [7, 16, 2] | [10, 5, 10] | [7, 12, 11] | 0.8831168831168831 | STABLE_OR_MIXED | False | 4.94752503645266 | 8.3155109794451 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | FALLING | 16.5 | 14.64788698341325 | MEDIUM |
| CCCC | 60.028 | CANDIDATE | NO_TRADE | INSUFFICIENT | 22.539683068300185 | [13.93, 6.78, 45.08] | [11.74, 12.06, 21.84] | 1.1550526372035155 | 3 | STABLE_3_OF_3 | [4, 8, 13] | [20, 7, 9] | [8, 8, 10] | [18, 8, 5] | 0.9444444444444444 | STABLE_OR_MIXED | False | 45.081962247396 | 16.240239800846684 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 31 | 31.237700920009118 | MEDIUM |
| SPGI | 59.716 | CANDIDATE | NO_TRADE | INSUFFICIENT | 14.272715050622754 | [7.88, 4.37, 24.7] | [6.24, 4.72, 4.3] | 1.6695164333270074 | 2 | WATCH_2_OF_3 | [11, 4, 43] | [8, 7, 13] | [12, 21, 35] | [9, 10, 7] | 1.8541666666666667 | DISSIPATING | False | 24.70293218258719 | 7.628868970437515 | WATCH | NO_TRADE | INSUFFICIENT | MIXED | 35.0 | 12.047373424014074 | MEDIUM |
| TLN | 59.589 | CANDIDATE | NO_TRADE | IRREGULAR | 9.584876804487408 | [22.28, 9.58, 14.55] | [6.38, 6.39, 7.29] | 2.2785726816074017 | 3 | STABLE_3_OF_3 | [7, 7, 7] | [4, 12, 3] | [3, 11, 2] | [17, 11, 6] | 1.0113636363636362 | STABLE_OR_MIXED | False | 14.550735562476502 | 11.57210155784588 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 22.5 | 20.36604803041353 | MEDIUM |
| WRBY | 59.495 | CANDIDATE | NO_TRADE | INSUFFICIENT | 14.200592976461513 | [11.01, 41.9, 8.87] | [18.71, 12.65, 6.29] | 0.8703031911300206 | 3 | STABLE_3_OF_3 | [8, 11, 7] | [9, 3, 9] | [13, 9, 8] | [6, 8, 6] | 1.1944444444444444 | STABLE_OR_MIXED | False | 8.873453820565746 | 13.730568018676472 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 33.0 | 26.538326823170223 | HIGH |
| JOE | 59.125 | CANDIDATE | NO_TRADE | IRREGULAR | 12.017291777646655 | [6.26, 12.02, 4.61] | [17.63, 3.15, 8.79] | 0.712388764372316 | 2 | UNSTABLE | [5, 7, 13] | [42, 13, 29] | [25, 7, 13] | [13, 44, 7] | 0.6206896551724138 | STABLE_OR_MIXED | False | 4.610765963239638 | 7.460402209132391 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 40 | 12.242983984174383 | MEDIUM |
| AMRZ | 59.114 | CANDIDATE | NO_TRADE | INSUFFICIENT | 11.551533663773373 | [20.01, 5.19, 13.32] | [2.8, 3.89, 2.66] | 4.750589207959454 | 3 | STABLE_3_OF_3 | [26, 2, 16] | [17, 12, 3] | [16, 13, 7] | [12, 4, 12] | 1.2083333333333333 | STABLE_OR_MIXED | False | 13.316263417501872 | 6.750764776715579 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | MIXED | 29.0 | 12.542588382621943 | HIGH |
| CD | 59.068 | CANDIDATE | NO_TRADE | DOWNTREND | 16.225750686325924 | [9.84, 54.74, 16.23] | [32.16, 17.83, 5.83] | 0.9099146299706931 | 3 | STABLE_3_OF_3 | [7, 4, 4] | [5, 6, 3] | [7, 3, 3] | [5, 9, 3] | 0.7 | STABLE_OR_MIXED | False | 16.225750686325924 | 19.856716044119807 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 15.0 | 35.00000127724241 | MEDIUM |
| GAP | 58.792 | CANDIDATE | NO_TRADE | INSUFFICIENT | 15.474578036644093 | [8.0, 3.49, 26.02] | [5.69, 3.84, 5.48] | 1.459488873156669 | 2 | WATCH_2_OF_3 | [4, 3, 13] | [5, 9, 8] | [5, 3, 9] | [12, 8, 9] | 0.5277777777777778 | STABLE_OR_MIXED | False | 26.024476590671842 | 9.815250187853396 | WATCH | NO_TRADE | INSUFFICIENT | MIXED | 37.0 | 19.343544868727246 | MEDIUM |
| LEGN | 58.406 | CANDIDATE | NO_TRADE | INSUFFICIENT | 15.118485670071902 | [11.24, 21.92, 15.12] | [11.49, 10.11, 17.0] | 1.3152434398607804 | 3 | STABLE_3_OF_3 | [11, 9, 8] | [6, 10, 19] | [4, 11, 14] | [11, 12, 18] | 0.9083333333333333 | STABLE_OR_MIXED | False | 15.118485670071902 | 15.396911338745992 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 43.5 | 24.778762331620573 | MEDIUM |
| SGML | 58.318 | CANDIDATE | NO_TRADE | DOWNTREND | 14.36313617215552 | [11.21, 14.36, 19.1] | [3.53, 12.97, 7.87] | 1.8251699476761865 | 3 | STABLE_3_OF_3 | [3, 10, 6] | [6, 8, 6] | [3, 11, 2] | [9, 6, 7] | 0.7142857142857143 | STABLE_OR_MIXED | False | 19.09547106538958 | 15.49269580282044 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24 | 26.22992979195537 | MEDIUM |
| ESNT | 58.194 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.7309879593349304 | [8.31, 3.71, 3.73] | [3.06, 9.81, 6.74] | 0.5531912450411703 | 1 | UNSTABLE | [11, 3, 12] | [6, 24, 8] | [12, 9, 9] | [21, 8, 7] | 1.25 | DISSIPATING | False | 3.7309879593349304 | 7.044677817343398 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 53 | 12.641914967787642 | HIGH |
| ASAN | 57.938 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.151926162682571 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [13, 11, 14] | [16, 9, 5] | 1.0555555555555556 | DISSIPATING | False | 13.151926162682571 | 14.638049374028453 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33.0 | 26.89873797353719 | MEDIUM |
| SMPL | 57.576 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.430826946479496 | [3.84, 36.31, 4.98] | [12.54, 3.66, 18.66] | 0.39717293579457325 | 1 | UNSTABLE | [4, 9, 6] | [11, 8, 22] | [4, 8, 12] | [12, 7, 19] | 0.606060606060606 | DISSIPATING | False | 4.979248284632765 | 9.976945269505935 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | RISING | 31.5 | 17.928629303548817 | LOW |
| NOVT | 57.192 | CANDIDATE | NO_TRADE | STABLE_RANGE | 6.2162997353462535 | [17.38, 10.74, 6.22] | [7.05, 13.41, 6.76] | 1.5241927548832708 | 3 | STABLE_3_OF_3 | [12, 7, 10] | [15, 19, 6] | [14, 11, 2] | [16, 16, 6] | 0.6770833333333333 | STABLE_OR_MIXED | False | 6.2162997353462535 | 10.321024452035708 | FADING | NO_TRADE | MIXED | FALLING | 61.0 | 25.274728345769148 | MEDIUM |
| AKAM | 57.163 | CANDIDATE | NO_TRADE | DOWNTREND | 17.818606627850574 | [6.0, 14.14, 17.82] | [5.28, 5.39, 13.36] | 2.6259972073716815 | 3 | STABLE_3_OF_3 | [12, 12, 17] | [10, 8, 10] | [7, 13, 11] | [7, 9, 16] | 1.2111111111111112 | STABLE_OR_MIXED | False | 17.818606627850574 | 12.69976076782352 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 32 | 19.64519470497008 | MEDIUM |
| ALKT | 57.132 | CANDIDATE | NO_TRADE | STABLE_RANGE | 12.025316498142846 | [16.75, 14.68, 11.27] | [27.64, 9.97, 7.18] | 1.471687534953808 | 3 | STABLE_3_OF_3 | [11, 11, 13] | [20, 20, 19] | [13, 10, 15] | [7, 33, 14] | 0.7392857142857143 | STABLE_OR_MIXED | True | 11.270981787489042 | 12.110318973528303 | REVIEW | REVIEW | FALLING | MIXED | 29.0 | 19.961241886067207 | MEDIUM |
| WYFI | 56.953 | CANDIDATE | NO_TRADE | DOWNTREND | 16.220475988620485 | [13.25, 16.22, 72.15] | [24.68, 13.28, 22.69] | 0.7148008545355105 | 3 | STABLE_3_OF_3 | [2, 8, 7] | [24, 4, 4] | [3, 8, 3] | [23, 5, 3] | 1.175 | STABLE_OR_MIXED | False | 72.15383969820464 | 19.349444889670444 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 16 | 34.65308544466677 | MEDIUM |
| GLSI | 56.706 | CANDIDATE | NO_TRADE | STABLE_RANGE | 25.46973437880462 | [12.76, 49.56, 25.47] | [17.37, 13.88, 22.74] | 1.4662044504184901 | 3 | STABLE_3_OF_3 | [7, 7, 9] | [10, 7, 6] | [10, 7, 7] | [11, 6, 4] | 1.0833333333333335 | STABLE_OR_MIXED | False | 25.46973437880462 | 18.33188188299258 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 21 | 28.03240100746764 | LOW |
| VSAT | 56.685 | CANDIDATE | NO_TRADE | STABLE_RANGE | 26.507243845299566 | [32.64, 26.51, 36.28] | [7.66, 6.82, 6.39] | 4.783777616816457 | 3 | STABLE_3_OF_3 | [5, 10, 13] | [12, 3, 8] | [4, 10, 11] | [10, 7, 6] | 1.3392857142857144 | STABLE_OR_MIXED | False | 36.277995834209435 | 14.854209992916694 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 28 | 24.720452017476006 | LOW |
| SMP | 56.373 | CANDIDATE | NO_TRADE | STABLE_RANGE | 3.619178552713742 | [26.84, 2.73, 3.62] | [3.64, 12.21, 2.91] | 0.9954031359721262 | 1 | UNSTABLE | [27, 10, 6] | [3, 20, 15] | [24, 3, 7] | [16, 14, 18] | 0.5520833333333333 | STABLE_OR_MIXED | False | 3.619178552713742 | 7.421974358824645 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | FALLING | 35 | 11.480922231912803 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 2 of 115 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| ALKT | 57.132 | 12.025316498142846 | [16.75, 14.68, 11.27] | [27.64, 9.97, 7.18] | 1.471687534953808 | 3 | [11, 11, 13] | [20, 20, 19] | [13, 10, 15] | [7, 33, 14] | 0.7392857142857143 | 12.110318973528303 |
| PTEN | 53.707 | 13.673655091042857 | [14.22, 17.46, 11.26] | [29.35, 14.15, 4.11] | 1.0048561783587695 | 3 | [28, 9, 10] | [15, 8, 4] | [17, 12, 9] | [14, 8, 16] | 1.0535714285714286 | 12.434091666684356 |

## Mature outcomes by score and horizon
```json
[
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 5,
    "score_band": "0-40",
    "observations": 9,
    "positive_net_pct": 22.22222222222222,
    "average_net_pct": -2.4042649451013145,
    "average_positive_pct": 3.535550998543635,
    "average_nonpositive_pct": -4.101355214714158,
    "benchmark_pairs": 9,
    "average_excess_pct": -0.21011657038036496,
    "worst_adverse_excursion_pct": -13.595710342333245
  },
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 77,
    "positive_net_pct": 38.96103896103896,
    "average_net_pct": -3.572760627165922,
    "average_positive_pct": 4.412636113262518,
    "average_nonpositive_pct": -8.669822376375567,
    "benchmark_pairs": 77,
    "average_excess_pct": -1.3786122524449742,
    "worst_adverse_excursion_pct": -40.99756998687247
  },
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 11,
    "positive_net_pct": 18.181818181818183,
    "average_net_pct": -6.120536161300652,
    "average_positive_pct": 5.132624031052579,
    "average_nonpositive_pct": -8.621238426268038,
    "benchmark_pairs": 11,
    "average_excess_pct": -3.9263877865797028,
    "worst_adverse_excursion_pct": -24.34210416242579
  },
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 9,
    "positive_net_pct": 44.44444444444444,
    "average_net_pct": -3.0424148117701404,
    "average_positive_pct": 1.3552946041324676,
    "average_nonpositive_pct": -6.560582344492227,
    "benchmark_pairs": 9,
    "average_excess_pct": -0.42709111494489593,
    "worst_adverse_excursion_pct": -15.498938708303832
  },
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 77,
    "positive_net_pct": 41.55844155844156,
    "average_net_pct": -2.5891565191497574,
    "average_positive_pct": 10.442966882624233,
    "average_nonpositive_pct": -11.856444271522372,
    "benchmark_pairs": 77,
    "average_excess_pct": 0.026167177675487083,
    "worst_adverse_excursion_pct": -41.60583899263223
  },
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 11,
    "positive_net_pct": 45.45454545454545,
    "average_net_pct": -5.263696113069489,
    "average_positive_pct": 4.8766883501241765,
    "average_nonpositive_pct": -13.71401649906421,
    "benchmark_pairs": 11,
    "average_excess_pct": -2.6483724162442455,
    "worst_adverse_excursion_pct": -24.34210416242579
  },
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 9,
    "positive_net_pct": 33.333333333333336,
    "average_net_pct": -6.584737508786917,
    "average_positive_pct": 2.8321757461285664,
    "average_nonpositive_pct": -11.293194136244658,
    "benchmark_pairs": 9,
    "average_excess_pct": -0.8003555737755099,
    "worst_adverse_excursion_pct": -31.422505458317453
  },
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 76,
    "positive_net_pct": 39.473684210526315,
    "average_net_pct": -6.370612734615107,
    "average_positive_pct": 13.220480505917298,
    "average_nonpositive_pct": -19.14741267409276,
    "benchmark_pairs": 76,
    "average_excess_pct": -0.5862307996037003,
    "worst_adverse_excursion_pct": -66.20208824777455
  },
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 11,
    "positive_net_pct": 27.272727272727273,
    "average_net_pct": -7.709895828528918,
    "average_positive_pct": 9.604041197653755,
    "average_nonpositive_pct": -14.20262221334742,
    "benchmark_pairs": 11,
    "average_excess_pct": -1.925513893517512,
    "worst_adverse_excursion_pct": -30.48245601804731
  },
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 9,
    "positive_net_pct": 33.333333333333336,
    "average_net_pct": -10.218361391121903,
    "average_positive_pct": 2.0275411297380272,
    "average_nonpositive_pct": -16.341312651551867,
    "benchmark_pairs": 9,
    "average_excess_pct": 1.4059212549814195,
    "worst_adverse_excursion_pct": -35.39192389633718
  },
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 76,
    "positive_net_pct": 21.05263157894737,
    "average_net_pct": -15.281089589747912,
    "average_positive_pct": 12.852476577733565,
    "average_nonpositive_pct": -22.783373901076313,
    "benchmark_pairs": 76,
    "average_excess_pct": -3.656806943644589,
    "worst_adverse_excursion_pct": -74.2160265141408
  },
  {
    "model_hash": "2efb29d640e0ca751d9f8d30781f9021b2e38310114999e253e7b21b7283c3c6",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 11,
    "positive_net_pct": 18.181818181818183,
    "average_net_pct": -18.6451848104542,
    "average_positive_pct": 15.295519477028343,
    "average_nonpositive_pct": -26.187563541005876,
    "benchmark_pairs": 11,
    "average_excess_pct": -7.0209021643508756,
    "worst_adverse_excursion_pct": -48.88093107299715
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "0-40",
    "observations": 442,
    "positive_net_pct": 38.009049773755656,
    "average_net_pct": -1.275804105103863,
    "average_positive_pct": 4.67674964162622,
    "average_nonpositive_pct": -4.925545088500412,
    "benchmark_pairs": 442,
    "average_excess_pct": -0.3301450073285362,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 2496,
    "positive_net_pct": 46.43429487179487,
    "average_net_pct": -0.3894858087069948,
    "average_positive_pct": 6.749290446044081,
    "average_nonpositive_pct": -6.5778490691830545,
    "benchmark_pairs": 2496,
    "average_excess_pct": 0.6213087472822546,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 299,
    "positive_net_pct": 47.82608695652174,
    "average_net_pct": -1.1386044920153384,
    "average_positive_pct": 5.442926731529331,
    "average_nonpositive_pct": -7.171674780264626,
    "benchmark_pairs": 299,
    "average_excess_pct": -0.1969209538855253,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 367,
    "positive_net_pct": 42.77929155313352,
    "average_net_pct": -2.336843280274787,
    "average_positive_pct": 6.055831564849314,
    "average_nonpositive_pct": -8.611366854962805,
    "benchmark_pairs": 367,
    "average_excess_pct": -0.2163150241728889,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 2146,
    "positive_net_pct": 42.684063373718544,
    "average_net_pct": -1.519238813734824,
    "average_positive_pct": 9.418498045270788,
    "average_nonpositive_pct": -9.664740409547136,
    "benchmark_pairs": 2146,
    "average_excess_pct": 0.746372988559434,
    "worst_adverse_excursion_pct": -88.15789411768027
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 248,
    "positive_net_pct": 49.193548387096776,
    "average_net_pct": -0.7795292237158759,
    "average_positive_pct": 7.9948487536592,
    "average_nonpositive_pct": -9.275355519269523,
    "benchmark_pairs": 248,
    "average_excess_pct": 1.1805093454886004,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 220,
    "positive_net_pct": 45.90909090909091,
    "average_net_pct": -5.094197172223867,
    "average_positive_pct": 6.6586987793040056,
    "average_nonpositive_pct": -15.069344156293734,
    "benchmark_pairs": 220,
    "average_excess_pct": -0.9792582318366477,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 1404,
    "positive_net_pct": 39.38746438746439,
    "average_net_pct": -3.2206804309071826,
    "average_positive_pct": 14.43070492428169,
    "average_nonpositive_pct": -14.690969621764324,
    "benchmark_pairs": 1404,
    "average_excess_pct": 0.9727200389116772,
    "worst_adverse_excursion_pct": -93.04037981042042
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 159,
    "positive_net_pct": 42.138364779874216,
    "average_net_pct": -3.2246548116262446,
    "average_positive_pct": 11.441960833926721,
    "average_nonpositive_pct": -13.905777075235473,
    "benchmark_pairs": 159,
    "average_excess_pct": 0.8047102701761616,
    "worst_adverse_excursion_pct": -47.09677302750536
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 112,
    "positive_net_pct": 47.32142857142857,
    "average_net_pct": -8.594066838963192,
    "average_positive_pct": 5.743345152921286,
    "average_nonpositive_pct": -21.4734369333679,
    "benchmark_pairs": 112,
    "average_excess_pct": -3.217433147760724,
    "worst_adverse_excursion_pct": -99.7727272607009
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 653,
    "positive_net_pct": 39.50995405819295,
    "average_net_pct": -2.6544072371691727,
    "average_positive_pct": 17.125328457193397,
    "average_nonpositive_pct": -15.573829538803434,
    "benchmark_pairs": 653,
    "average_excess_pct": 2.7393595209541326,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 86,
    "positive_net_pct": 45.348837209302324,
    "average_net_pct": -7.650145113473286,
    "average_positive_pct": 12.278359557086656,
    "average_nonpositive_pct": -24.186563882661332,
    "benchmark_pairs": 86,
    "average_excess_pct": -2.0063313700529983,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
- UUU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SVA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WPRT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- DYNC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BKH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BIPC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GSL.PRB: ValueError: EMPTY_PROVIDER_RESPONSE
- BWMN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SB.PRD: ValueError: EMPTY_PROVIDER_RESPONSE
- MET.PRA: ValueError: EMPTY_PROVIDER_RESPONSE
- WKEY: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ACVA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CBZ: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MIMI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BZH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- NATH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WALD: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LRHC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WFC.PRL: ValueError: EMPTY_PROVIDER_RESPONSE
- INDV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MAMK: ValueError: EMPTY_PROVIDER_RESPONSE
- MS.PRF: ValueError: EMPTY_PROVIDER_RESPONSE
- PSKY: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ALL.PRI: ValueError: EMPTY_PROVIDER_RESPONSE
- USB.PRH: ValueError: EMPTY_PROVIDER_RESPONSE
- ACA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- QRVO: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PERF: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GAM.PRB: ValueError: EMPTY_PROVIDER_RESPONSE
- SPG.PRJ: ValueError: EMPTY_PROVIDER_RESPONSE
- GS.PRA: ValueError: EMPTY_PROVIDER_RESPONSE
- NVNI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SB.PRC: ValueError: EMPTY_PROVIDER_RESPONSE
- SLP: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WBD: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LNAI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KVUE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ADIL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CCXI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GNTA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ALDF: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MGPI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ITGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- VSME: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- IBO: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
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
- VAL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BNT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- TECH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- ASA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- CCU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- CLBR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- DSGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- EIC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- FTW: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- KTN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- LEO: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MHNC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MTAL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- PSNL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RDIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
