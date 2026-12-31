# OFTS daily research

Market session: 2026-12-30
Selected: 237; refreshed: 124; refresh errors: 120
Qualified prediction cohorts saved: 45; current coverage: 124/237
Outcome counts: {'CORPORATE_ACTION_REVIEW': 170, 'INELIGIBLE_DATA': 7860, 'MATURE': 18006, 'MISSING_SESSIONS': 81, 'PENDING': 8473}
Cycle fingerprints saved: 102/237
Signal states: BUY=0, SELL=0, NO_TRADE=237
Cycle ledger: pending entries=0; open positions=32; closed trades=70; SPY pairs=70
Cycle-speed report card: READY; closed forward trades=70; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 11.454105412888438-62.95390173730855; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 10, '40_TO_49_999': 40, '50_TO_59_999': 47, '60_TO_69_999': 5, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=2; viability NO_TRADE=97
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=58; REVIEW=44; INSUFFICIENT=43
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| AP | 62.954 | CANDIDATE | NO_TRADE | DOWNTREND | 25.25597244629907 | [12.03, 25.26, 35.91] | [13.19, 30.22, 7.38] | 1.9154524875610606 | 3 | STABLE_3_OF_3 | [3, 7, 14] | [11, 11, 4] | [4, 2, 14] | [12, 9, 6] | 0.5404040404040404 | STABLE_OR_MIXED | False | 35.906641622300974 | 14.57330031705057 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 32 | 27.80198816203896 | MEDIUM |
| TLN | 61.508 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 5.436387020548905 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [2, 9, 2] | [6, 3, 11] | 0.6666666666666666 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.398870009019252 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 19 | 19.99004324102385 | MEDIUM |
| ALKT | 61.458 | CANDIDATE | NO_TRADE | DECAYING | 6.0796676718966935 | [14.68, 11.27, 5.34] | [7.18, 3.04, 16.75] | 1.569718950217338 | 3 | STABLE_3_OF_3 | [11, 13, 11] | [19, 5, 6] | [15, 13, 4] | [11, 2, 10] | 1.5666666666666667 | DISSIPATING | False | 5.344527493117024 | 10.73754230852547 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 27.0 | 18.39246839011701 | MEDIUM |
| ASPN | 61.090 | CANDIDATE | NO_TRADE | DOWNTREND | 23.64620851624285 | [12.06, 24.22, 16.78] | [6.18, 7.5, 24.44] | 2.2379849969041716 | 3 | STABLE_3_OF_3 | [2, 14, 13] | [5, 6, 2] | [2, 10, 14] | [6, 7, 2] | 2.1333333333333333 | DISSIPATING | False | 16.78487080249438 | 14.824336979037467 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 20.0 | 23.64620851624285 | MEDIUM |
| ESNT | 59.868 | CANDIDATE | NO_TRADE | INSUFFICIENT | 4.004832680236237 | [3.71, 3.73, 2.96] | [9.81, 6.74, 8.31] | 0.4459791677791262 | 0 | UNSTABLE | [3, 12, 6] | [24, 8, 11] | [9, 9, 8] | [8, 7, 12] | 0.8352272727272727 | DISSIPATING | False | 2.9596993932097027 | 6.778287789333365 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 53 | 12.430741413416257 | HIGH |
| GLXY | 59.388 | CANDIDATE | NO_TRADE | DOWNTREND | 12.040444906594704 | [8.99, 23.78, 11.81] | [23.04, 11.85, 9.78] | 0.9961111805665209 | 3 | STABLE_3_OF_3 | [6, 7, 4] | [6, 8, 5] | [9, 5, 5] | [3, 11, 2] | 1.3333333333333335 | STABLE_OR_MIXED | False | 11.807734069751952 | 14.983032201744907 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 27.5 | 32.00628895502275 | MEDIUM |
| SFM | 59.248 | CANDIDATE | NO_TRADE | DECAYING | 6.826705571046309 | [6.55, 9.87, 4.05] | [7.16, 15.06, 3.64] | 0.9147255298777819 | 2 | UNSTABLE | [7, 8, 7] | [5, 7, 2] | [6, 7, 12] | [8, 3, 5] | 1.4 | STABLE_OR_MIXED | False | 4.045890316397194 | 8.758299497124769 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | FALLING | 20 | 12.574531035537184 | MEDIUM |
| WYFI | 58.870 | CANDIDATE | NO_TRADE | STABLE_RANGE | 29.97601863621373 | [16.22, 72.15, 29.98] | [13.28, 22.69, 13.25] | 2.2567320547748015 | 3 | STABLE_3_OF_3 | [8, 7, 11] | [4, 4, 2] | [8, 3, 10] | [5, 3, 3] | 2.333333333333333 | DISSIPATING | False | 29.97601863621373 | 19.741354854565902 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 15.5 | 34.28811907383199 | MEDIUM |
| YARW | 58.694 | CANDIDATE | NO_TRADE | DOWNTREND | 10.159649097673896 | [9.39, 10.69, 8.33] | [9.48, 3.83, 6.19] | 1.5177233984129148 | 3 | STABLE_3_OF_3 | [4, 3, 4] | [3, 3, 2] | [3, 4, 4] | [3, 2, 3] | 1.3333333333333333 | STABLE_OR_MIXED | False | 8.333328959826991 | 13.978155540628023 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 36.5 | 44.85373798163754 | MEDIUM |
| DNLI | 58.519 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.699239362043819 | [3.09, 28.33, 7.7] | [2.63, 7.5, 13.85] | 1.0271487970524855 | 2 | WATCH_2_OF_3 | [3, 17, 8] | [4, 3, 11] | [9, 8, 14] | [4, 2, 5] | 2.125 | DISSIPATING | False | 7.699239362043819 | 9.200003355906947 | WATCH | NO_TRADE | MIXED | MIXED | 17 | 15.371976090483379 | LOW |
| TRNS | 58.098 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.47302341043913 | [9.15, 20.02, 7.13] | [7.42, 9.97, 25.28] | 0.9172141874893422 | 3 | STABLE_3_OF_3 | [3, 15, 13] | [12, 6, 4] | [4, 11, 16] | [14, 4, 6] | 2.0 | DISSIPATING | False | 7.128003956015827 | 9.041245606856961 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 28.0 | 15.751826154054527 | MEDIUM |
| WRBY | 57.436 | CANDIDATE | NO_TRADE | INSUFFICIENT | 6.556626960990131 | [7.79, 6.56, 3.69] | [11.01, 41.9, 8.87] | 0.595454056193725 | 2 | UNSTABLE | [14, 2, 8] | [8, 11, 7] | [8, 8, 8] | [6, 13, 9] | 0.9444444444444444 | DISSIPATING | False | 3.6898320778491867 | 12.386477957660057 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | INSUFFICIENT | 29.0 | 26.164478698982762 | MEDIUM |
| DNA | 57.431 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.499347239312876 | [5.57, 23.06, 8.94] | [24.2, 3.89, 13.39] | 0.6676611477427021 | 3 | STABLE_3_OF_3 | [3, 9, 5] | [3, 10, 7] | [7, 6, 6] | [3, 11, 3] | 1.3571428571428572 | DISSIPATING | False | 8.939396380502473 | 16.198618089387942 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 20 | 27.279563867987545 | MEDIUM |
| ASAN | 57.425 | CANDIDATE | NO_TRADE | IRREGULAR | 13.151926162682571 | [5.24, 13.15, 5.23] | [4.3, 26.61, 21.91] | 0.23938436435494395 | 3 | STABLE_3_OF_3 | [8, 16, 14] | [4, 16, 6] | [11, 14, 17] | [9, 5, 13] | 1.9444444444444446 | DISSIPATING | True | 5.234154622916409 | 14.721708606479064 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 33 | 22.30797789781989 | MEDIUM |
| SGML | 56.989 | CANDIDATE | NO_TRADE | DOWNTREND | 16.963229577794937 | [19.1, 8.08, 20.57] | [7.87, 11.21, 14.36] | 1.7026797436127938 | 3 | STABLE_3_OF_3 | [6, 5, 10] | [6, 3, 10] | [2, 9, 5] | [7, 3, 11] | 0.8571428571428572 | STABLE_OR_MIXED | False | 20.571422576904297 | 15.233362105170508 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24 | 26.29020632417295 | MEDIUM |
| PPLI | 56.589 | CANDIDATE | NO_TRADE | INSUFFICIENT | 6.7902715572195405 | [23.41, 6.79, 3.72] | [3.89, 16.78, 2.97] | 1.7445381434438962 | 2 | UNSTABLE | [14, 10, 18] | [13, 12, 16] | [9, 15, 16] | [15, 9, 17] | 1.0384615384615383 | STABLE_OR_MIXED | True | 3.722342604154627 | 8.442828684984294 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | INSUFFICIENT | 38.0 | 15.549534471588311 | MEDIUM |
| IMCR | 56.511 | CANDIDATE | NO_TRADE | STABLE_RANGE | 18.43731014135703 | [5.26, 14.01, 24.16] | [15.33, 3.44, 17.18] | 0.914440291442633 | 3 | STABLE_3_OF_3 | [6, 9, 16] | [24, 7, 32] | [9, 11, 17] | [20, 30, 8] | 0.4625 | STABLE_OR_MIXED | False | 24.157520276322163 | 9.543231803916907 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 27.5 | 14.21265267773254 | MEDIUM |
| GLSI | 56.277 | CANDIDATE | NO_TRADE | STABLE_RANGE | 16.84210048018693 | [49.56, 25.47, 9.46] | [13.88, 22.74, 12.76] | 1.8345778764764504 | 3 | STABLE_3_OF_3 | [7, 9, 10] | [7, 6, 7] | [7, 13, 5] | [4, 10, 7] | 1.1428571428571428 | STABLE_OR_MIXED | False | 9.460275849576938 | 16.50823762550123 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 21.5 | 28.485855851155463 | LOW |
| GFR | 55.676 | CANDIDATE | NO_TRADE | INSUFFICIENT | 21.714285441807334 | [6.36, 4.95, 41.42] | [14.36, 2.62, 21.29] | 0.4427697303378492 | 2 | WATCH_2_OF_3 | [6, 3, 22] | [16, 2, 18] | [10, 5, 10] | [7, 12, 11] | 0.6420454545454546 | DISSIPATING | False | 41.42335717200065 | 8.870584570976368 | WATCH | NO_TRADE | INSUFFICIENT | FALLING | 16.0 | 14.64788698341325 | MEDIUM |
| NEXT | 55.298 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.331013058028265 | [24.87, 12.76, 15.33] | [4.5, 8.24, 4.16] | 3.4099898242852125 | 3 | STABLE_3_OF_3 | [10, 8, 14] | [6, 18, 8] | [11, 10, 16] | [18, 10, 5] | 1.175 | STABLE_OR_MIXED | True | 15.331013058028265 | 11.072777888667392 | REVIEW | REVIEW | MIXED | FALLING | 26 | 21.450220742245072 | LOW |
| RITM | 54.987 | CANDIDATE | NO_TRADE | DOWNTREND | 7.168457739978695 | [11.8, 2.95, 12.36] | [3.1, 4.31, 12.56] | 2.7372346952507405 | 2 | WATCH_2_OF_3 | [16, 11, 8] | [23, 17, 14] | [24, 11, 6] | [30, 18, 3] | 0.6290849673202614 | STABLE_OR_MIXED | False | 12.355206739593093 | 7.741891994751566 | WATCH | NO_TRADE | FALLING | FALLING | 62 | 15.426681749574751 | LOW |
| LEN | 54.921 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.582510426823253 | [3.2, 8.58, 3.8] | [4.25, 23.79, 7.09] | 0.5362684983338827 | 1 | UNSTABLE | [3, 12, 9] | [12, 17, 2] | [3, 9, 12] | [11, 7, 14] | 0.7840909090909092 | DISSIPATING | False | 3.7997923709053305 | 7.431086133291924 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 32.0 | 12.389701607936932 | MEDIUM |
| RMBS | 54.559 | CANDIDATE | NO_TRADE | IRREGULAR | 5.5655752924003155 | [22.27, 5.57, 25.15] | [4.96, 22.5, 14.06] | 1.5834283930455648 | 3 | STABLE_3_OF_3 | [7, 4, 7] | [4, 6, 8] | [2, 7, 4] | [6, 3, 11] | 0.9166666666666667 | STABLE_OR_MIXED | False | 25.154089186136176 | 14.537060525646389 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 27 | 24.009523490473924 | MEDIUM |
| SMP | 54.466 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.734633698810419 | [3.62, 3.73, 3.59] | [2.91, 26.84, 2.73] | 1.243712476589775 | 0 | UNSTABLE | [6, 5, 16] | [15, 27, 10] | [3, 7, 13] | [14, 18, 24] | 0.3944444444444445 | STABLE_OR_MIXED | False | 3.587557158251564 | 7.390945840523604 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 35.5 | 10.74892724482146 | MEDIUM |
| VCTR | 54.121 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 5.667756296185522 | [16.17, 3.51, 5.67] | [7.26, 8.65, 12.8] | 0.6551381787296039 | 2 | WATCH_2_OF_3 | [17, 3, 7] | [18, 4, 3] | [11, 10, 6] | [16, 12, 4] | 1.2916666666666667 | DISSIPATING | False | 5.667756296185522 | 7.916076245739762 | WATCH | NO_TRADE | RISING | RISING | 43 | 15.105416942083433 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 2 of 73 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| NEXT | 55.298 | 15.331013058028265 | [24.87, 12.76, 15.33] | [4.5, 8.24, 4.16] | 3.4099898242852125 | 3 | [10, 8, 14] | [6, 18, 8] | [11, 10, 16] | [18, 10, 5] | 1.175 | 11.072777888667392 |
| SPIR | 45.664 | 25.942856924874448 | [29.31, 23.76, 35.49] | [7.62, 7.54, 10.88] | 3.8447174855455666 | 3 | [9, 13, 14] | [26, 5, 25] | [13, 13, 14] | [25, 6, 21] | 0.5695238095238095 | 16.984288109076978 |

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
    "observations": 575,
    "positive_net_pct": 35.82608695652174,
    "average_net_pct": -1.6848910492704712,
    "average_positive_pct": 4.460852646458713,
    "average_nonpositive_pct": -5.115848234420097,
    "benchmark_pairs": 575,
    "average_excess_pct": -0.5047440500348931,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 3242,
    "positive_net_pct": 42.257865515114126,
    "average_net_pct": -0.9633101491040055,
    "average_positive_pct": 6.55515193476975,
    "average_nonpositive_pct": -6.465603447665476,
    "benchmark_pairs": 3242,
    "average_excess_pct": 0.25852886714462964,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 372,
    "positive_net_pct": 43.01075268817204,
    "average_net_pct": -1.7246040455046974,
    "average_positive_pct": 5.37539040271194,
    "average_nonpositive_pct": -7.083090421517256,
    "benchmark_pairs": 372,
    "average_excess_pct": -0.5395811535053595,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 575,
    "positive_net_pct": 42.95652173913044,
    "average_net_pct": -2.238890462560892,
    "average_positive_pct": 5.428956342040803,
    "average_nonpositive_pct": -8.013153147733497,
    "benchmark_pairs": 575,
    "average_excess_pct": -0.7464292858353868,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 3233,
    "positive_net_pct": 40.08660686668729,
    "average_net_pct": -1.8431593562461972,
    "average_positive_pct": 8.873059363695685,
    "average_nonpositive_pct": -9.013122939645646,
    "benchmark_pairs": 3233,
    "average_excess_pct": -0.07746779179605685,
    "worst_adverse_excursion_pct": -90.10638271901553
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 372,
    "positive_net_pct": 47.043010752688176,
    "average_net_pct": -1.3747715262424405,
    "average_positive_pct": 7.386007058794374,
    "average_nonpositive_pct": -9.157189051021348,
    "benchmark_pairs": 372,
    "average_excess_pct": 0.10800780878798726,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 464,
    "positive_net_pct": 45.689655172413794,
    "average_net_pct": -3.514907845587223,
    "average_positive_pct": 6.993732606259043,
    "average_nonpositive_pct": -12.355510130473744,
    "benchmark_pairs": 464,
    "average_excess_pct": -0.42368323755083914,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 2634,
    "positive_net_pct": 36.48443432042521,
    "average_net_pct": -3.8223326280501544,
    "average_positive_pct": 12.520371367753542,
    "average_nonpositive_pct": -13.209863136099981,
    "benchmark_pairs": 2634,
    "average_excess_pct": -0.5107753553004496,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 314,
    "positive_net_pct": 42.67515923566879,
    "average_net_pct": -3.0104002366272797,
    "average_positive_pct": 11.24862359270817,
    "average_nonpositive_pct": -13.625451309577006,
    "benchmark_pairs": 314,
    "average_excess_pct": 0.11278865676907272,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 316,
    "positive_net_pct": 43.9873417721519,
    "average_net_pct": -6.343210755203095,
    "average_positive_pct": 6.835789644332374,
    "average_nonpositive_pct": -16.692821238454112,
    "benchmark_pairs": 316,
    "average_excess_pct": -1.5274299427191653,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1919,
    "positive_net_pct": 33.61125586242835,
    "average_net_pct": -5.687634184832639,
    "average_positive_pct": 14.50354809029933,
    "average_nonpositive_pct": -15.91001453605721,
    "benchmark_pairs": 1919,
    "average_excess_pct": -0.6050973782963971,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 221,
    "positive_net_pct": 37.55656108597285,
    "average_net_pct": -4.583007858303316,
    "average_positive_pct": 15.106129678183455,
    "average_nonpositive_pct": -16.425025362132335,
    "benchmark_pairs": 221,
    "average_excess_pct": 0.42149420045649205,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
