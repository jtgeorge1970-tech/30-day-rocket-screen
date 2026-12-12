# OFTS daily research

Market session: 2026-12-11
Selected: 199; refreshed: 124; refresh errors: 78
Qualified prediction cohorts saved: 45; current coverage: 124/199
Outcome counts: {'CORPORATE_ACTION_REVIEW': 119, 'INELIGIBLE_DATA': 7860, 'MATURE': 13409, 'MISSING_SESSIONS': 49, 'PENDING': 13153}
Cycle fingerprints saved: 133/237
Signal states: BUY=1, SELL=8, NO_TRADE=228
Cycle ledger: pending entries=1; open positions=34; closed trades=67; SPY pairs=67
Cycle-speed report card: READY; closed forward trades=67; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 12.416303247842965-62.21094057522518; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 20, '40_TO_49_999': 55, '50_TO_59_999': 52, '60_TO_69_999': 6, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=1; viability NO_TRADE=129
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=92; REVIEW=41; INSUFFICIENT=79
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| TLN | 62.211 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 8.223064981899942 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [11, 2, 9] | [11, 6, 3] | 1.25 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.301229790357384 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 20.0 | 20.36604803041353 | MEDIUM |
| GLXY | 61.855 | CANDIDATE | NO_TRADE | DOWNTREND | 9.783550612816239 | [11.85, 9.78, 8.99] | [30.04, 15.35, 23.04] | 0.4247172297411883 | 3 | STABLE_3_OF_3 | [8, 5, 6] | [5, 4, 6] | [11, 2, 9] | [4, 6, 3] | 1.725 | DISSIPATING | False | 8.989902804207194 | 14.873692124845535 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 31.02357961284737 | MEDIUM |
| AKAM | 61.795 | CANDIDATE | NO_TRADE | DOWNTREND | 17.818606627850574 | [14.14, 17.82, 33.71] | [5.39, 13.36, 6.0] | 2.9717335475881357 | 3 | STABLE_3_OF_3 | [12, 17, 13] | [8, 10, 12] | [7, 13, 11] | [7, 9, 16] | 1.261111111111111 | STABLE_OR_MIXED | False | 33.709319980802356 | 13.34260924330456 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 17.260784530300764 | HIGH |
| ALKT | 60.968 | CANDIDATE | NO_TRADE | STABLE_RANGE | 12.025316498142846 | [16.75, 14.68, 11.27] | [9.97, 7.18, 3.04] | 2.0441371172551683 | 3 | STABLE_3_OF_3 | [6, 11, 13] | [5, 19, 5] | [2, 10, 15] | [5, 14, 11] | 1.5545454545454547 | DISSIPATING | False | 11.270981787489042 | 10.749643187415638 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 28 | 19.143881255098826 | MEDIUM |
| GAP | 60.324 | CANDIDATE | NO_TRADE | IRREGULAR | 15.474578036644093 | [8.0, 3.49, 26.02] | [5.69, 3.84, 5.48] | 1.459488873156669 | 2 | WATCH_2_OF_3 | [4, 3, 13] | [5, 9, 8] | [5, 3, 9] | [12, 8, 9] | 0.5277777777777778 | STABLE_OR_MIXED | False | 26.024476590671842 | 9.566327345043412 | WATCH | NO_TRADE | FALLING | MIXED | 31 | 18.55103163664811 | MEDIUM |
| FPI | 60.106 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.009908581350023 | [4.88, 19.81, 11.86] | [3.23, 3.69, 22.89] | 3.2125571761550247 | 2 | WATCH_2_OF_3 | [18, 24, 3] | [24, 13, 54] | [7, 23, 3] | [9, 16, 57] | 0.59375 | STABLE_OR_MIXED | False | 11.860720373856948 | 9.756506669569676 | WATCH | NO_TRADE | INSUFFICIENT | MIXED | 74.0 | 20.271419432194115 | HIGH |
| SGML | 59.637 | CANDIDATE | NO_TRADE | DOWNTREND | 17.721513002364063 | [14.36, 19.1, 8.08] | [12.97, 7.87, 11.21] | 1.2807131560848177 | 3 | STABLE_3_OF_3 | [10, 6, 5] | [8, 6, 3] | [11, 2, 9] | [6, 7, 3] | 1.25 | STABLE_OR_MIXED | False | 8.076924346607782 | 15.376207554305694 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.5 | 26.420078661121916 | MEDIUM |
| SPGI | 59.631 | CANDIDATE | NO_TRADE | INSUFFICIENT | 8.88140168274687 | [4.37, 24.7, 8.88] | [4.72, 4.3, 7.88] | 1.881084837430375 | 2 | WATCH_2_OF_3 | [4, 43, 23] | [7, 13, 11] | [12, 21, 35] | [9, 10, 7] | 2.212121212121212 | DISSIPATING | False | 8.88140168274687 | 7.622644701598043 | WATCH | NO_TRADE | INSUFFICIENT | MIXED | 35.0 | 12.047373424014074 | MEDIUM |
| WRBY | 59.055 | CANDIDATE | NO_TRADE | INSUFFICIENT | 10.9795940165617 | [41.9, 8.87, 7.79] | [12.65, 6.29, 11.01] | 0.8058616269219123 | 3 | STABLE_3_OF_3 | [11, 7, 14] | [3, 9, 8] | [9, 8, 8] | [8, 6, 13] | 1.1875 | STABLE_OR_MIXED | False | 7.787067722877428 | 12.7620598972776 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 33.0 | 26.538326823170223 | HIGH |
| CNM | 58.963 | CANDIDATE | NO_TRADE | INSUFFICIENT | 10.358463653103044 | [4.2, 10.36, 3.57] | [5.35, 6.01, 20.52] | 0.6989281125189875 | 1 | UNSTABLE | [3, 13, 7] | [18, 10, 32] | [20, 10, 10] | [24, 7, 20] | 0.4444444444444444 | DISSIPATING | False | 3.57234588470412 | 8.926674749245201 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | INSUFFICIENT | 50.0 | 16.820892711308378 | HIGH |
| BOLT | 58.659 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 13.849293814829466 | [59.18, 5.29, 13.85] | [24.2, 6.53, 7.75] | 1.787005983375746 | 3 | STABLE_3_OF_3 | [4, 6, 20] | [9, 2, 3] | [3, 8, 14] | [4, 8, 2] | 2.0 | DISSIPATING | False | 13.849293814829466 | 11.142060719249805 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 31 | 24.03589597271901 | HIGH |
| ESNT | 58.644 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.7309879593349304 | [3.71, 3.73, 2.96] | [9.81, 6.74, 8.31] | 0.4459791677791262 | 0 | UNSTABLE | [3, 12, 6] | [24, 8, 11] | [12, 9, 9] | [21, 8, 7] | 0.8352272727272727 | DISSIPATING | False | 2.9596993932097027 | 6.7594840137470085 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 54.0 | 12.918951281364032 | HIGH |
| GFR | 58.532 | CANDIDATE | NO_TRADE | STABLE_RANGE | 4.94752503645266 | [21.29, 6.36, 4.95] | [4.37, 14.36, 2.62] | 1.4549538830900355 | 2 | UNSTABLE | [18, 6, 3] | [7, 16, 2] | [10, 5, 10] | [7, 12, 11] | 0.8831168831168831 | STABLE_OR_MIXED | False | 4.94752503645266 | 8.252773269258613 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | FALLING | 16.5 | 14.64788698341325 | MEDIUM |
| TRNS | 58.308 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.14238472761752 | [25.28, 9.15, 20.02] | [5.38, 7.42, 9.97] | 2.6986292949909716 | 3 | STABLE_3_OF_3 | [4, 3, 15] | [9, 12, 6] | [6, 4, 11] | [9, 14, 4] | 0.5555555555555556 | STABLE_OR_MIXED | False | 20.017210246316928 | 9.719492940484566 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33.5 | 18.597523939979453 | MEDIUM |
| YARW | 58.116 | CANDIDATE | NO_TRADE | DOWNTREND | 6.188917472195277 | [9.48, 3.83, 6.19] | [4.41, 44.34, 47.75] | 0.13958424050055102 | 2 | WATCH_2_OF_3 | [3, 3, 2] | [5, 12, 10] | [6, 3, 2] | [5, 9, 11] | 0.31666666666666665 | DISSIPATING | False | 6.188917472195277 | 14.998500341866702 | WATCH | NO_TRADE | FALLING | FALLING | 36.5 | 45.79439252336449 | MEDIUM |
| RITM | 57.576 | CANDIDATE | NO_TRADE | INSUFFICIENT | 11.801239587031787 | [4.31, 12.56, 11.8] | [14.14, 4.43, 3.1] | 2.666003958252883 | 2 | WATCH_2_OF_3 | [17, 14, 16] | [13, 11, 23] | [3, 24, 11] | [10, 30, 18] | 0.920940170940171 | STABLE_OR_MIXED | False | 11.801239587031787 | 7.602121295520963 | WATCH | NO_TRADE | FALLING | INSUFFICIENT | 80.0 | 15.590207612148067 | MEDIUM |
| NXTC | 57.431 | CANDIDATE | NO_TRADE | STABLE_RANGE | 25.60553918677431 | [5.58, 37.62, 9.61] | [3.78, 22.46, 15.13] | 0.6351623502593585 | 3 | STABLE_3_OF_3 | [3, 9, 2] | [3, 4, 7] | [8, 3, 8] | [7, 3, 3] | 1.7083333333333333 | DISSIPATING | False | 9.612409003572942 | 22.29747750653301 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 21 | 33.400762186308256 | LOW |
| RMBS | 57.316 | CANDIDATE | NO_TRADE | IRREGULAR | 5.5655752924003155 | [14.06, 22.27, 5.57] | [6.28, 4.96, 22.5] | 2.2386496567033323 | 3 | STABLE_3_OF_3 | [8, 7, 4] | [5, 4, 6] | [2, 7, 4] | [6, 3, 11] | 1.0333333333333332 | STABLE_OR_MIXED | False | 5.5655752924003155 | 14.082571189977362 | FADING | NO_TRADE | MIXED | FALLING | 27 | 25.841306678660914 | MEDIUM |
| WYFI | 57.313 | CANDIDATE | NO_TRADE | STABLE_RANGE | 16.220475988620485 | [13.25, 16.22, 72.15] | [24.68, 13.28, 22.69] | 0.7148008545355105 | 3 | STABLE_3_OF_3 | [2, 8, 7] | [24, 4, 4] | [3, 8, 3] | [23, 5, 3] | 1.175 | STABLE_OR_MIXED | False | 72.15383969820464 | 19.646438228445845 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 16.0 | 35.01805181550155 | MEDIUM |
| LEN | 57.226 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.582510426823253 | [3.2, 8.58, 3.8] | [4.25, 23.79, 7.09] | 0.5362684983338827 | 1 | UNSTABLE | [3, 12, 9] | [12, 17, 2] | [3, 9, 12] | [11, 7, 14] | 0.7840909090909092 | DISSIPATING | False | 3.7997923709053305 | 7.560106563926074 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 31 | 12.792253413911897 | MEDIUM |
| DCH | 57.180 | CANDIDATE | NO_TRADE | DOWNTREND | 20.469083719285052 | [5.74, 6.11, 29.22] | [15.13, 14.48, 8.24] | 0.421823511529069 | 3 | STABLE_3_OF_3 | [4, 7, 11] | [11, 20, 17] | [2, 11, 13] | [18, 20, 6] | 0.511437908496732 | DISSIPATING | False | 29.222524048636366 | 11.004279867092574 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 39 | 24.69415134337699 | MEDIUM |
| DNLI | 57.161 | CANDIDATE | NO_TRADE | STABLE_RANGE | 11.460894896458552 | [19.02, 3.09, 28.33] | [3.02, 9.53, 4.18] | 4.553387100926218 | 2 | WATCH_2_OF_3 | [18, 3, 17] | [4, 19, 13] | [14, 8, 14] | [18, 14, 6] | 1.1538461538461537 | STABLE_OR_MIXED | False | 28.33333545260959 | 9.781485724125142 | WATCH | NO_TRADE | FALLING | MIXED | 25.0 | 18.38123526791431 | MEDIUM |
| CD | 57.111 | CANDIDATE | NO_TRADE | IRREGULAR | 29.94791361076441 | [54.74, 16.23, 29.95] | [17.83, 5.83, 9.84] | 3.0447055090577675 | 3 | STABLE_3_OF_3 | [4, 4, 4] | [6, 3, 7] | [3, 6, 4] | [3, 7, 3] | 1.0 | STABLE_OR_MIXED | False | 29.94791361076441 | 20.31321464221946 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 14.5 | 35.00000127724241 | MEDIUM |
| DNA | 57.052 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.389121728478148 | [3.89, 13.39, 5.57] | [37.18, 18.27, 24.2] | 0.23025482697169786 | 2 | WATCH_2_OF_3 | [10, 7, 3] | [13, 5, 3] | [11, 3, 7] | [10, 7, 3] | 1.2 | DISSIPATING | False | 5.571426664079948 | 16.07073659902465 | WATCH | NO_TRADE | FALLING | RISING | 20 | 27.279563867987545 | MEDIUM |
| GLSI | 56.942 | CANDIDATE | NO_TRADE | STABLE_RANGE | 25.46973437880462 | [12.76, 49.56, 25.47] | [17.37, 13.88, 22.74] | 1.4662044504184901 | 3 | STABLE_3_OF_3 | [7, 7, 9] | [10, 7, 6] | [10, 7, 7] | [11, 6, 4] | 1.0833333333333335 | STABLE_OR_MIXED | False | 25.46973437880462 | 18.192791849260498 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 21 | 28.03240100746764 | LOW |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 1 of 110 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| CERT | 53.061 | 13.66612143863718 | [32.87, 14.1, 11.56] | [11.92, 5.65, 35.71] | 1.182495531687231 | 3 | [17, 8, 16] | [13, 5, 26] | [20, 17, 14] | [3, 14, 12] | 1.323717948717949 | 13.169031971378594 |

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
    "observations": 507,
    "positive_net_pct": 37.08086785009862,
    "average_net_pct": -1.5715004667732313,
    "average_positive_pct": 4.38585569441921,
    "average_nonpositive_pct": -5.082418831363136,
    "benchmark_pairs": 507,
    "average_excess_pct": -0.40571338468063445,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 2879,
    "positive_net_pct": 44.21674192427926,
    "average_net_pct": -0.7534978392080676,
    "average_positive_pct": 6.534899602841029,
    "average_nonpositive_pct": -6.530664678391442,
    "benchmark_pairs": 2879,
    "average_excess_pct": 0.4582641347220905,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 332,
    "positive_net_pct": 45.18072289156626,
    "average_net_pct": -1.4822283773143259,
    "average_positive_pct": 5.407303085036721,
    "average_nonpositive_pct": -7.160413648482776,
    "benchmark_pairs": 332,
    "average_excess_pct": -0.3835953425202108,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 442,
    "positive_net_pct": 44.57013574660633,
    "average_net_pct": -1.98472336966374,
    "average_positive_pct": 5.593045895967151,
    "average_nonpositive_pct": -8.077868452640411,
    "benchmark_pairs": 442,
    "average_excess_pct": -0.16833345126117996,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 2487,
    "positive_net_pct": 42.501005227181345,
    "average_net_pct": -1.3954938066327804,
    "average_positive_pct": 9.283328418918927,
    "average_nonpositive_pct": -9.288861004121012,
    "benchmark_pairs": 2487,
    "average_excess_pct": 0.6819432756484732,
    "worst_adverse_excursion_pct": -88.15789411768027
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 299,
    "positive_net_pct": 51.17056856187291,
    "average_net_pct": -0.6869033781414607,
    "average_positive_pct": 7.345714588820639,
    "average_nonpositive_pct": -9.104646864067503,
    "benchmark_pairs": 299,
    "average_excess_pct": 1.0272394299262322,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 292,
    "positive_net_pct": 44.178082191780824,
    "average_net_pct": -4.967209752733925,
    "average_positive_pct": 6.438417167602219,
    "average_nonpositive_pct": -13.99374884919626,
    "benchmark_pairs": 292,
    "average_excess_pct": -0.5920048843917401,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 1790,
    "positive_net_pct": 36.42458100558659,
    "average_net_pct": -4.204169942297454,
    "average_positive_pct": 13.65867689103081,
    "average_nonpositive_pct": -14.438419621849315,
    "benchmark_pairs": 1790,
    "average_excess_pct": 0.15757071585236707,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 197,
    "positive_net_pct": 40.609137055837564,
    "average_net_pct": -3.542533030869782,
    "average_positive_pct": 11.184505213156246,
    "average_nonpositive_pct": -13.612302770374756,
    "benchmark_pairs": 197,
    "average_excess_pct": 0.6839101948257744,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 164,
    "positive_net_pct": 45.1219512195122,
    "average_net_pct": -7.7286923269261685,
    "average_positive_pct": 6.247885173062549,
    "average_nonpositive_pct": -19.220544938028,
    "benchmark_pairs": 164,
    "average_excess_pct": -1.9042608380977375,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1014,
    "positive_net_pct": 38.16568047337278,
    "average_net_pct": -4.002720936693515,
    "average_positive_pct": 16.226963278954774,
    "average_nonpositive_pct": -16.48898535687833,
    "benchmark_pairs": 1014,
    "average_excess_pct": 1.884894325040843,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 125,
    "positive_net_pct": 43.2,
    "average_net_pct": -7.181459884626929,
    "average_positive_pct": 10.818506613709003,
    "average_nonpositive_pct": -20.87157524955849,
    "benchmark_pairs": 125,
    "average_excess_pct": -1.132344668002707,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)
- IQMX: INSUFFICIENT_POST_REGIME_HISTORY; post-event bars=114; raw bars=386; event=2026-07-02; source=https://www.nasdaq.com/press-release/iqm-quantum-computers-and-real-asset-acquisition-corp-complete-combination-trading

## Refresh failures
- HZO: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- NWE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- DV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ALL.PRH: ValueError: EMPTY_PROVIDER_RESPONSE
- ATKR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WFC.PRY: ValueError: EMPTY_PROVIDER_RESPONSE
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
- VAL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BNT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- TECH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- AES: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- DSGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ACHV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- EZRA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- JATT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- KPTI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LAB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- TCBI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- OMEX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- ALIS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- PSNL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
