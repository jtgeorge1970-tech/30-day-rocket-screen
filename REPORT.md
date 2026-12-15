# OFTS daily research

Market session: 2026-12-14
Selected: 203; refreshed: 122; refresh errors: 86
Qualified prediction cohorts saved: 45; current coverage: 122/203
Outcome counts: {'CORPORATE_ACTION_REVIEW': 125, 'INELIGIBLE_DATA': 7860, 'MATURE': 13876, 'MISSING_SESSIONS': 52, 'PENDING': 12677}
Cycle fingerprints saved: 97/203
Signal states: BUY=2, SELL=4, NO_TRADE=197
Cycle ledger: pending entries=0; open positions=32; closed trades=70; SPY pairs=70
Cycle-speed report card: READY; closed forward trades=70; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 10.363239971350492-62.200488441612784; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 17, '40_TO_49_999': 32, '50_TO_59_999': 43, '60_TO_69_999': 5, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=1; viability NO_TRADE=94
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=66; REVIEW=31; INSUFFICIENT=55
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| TLN | 62.200 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 8.223064981899942 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [11, 2, 9] | [11, 6, 3] | 1.25 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.44022772301306 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 20.0 | 20.36604803041353 | MEDIUM |
| GLXY | 61.813 | CANDIDATE | NO_TRADE | DOWNTREND | 9.783550612816239 | [11.85, 9.78, 8.99] | [30.04, 15.35, 23.04] | 0.4247172297411883 | 3 | STABLE_3_OF_3 | [8, 5, 6] | [5, 4, 6] | [11, 2, 9] | [4, 6, 3] | 1.725 | DISSIPATING | False | 8.989902804207194 | 14.7552542365916 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 31.02357961284737 | MEDIUM |
| ALKT | 61.029 | CANDIDATE | NO_TRADE | STABLE_RANGE | 12.025316498142846 | [16.75, 14.68, 11.27] | [9.97, 7.18, 3.04] | 2.0441371172551683 | 3 | STABLE_3_OF_3 | [6, 11, 13] | [5, 19, 5] | [10, 15, 13] | [14, 11, 2] | 1.690909090909091 | DISSIPATING | False | 11.270981787489042 | 11.073001707165927 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 28 | 19.143881255098826 | MEDIUM |
| GAP | 60.320 | CANDIDATE | NO_TRADE | IRREGULAR | 15.474578036644093 | [8.0, 3.49, 26.02] | [5.69, 3.84, 5.48] | 1.459488873156669 | 2 | WATCH_2_OF_3 | [4, 3, 13] | [5, 9, 8] | [5, 3, 9] | [12, 8, 9] | 0.5277777777777778 | STABLE_OR_MIXED | False | 26.024476590671842 | 9.279079248889696 | WATCH | NO_TRADE | FALLING | MIXED | 31 | 18.55103163664811 | MEDIUM |
| SGML | 59.635 | CANDIDATE | NO_TRADE | DOWNTREND | 17.721513002364063 | [14.36, 19.1, 8.08] | [12.97, 7.87, 11.21] | 1.2807131560848177 | 3 | STABLE_3_OF_3 | [10, 6, 5] | [8, 6, 3] | [11, 2, 9] | [6, 7, 3] | 1.25 | STABLE_OR_MIXED | False | 8.076924346607782 | 15.292968275021831 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.5 | 26.420078661121916 | MEDIUM |
| ARQQ | 59.243 | CANDIDATE | NO_TRADE | STABLE_RANGE | 64.22111020919397 | [4.83, 64.22, 66.99] | [16.82, 5.26, 37.3] | 3.817053389555632 | 2 | WATCH_2_OF_3 | [10, 4, 3] | [5, 4, 4] | [11, 2, 4] | [4, 7, 3] | 1.0 | STABLE_OR_MIXED | False | 66.98717051317335 | 20.292674958482472 | WATCH | NO_TRADE | MIXED | FALLING | 17.0 | 37.77589057841806 | MEDIUM |
| TRNS | 59.048 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.14238472761752 | [25.28, 9.15, 20.02] | [5.38, 7.42, 9.97] | 2.6986292949909716 | 3 | STABLE_3_OF_3 | [4, 3, 15] | [9, 12, 6] | [6, 4, 11] | [9, 14, 4] | 0.5555555555555556 | STABLE_OR_MIXED | False | 20.017210246316928 | 9.454437278319526 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33.5 | 18.597523939979453 | MEDIUM |
| WRBY | 58.963 | CANDIDATE | NO_TRADE | INSUFFICIENT | 7.787067722877428 | [8.87, 7.79, 6.56] | [6.29, 11.01, 41.9] | 0.7071991572847357 | 3 | STABLE_3_OF_3 | [7, 14, 2] | [9, 8, 11] | [9, 8, 8] | [8, 6, 13] | 0.8888888888888888 | STABLE_OR_MIXED | False | 6.556626960990131 | 12.541894313599776 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 33.0 | 26.538326823170223 | HIGH |
| BOLT | 58.807 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 13.849293814829466 | [59.18, 5.29, 13.85] | [24.2, 6.53, 7.75] | 1.787005983375746 | 3 | STABLE_3_OF_3 | [4, 6, 20] | [9, 2, 3] | [8, 14, 13] | [8, 2, 3] | 3.1666666666666665 | DISSIPATING | False | 13.849293814829466 | 11.05070868551284 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 31 | 24.03589597271901 | HIGH |
| BEAM | 58.374 | CANDIDATE | NO_TRADE | INSUFFICIENT | 7.353478370061883 | [4.45, 38.06, 7.35] | [6.22, 21.23, 7.42] | 0.9908046044038867 | 2 | WATCH_2_OF_3 | [3, 17, 4] | [3, 7, 4] | [3, 8, 14] | [2, 6, 5] | 1.3 | STABLE_OR_MIXED | False | 7.353478370061883 | 11.657114439508243 | WATCH | NO_TRADE | INSUFFICIENT | FALLING | 42.5 | 30.570163822200236 | MEDIUM |
| YARW | 58.232 | CANDIDATE | NO_TRADE | DOWNTREND | 8.630945960950665 | [9.48, 3.83, 6.19] | [4.41, 44.34, 47.75] | 0.13958424050055102 | 2 | WATCH_2_OF_3 | [3, 3, 2] | [5, 12, 10] | [3, 2, 3] | [9, 11, 6] | 0.31666666666666665 | DISSIPATING | False | 6.188917472195277 | 14.86590668382753 | WATCH | NO_TRADE | FALLING | FALLING | 36.5 | 45.79439252336449 | MEDIUM |
| SMP | 58.213 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.734633698810419 | [2.73, 3.62, 3.73] | [12.21, 2.91, 26.84] | 0.2963402181324908 | 0 | UNSTABLE | [10, 6, 5] | [20, 15, 27] | [24, 3, 7] | [16, 14, 18] | 0.36875 | DISSIPATING | False | 3.734633698810419 | 7.345008171837033 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | INSUFFICIENT | 35 | 10.721416574326291 | HIGH |
| GFR | 57.918 | CANDIDATE | NO_TRADE | STABLE_RANGE | 4.94752503645266 | [21.29, 6.36, 4.95] | [4.37, 14.36, 2.62] | 1.4549538830900355 | 2 | UNSTABLE | [18, 6, 3] | [7, 16, 2] | [10, 5, 10] | [7, 12, 11] | 0.8831168831168831 | STABLE_OR_MIXED | False | 4.94752503645266 | 8.20698163997627 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | FALLING | 16.5 | 14.64788698341325 | MEDIUM |
| CNM | 57.664 | CANDIDATE | NO_TRADE | INSUFFICIENT | 4.673829068566448 | [4.2, 10.36, 3.57] | [5.35, 6.01, 20.52] | 0.6989281125189875 | 1 | UNSTABLE | [3, 13, 7] | [18, 10, 32] | [10, 10, 3] | [7, 20, 20] | 0.4444444444444444 | DISSIPATING | False | 3.57234588470412 | 8.772534211070914 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | INSUFFICIENT | 45.0 | 16.592504961263565 | HIGH |
| RITM | 57.544 | CANDIDATE | NO_TRADE | INSUFFICIENT | 11.801239587031787 | [4.31, 12.56, 11.8] | [14.14, 4.43, 3.1] | 2.666003958252883 | 2 | WATCH_2_OF_3 | [17, 14, 16] | [13, 11, 23] | [3, 24, 11] | [10, 30, 18] | 0.920940170940171 | STABLE_OR_MIXED | False | 11.801239587031787 | 7.602121295520963 | WATCH | NO_TRADE | FALLING | INSUFFICIENT | 80.0 | 15.590207612148067 | MEDIUM |
| CD | 57.425 | CANDIDATE | NO_TRADE | IRREGULAR | 29.94791361076441 | [54.74, 16.23, 29.95] | [17.83, 5.83, 9.84] | 3.0447055090577675 | 3 | STABLE_3_OF_3 | [4, 4, 4] | [6, 3, 7] | [3, 6, 4] | [3, 7, 3] | 1.0 | STABLE_OR_MIXED | False | 29.94791361076441 | 20.270923413302977 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 15 | 35.042419048053254 | MEDIUM |
| WYFI | 57.321 | CANDIDATE | NO_TRADE | STABLE_RANGE | 16.220475988620485 | [13.25, 16.22, 72.15] | [24.68, 13.28, 22.69] | 0.7148008545355105 | 3 | STABLE_3_OF_3 | [2, 8, 7] | [24, 4, 4] | [3, 8, 3] | [23, 5, 3] | 1.175 | STABLE_OR_MIXED | False | 72.15383969820464 | 19.644739812417242 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 16.0 | 35.01805181550155 | MEDIUM |
| RMBS | 57.265 | CANDIDATE | NO_TRADE | IRREGULAR | 5.5655752924003155 | [14.06, 22.27, 5.57] | [6.28, 4.96, 22.5] | 2.2386496567033323 | 3 | STABLE_3_OF_3 | [8, 7, 4] | [5, 4, 6] | [2, 7, 4] | [6, 3, 11] | 1.0333333333333332 | STABLE_OR_MIXED | False | 5.5655752924003155 | 13.93247248220696 | FADING | NO_TRADE | MIXED | FALLING | 27 | 25.841306678660914 | MEDIUM |
| LEN | 57.095 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.582510426823253 | [3.2, 8.58, 3.8] | [4.25, 23.79, 7.09] | 0.5362684983338827 | 1 | UNSTABLE | [3, 12, 9] | [12, 17, 2] | [3, 9, 12] | [11, 7, 14] | 0.7840909090909092 | DISSIPATING | False | 3.7997923709053305 | 8.1893499548494 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 31 | 12.792253413911897 | MEDIUM |
| GLSI | 56.792 | CANDIDATE | NO_TRADE | STABLE_RANGE | 25.46973437880462 | [12.76, 49.56, 25.47] | [17.37, 13.88, 22.74] | 1.4662044504184901 | 3 | STABLE_3_OF_3 | [7, 7, 9] | [10, 7, 6] | [10, 7, 7] | [11, 6, 4] | 1.0833333333333335 | STABLE_OR_MIXED | False | 25.46973437880462 | 18.127021294969513 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 21 | 28.03240100746764 | LOW |
| DNA | 56.530 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.389121728478148 | [3.89, 13.39, 5.57] | [37.18, 18.27, 24.2] | 0.23025482697169786 | 2 | WATCH_2_OF_3 | [10, 7, 3] | [13, 5, 3] | [11, 3, 7] | [10, 7, 3] | 1.2 | DISSIPATING | False | 5.571426664079948 | 15.998595678730355 | WATCH | NO_TRADE | FALLING | RISING | 20.0 | 27.309778744323232 | MEDIUM |
| ASAN | 56.409 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.151926162682571 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [13, 11, 14] | [16, 9, 5] | 1.0555555555555556 | DISSIPATING | False | 13.151926162682571 | 14.742422263766343 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 33 | 26.84147887311239 | MEDIUM |
| MNDY | 56.000 | CANDIDATE | NO_TRADE | IRREGULAR | 10.23604953234214 | [18.25, 4.8, 10.24] | [18.49, 16.98, 11.35] | 0.6029836075858681 | 2 | WATCH_2_OF_3 | [5, 17, 7] | [9, 19, 4] | [3, 17, 7] | [16, 14, 10] | 0.6388888888888888 | DISSIPATING | False | 10.23604953234214 | 13.615596319457197 | WATCH | NO_TRADE | MIXED | FALLING | 30 | 27.631429166329703 | MEDIUM |
| GPI | 55.782 | CANDIDATE | NO_TRADE | INSUFFICIENT | 6.008802639775701 | [21.33, 3.41, 4.66] | [2.97, 6.76, 6.42] | 0.7259394399547014 | 1 | UNSTABLE | [11, 5, 11] | [11, 7, 13] | [12, 12, 9] | [8, 10, 5] | 1.25 | STABLE_OR_MIXED | False | 4.656925020317626 | 9.563389660946802 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | MIXED | 43 | 20.26410020417748 | MEDIUM |
| GWRE | 55.449 | CANDIDATE | NO_TRADE | IRREGULAR | 15.05881914126328 | [12.31, 6.59, 14.5] | [9.22, 5.96, 23.33] | 1.3353634641871754 | 3 | STABLE_3_OF_3 | [5, 9, 19] | [6, 7, 16] | [9, 16, 14] | [6, 7, 13] | 1.6428571428571428 | DISSIPATING | False | 14.503820978152127 | 13.99844342850192 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 33.5 | 29.445959693010337 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 1 of 80 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| TRGP | 54.404 | 12.373857926421717 | [11.48, 12.37, 13.47] | [3.19, 2.61, 8.41] | 3.879984689769178 | 3 | [13, 10, 16] | [8, 12, 17] | [11, 16, 11] | [12, 15, 10] | 1.0 | 7.699873812121747 |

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
    "observations": 518,
    "positive_net_pct": 36.67953667953668,
    "average_net_pct": -1.6503340765210583,
    "average_positive_pct": 4.366950716177677,
    "average_nonpositive_pct": -5.1359563649745965,
    "benchmark_pairs": 518,
    "average_excess_pct": -0.43054851908928865,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 2955,
    "positive_net_pct": 43.48561759729272,
    "average_net_pct": -0.8751249998250115,
    "average_positive_pct": 6.498723695483442,
    "average_nonpositive_pct": -6.54901456477793,
    "benchmark_pairs": 2955,
    "average_excess_pct": 0.40085407816840896,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 343,
    "positive_net_pct": 43.731778425655975,
    "average_net_pct": -1.587347084915991,
    "average_positive_pct": 5.407303085036721,
    "average_nonpositive_pct": -7.023603693687532,
    "benchmark_pairs": 343,
    "average_excess_pct": -0.40501170392369745,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 452,
    "positive_net_pct": 43.80530973451327,
    "average_net_pct": -2.09353113030573,
    "average_positive_pct": 5.5667765262373,
    "average_nonpositive_pct": -8.064952059421946,
    "benchmark_pairs": 452,
    "average_excess_pct": -0.1983300899055049,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 2568,
    "positive_net_pct": 42.13395638629284,
    "average_net_pct": -1.5034857334226974,
    "average_positive_pct": 9.17752566283419,
    "average_nonpositive_pct": -9.280642079822412,
    "benchmark_pairs": 2568,
    "average_excess_pct": 0.6780784748646604,
    "worst_adverse_excursion_pct": -90.10638271901553
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 307,
    "positive_net_pct": 50.4885993485342,
    "average_net_pct": -0.8757836073173659,
    "average_positive_pct": 7.290201822446088,
    "average_nonpositive_pct": -9.202939802141946,
    "benchmark_pairs": 307,
    "average_excess_pct": 0.9338513134442511,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 306,
    "positive_net_pct": 42.810457516339866,
    "average_net_pct": -5.016163045441533,
    "average_positive_pct": 6.373303099518721,
    "average_nonpositive_pct": -13.541991988240337,
    "benchmark_pairs": 306,
    "average_excess_pct": -0.5132218467240519,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 1860,
    "positive_net_pct": 36.075268817204304,
    "average_net_pct": -4.347204335426011,
    "average_positive_pct": 13.382978435670186,
    "average_nonpositive_pct": -14.35305180338694,
    "benchmark_pairs": 1860,
    "average_excess_pct": 0.12011647336234127,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 208,
    "positive_net_pct": 39.90384615384615,
    "average_net_pct": -3.7890456733908513,
    "average_positive_pct": 11.176632857277403,
    "average_nonpositive_pct": -13.726256217754571,
    "benchmark_pairs": 208,
    "average_excess_pct": 0.5929160210584214,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 175,
    "positive_net_pct": 45.142857142857146,
    "average_net_pct": -7.372260951228485,
    "average_positive_pct": 6.851573214618437,
    "average_nonpositive_pct": -19.077291150206676,
    "benchmark_pairs": 175,
    "average_excess_pct": -1.3880461534135935,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1094,
    "positive_net_pct": 37.6599634369287,
    "average_net_pct": -4.397088546172208,
    "average_positive_pct": 15.926874871327547,
    "average_nonpositive_pct": -16.674908088708694,
    "benchmark_pairs": 1094,
    "average_excess_pct": 1.6717935101153507,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 133,
    "positive_net_pct": 42.857142857142854,
    "average_net_pct": -6.884301373579437,
    "average_positive_pct": 10.766782343046463,
    "average_nonpositive_pct": -20.12261416104887,
    "benchmark_pairs": 133,
    "average_excess_pct": -0.6957982796243792,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
- NXTC: ValueError: EMPTY_PROVIDER_RESPONSE
- BLFS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- YFOR: ValueError: EMPTY_PROVIDER_RESPONSE
- HZO: ValueError: EMPTY_PROVIDER_RESPONSE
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
- ALDF: ValueError: EMPTY_PROVIDER_RESPONSE
- MGPI: ValueError: EMPTY_PROVIDER_RESPONSE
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
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- CRMT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PBK: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SCNI: ValueError: EMPTY_PROVIDER_RESPONSE
- SNTI: ValueError: EMPTY_PROVIDER_RESPONSE
- SOS: ValueError: EMPTY_PROVIDER_RESPONSE
