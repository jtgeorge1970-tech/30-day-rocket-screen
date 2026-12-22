# OFTS daily research

Market session: 2026-12-21
Selected: 218; refreshed: 122; refresh errors: 110
Qualified prediction cohorts saved: 45; current coverage: 122/218
Outcome counts: {'CORPORATE_ACTION_REVIEW': 144, 'INELIGIBLE_DATA': 7860, 'MATURE': 16113, 'MISSING_SESSIONS': 64, 'PENDING': 10409}
Cycle fingerprints saved: 94/218
Signal states: BUY=4, SELL=0, NO_TRADE=214
Cycle ledger: pending entries=0; open positions=32; closed trades=70; SPY pairs=70
Cycle-speed report card: READY; closed forward trades=70; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 13.502372438064564-64.49601560397366; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 6, '40_TO_49_999': 33, '50_TO_59_999': 47, '60_TO_69_999': 8, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=3; viability NO_TRADE=90
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=59; REVIEW=35; INSUFFICIENT=48
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| ASAN | 64.496 | CANDIDATE | NO_TRADE | IRREGULAR | 24.226808980432878 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [11, 14, 17] | [9, 5, 13] | 1.1111111111111112 | DISSIPATING | False | 13.151926162682571 | 15.015023006657135 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33 | 24.467612574741906 | HIGH |
| VTOL | 63.215 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.942311464133649 | [11.01, 12.02, 13.94] | [3.8, 3.58, 3.33] | 3.357477317093964 | 3 | STABLE_3_OF_3 | [12, 9, 19] | [8, 16, 14] | [15, 11, 17] | [12, 15, 6] | 1.0535714285714286 | STABLE_OR_MIXED | True | 13.942311464133649 | 9.514643694349486 | REVIEW | REVIEW | MIXED | FALLING | 71 | 17.266063544672804 | HIGH |
| TRNS | 62.090 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.14238472761752 | [25.28, 9.15, 20.02] | [5.38, 7.42, 9.97] | 2.6986292949909716 | 3 | STABLE_3_OF_3 | [4, 3, 15] | [9, 12, 6] | [4, 11, 16] | [14, 4, 6] | 1.1388888888888888 | STABLE_OR_MIXED | False | 20.017210246316928 | 8.997745824402063 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 33 | 18.635039410029545 | MEDIUM |
| TLN | 61.897 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 5.436387020548905 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [2, 9, 2] | [6, 3, 11] | 0.6666666666666666 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.412020002754334 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 20 | 20.35840112770681 | MEDIUM |
| GAP | 60.816 | CANDIDATE | NO_TRADE | IRREGULAR | 17.73648947978034 | [3.49, 26.02, 3.18] | [3.84, 5.48, 8.0] | 0.6367079675774443 | 1 | UNSTABLE | [3, 13, 15] | [9, 8, 4] | [3, 9, 17] | [8, 9, 5] | 1.375 | DISSIPATING | False | 3.1827559230128255 | 9.388704934593841 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | MIXED | 31.5 | 18.69582692892934 | LOW |
| GLXY | 60.411 | CANDIDATE | NO_TRADE | DOWNTREND | 18.53568125181465 | [9.78, 8.99, 23.78] | [15.35, 23.04, 11.85] | 0.6372411585675571 | 3 | STABLE_3_OF_3 | [5, 6, 7] | [4, 6, 8] | [2, 9, 5] | [6, 3, 11] | 0.9166666666666667 | DISSIPATING | False | 23.777021179273095 | 14.986781903743013 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 27.5 | 32.00628895502275 | MEDIUM |
| SPRY | 60.177 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.171595629688834 | [10.09, 10.29, 9.17] | [9.92, 49.06, 34.44] | 0.2929071802042234 | 3 | STABLE_3_OF_3 | [4, 3, 3] | [10, 14, 12] | [4, 2, 4] | [16, 12, 6] | 0.29166666666666663 | DISSIPATING | False | 9.171595629688834 | 13.128474166450335 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 58 | 42.07451010578461 | HIGH |
| CVCO | 59.961 | CANDIDATE | NO_TRADE | STABLE_RANGE | 6.1743816008565595 | [27.69, 5.23, 12.63] | [7.99, 5.79, 7.14] | 1.768893118182734 | 3 | STABLE_3_OF_3 | [9, 3, 13] | [8, 9, 5] | [5, 9, 7] | [9, 15, 3] | 0.9513888888888888 | STABLE_OR_MIXED | False | 12.625307557253862 | 8.853348276099315 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 32.5 | 15.85504131105604 | MEDIUM |
| HELE | 59.887 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.49477522692963 | [32.23, 9.49, 8.87] | [10.02, 16.63, 5.84] | 0.9473595462643892 | 3 | STABLE_3_OF_3 | [8, 12, 14] | [4, 16, 10] | [5, 15, 17] | [6, 12, 13] | 1.225 | STABLE_OR_MIXED | False | 8.867462174676577 | 9.85275504957769 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 17 | 14.154515669809687 | MEDIUM |
| WRBY | 59.085 | CANDIDATE | NO_TRADE | INSUFFICIENT | 7.787067722877428 | [8.87, 7.79, 6.56] | [6.29, 11.01, 41.9] | 0.7071991572847357 | 3 | STABLE_3_OF_3 | [7, 14, 2] | [9, 8, 11] | [9, 8, 8] | [8, 6, 13] | 0.8888888888888888 | STABLE_OR_MIXED | False | 6.556626960990131 | 12.49933214644775 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 29.0 | 26.164478698982762 | MEDIUM |
| RMBS | 58.773 | CANDIDATE | NO_TRADE | IRREGULAR | 5.5655752924003155 | [14.06, 22.27, 5.57] | [6.28, 4.96, 22.5] | 2.2386496567033323 | 3 | STABLE_3_OF_3 | [8, 7, 4] | [5, 4, 6] | [2, 7, 4] | [6, 3, 11] | 1.0333333333333332 | STABLE_OR_MIXED | False | 5.5655752924003155 | 14.201393905848551 | FADING | NO_TRADE | MIXED | FALLING | 27 | 24.009523490473924 | MEDIUM |
| SGML | 57.815 | CANDIDATE | BUY | DOWNTREND | 16.963229577794937 | [14.36, 19.1, 8.08] | [12.97, 7.87, 11.21] | 1.2807131560848177 | 3 | STABLE_3_OF_3 | [10, 6, 5] | [8, 6, 3] | [2, 9, 5] | [7, 3, 11] | 0.8571428571428572 | STABLE_OR_MIXED | False | 8.076924346607782 | 15.127681889600842 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24 | 26.29020632417295 | MEDIUM |
| YARW | 57.355 | CANDIDATE | NO_TRADE | DOWNTREND | 9.393064858397281 | [6.19, 9.39, 10.69] | [47.75, 9.48, 3.83] | 0.9910006662658913 | 3 | STABLE_3_OF_3 | [2, 4, 3] | [10, 3, 3] | [2, 3, 3] | [11, 6, 3] | 0.75 | STABLE_OR_MIXED | False | 10.691821719821949 | 13.872019151699627 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 36.5 | 45.79439252336449 | MEDIUM |
| WYFI | 57.193 | CANDIDATE | NO_TRADE | STABLE_RANGE | 29.97601863621373 | [16.22, 72.15, 29.98] | [13.28, 22.69, 13.25] | 2.2567320547748015 | 3 | STABLE_3_OF_3 | [8, 7, 11] | [4, 4, 2] | [8, 3, 10] | [5, 3, 3] | 2.333333333333333 | DISSIPATING | False | 29.97601863621373 | 19.53546100321846 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 16 | 34.65308544466677 | MEDIUM |
| OXY | 56.956 | CANDIDATE | BUY | STABLE_RANGE | 10.297871041805184 | [16.8, 5.36, 6.41] | [14.33, 8.75, 3.09] | 0.7331156137412365 | 3 | STABLE_3_OF_3 | [21, 15, 12] | [14, 17, 7] | [29, 10, 15] | [14, 19, 5] | 1.0714285714285714 | STABLE_OR_MIXED | True | 6.413664173022515 | 8.599083859891334 | REVIEW | REVIEW | MIXED | FALLING | 24 | 12.528874974405507 | MEDIUM |
| ASTL | 56.412 | CANDIDATE | NO_TRADE | STABLE_RANGE | 21.577722521705223 | [11.53, 16.43, 21.58] | [3.82, 8.27, 23.82] | 1.986445941101022 | 3 | STABLE_3_OF_3 | [3, 4, 15] | [4, 5, 18] | [4, 11, 16] | [5, 11, 10] | 0.9500000000000001 | STABLE_OR_MIXED | False | 21.577722521705223 | 11.568153689283255 | CYCLE_TIMING | NO_TRADE | MIXED | RISING | 23.0 | 21.379313916853746 | MEDIUM |
| CDLR | 55.936 | CANDIDATE | NO_TRADE | INSUFFICIENT | 15.768461592053562 | [5.32, 8.51, 15.77] | [3.55, 35.02, 6.39] | 1.3326170671692583 | 3 | STABLE_3_OF_3 | [3, 14, 11] | [9, 20, 6] | [3, 10, 13] | [12, 9, 17] | 1.027777777777778 | STABLE_OR_MIXED | False | 15.768461592053562 | 11.121693412696052 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 29.0 | 15.723833259163388 | MEDIUM |
| CD | 55.844 | CANDIDATE | NO_TRADE | STABLE_RANGE | 29.94791361076441 | [16.23, 29.95, 48.31] | [5.83, 9.84, 54.74] | 3.0447055090577675 | 3 | STABLE_3_OF_3 | [4, 4, 7] | [3, 7, 4] | [3, 6, 4] | [3, 7, 3] | 1.1666666666666665 | STABLE_OR_MIXED | False | 48.31461501895093 | 20.51932409094412 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 14.5 | 35.0848368188641 | MEDIUM |
| SM | 55.606 | CANDIDATE | NO_TRADE | DECAYING | 8.549931667473466 | [12.61, 9.21, 8.55] | [13.31, 3.48, 21.96] | 0.6922697313169102 | 3 | STABLE_3_OF_3 | [9, 12, 4] | [8, 7, 26] | [10, 7, 8] | [11, 5, 29] | 0.9261363636363636 | DISSIPATING | False | 8.549931667473466 | 12.533133050670427 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 19 | 15.00646920724381 | MEDIUM |
| NYT | 55.525 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.450555435840278 | [13.38, 12.58, 8.81] | [7.98, 8.77, 3.68] | 1.576841532999036 | 3 | STABLE_3_OF_3 | [20, 16, 15] | [19, 15, 8] | [27, 12, 15] | [23, 9, 4] | 1.3666666666666667 | STABLE_OR_MIXED | True | 8.811470535651168 | 7.225899320005311 | REVIEW | REVIEW | MIXED | RISING | 35 | 11.819317811288748 | MEDIUM |
| EVH | 55.341 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.842485780522672 | [9.91, 13.7, 14.17] | [22.98, 9.15, 12.94] | 1.0588387967148234 | 3 | STABLE_3_OF_3 | [5, 7, 12] | [6, 5, 9] | [10, 2, 15] | [7, 8, 5] | 1.2976190476190477 | STABLE_OR_MIXED | False | 14.168936515435227 | 12.870845733186684 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 40 | 29.11010256733149 | LOW |
| ALGM | 55.160 | CANDIDATE | NO_TRADE | STABLE_RANGE | 17.098599414057038 | [19.81, 14.63, 25.21] | [9.14, 12.36, 10.25] | 1.9326020892512255 | 3 | STABLE_3_OF_3 | [6, 8, 7] | [13, 5, 4] | [11, 2, 14] | [5, 5, 4] | 1.8 | DISSIPATING | False | 25.21447356785398 | 14.908894394330602 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 29 | 28.609604782076545 | LOW |
| GLSI | 55.075 | CANDIDATE | NO_TRADE | STABLE_RANGE | 25.46973437880462 | [49.56, 25.47, 9.46] | [13.88, 22.74, 12.76] | 1.8345778764764504 | 3 | STABLE_3_OF_3 | [7, 9, 10] | [7, 6, 7] | [7, 7, 13] | [6, 4, 10] | 1.2261904761904763 | STABLE_OR_MIXED | False | 9.460275849576938 | 17.689622656240473 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 21.5 | 28.485855851155463 | LOW |
| LEN | 54.996 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.582510426823253 | [3.2, 8.58, 3.8] | [4.25, 23.79, 7.09] | 0.5362684983338827 | 1 | UNSTABLE | [3, 12, 9] | [12, 17, 2] | [3, 9, 12] | [11, 7, 14] | 0.7840909090909092 | DISSIPATING | False | 3.7997923709053305 | 7.9864335922466285 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 32.0 | 12.389701607936932 | MEDIUM |
| RITM | 54.985 | CANDIDATE | NO_TRADE | DOWNTREND | 7.168457739978695 | [12.56, 11.8, 2.95] | [4.43, 3.1, 4.31] | 2.7372346952507405 | 2 | UNSTABLE | [14, 16, 11] | [11, 23, 17] | [24, 11, 6] | [30, 18, 3] | 0.7173202614379085 | STABLE_OR_MIXED | False | 2.9520266634666337 | 7.588114836590182 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | FALLING | 62 | 15.426681749574751 | LOW |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 3 of 81 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| VTOL | 63.215 | 13.942311464133649 | [11.01, 12.02, 13.94] | [3.8, 3.58, 3.33] | 3.357477317093964 | 3 | [12, 9, 19] | [8, 16, 14] | [15, 11, 17] | [12, 15, 6] | 1.0535714285714286 | 9.514643694349486 |
| OXY | 56.956 | 10.297871041805184 | [16.8, 5.36, 6.41] | [14.33, 8.75, 3.09] | 0.7331156137412365 | 3 | [21, 15, 12] | [14, 17, 7] | [29, 10, 15] | [14, 19, 5] | 1.0714285714285714 | 8.599083859891334 |
| NYT | 55.525 | 7.450555435840278 | [13.38, 12.58, 8.81] | [7.98, 8.77, 3.68] | 1.576841532999036 | 3 | [20, 16, 15] | [19, 15, 8] | [27, 12, 15] | [23, 9, 4] | 1.3666666666666667 | 7.225899320005311 |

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
    "observations": 518,
    "positive_net_pct": 42.857142857142854,
    "average_net_pct": -2.353689470232459,
    "average_positive_pct": 5.238669022895587,
    "average_nonpositive_pct": -8.047958340078484,
    "benchmark_pairs": 518,
    "average_excess_pct": -0.3628414999709218,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 2945,
    "positive_net_pct": 39.592529711375214,
    "average_net_pct": -1.9005158480421136,
    "average_positive_pct": 9.148551660475663,
    "average_nonpositive_pct": -9.14234424316958,
    "benchmark_pairs": 2945,
    "average_excess_pct": 0.3406737502778759,
    "worst_adverse_excursion_pct": -90.10638271901553
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 343,
    "positive_net_pct": 46.93877551020408,
    "average_net_pct": -1.4843577075664804,
    "average_positive_pct": 7.232207045125573,
    "average_nonpositive_pct": -9.195164988794076,
    "benchmark_pairs": 343,
    "average_excess_pct": 0.3720729933514263,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 376,
    "positive_net_pct": 44.9468085106383,
    "average_net_pct": -3.8918450995473894,
    "average_positive_pct": 7.26260283890345,
    "average_nonpositive_pct": -12.99861660485265,
    "benchmark_pairs": 376,
    "average_excess_pct": 0.23570290505018693,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 2206,
    "positive_net_pct": 36.26473254759746,
    "average_net_pct": -3.9981352546488904,
    "average_positive_pct": 13.025514293950707,
    "average_nonpositive_pct": -13.684422337778111,
    "benchmark_pairs": 2206,
    "average_excess_pct": 0.1664372992222163,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 259,
    "positive_net_pct": 41.31274131274131,
    "average_net_pct": -3.1944586857170143,
    "average_positive_pct": 11.5499394397299,
    "average_nonpositive_pct": -13.573738945077668,
    "benchmark_pairs": 259,
    "average_excess_pct": 0.9002480563854656,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 226,
    "positive_net_pct": 43.36283185840708,
    "average_net_pct": -6.9946798868721,
    "average_positive_pct": 7.161814742393812,
    "average_nonpositive_pct": -17.83324608740382,
    "benchmark_pairs": 226,
    "average_excess_pct": -1.2074582535619645,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1483,
    "positive_net_pct": 34.9291975724882,
    "average_net_pct": -5.5081444219231015,
    "average_positive_pct": 15.2430383378139,
    "average_nonpositive_pct": -16.647121281553947,
    "benchmark_pairs": 1483,
    "average_excess_pct": 0.35764603174101134,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 166,
    "positive_net_pct": 40.36144578313253,
    "average_net_pct": -5.267055418428346,
    "average_positive_pct": 13.358788661995561,
    "average_nonpositive_pct": -17.87242464457383,
    "benchmark_pairs": 166,
    "average_excess_pct": 0.6360001060034834,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
- NXTC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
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
- MGPI: ValueError: EMPTY_PROVIDER_RESPONSE
- ITGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- VSME: ValueError: EMPTY_PROVIDER_RESPONSE
- IBO: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KAZR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KNRX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LXFR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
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
- IRDM: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SST: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- AAC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- AYTU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BDL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BFS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BIII: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- CET: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- MFAN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MKTX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RDIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SAC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SITC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- TRIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- WHG: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