- NXTC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LXFR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KVUE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- IPXG: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GS.PRC: ValueError: EMPTY_PROVIDER_RESPONSE
- CCO: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ELME: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- RAMP: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WEAV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MLEC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BOWN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PCRX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MS.PRE: ValueError: EMPTY_PROVIDER_RESPONSE
- OGN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ROKU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BLFS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- HZO: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- NWE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- DV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ALL.PRH: ValueError: EMPTY_PROVIDER_RESPONSE
- ATKR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WFC.PRY: ValueError: EMPTY_PROVIDER_RESPONSE
- UUU: ValueError: EMPTY_PROVIDER_RESPONSE
- SVA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WPRT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- DYNC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BKH: ValueError: EMPTY_PROVIDER_RESPONSE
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
- ADIL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CCXI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GNTA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ALDF: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MGPI: ValueError: EMPTY_PROVIDER_RESPONSE
- ITGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- VSME: ValueError: EMPTY_PROVIDER_RESPONSE
- IBO: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KAZR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KNRX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SSTI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ARI: ValueError: EMPTY_PROVIDER_RESPONSE
- CLGN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PTLE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- UTZ: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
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
- JATT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KPTI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LAB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- TCBI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- OMEX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ALIS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PSNL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CRMT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PBK: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- FULC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- JACS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- RPID: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GWH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SLE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CCHH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- IRDM: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SST: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BOLD: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- AYTU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MKTX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BEPC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RACC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SPKL: ValueError: EMPTY_PROVIDER_RESPONSE
- ACH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LAWR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PULM: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RYET: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- HOWL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SVAQ: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- AFJK: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BDL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BFS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- KTN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RDIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SITC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- VRNS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
