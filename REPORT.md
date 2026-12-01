# OFTS daily research

Market session: 2026-11-30
Selected: 179; refreshed: 125; refresh errors: 54
Qualified prediction cohorts saved: 36; current coverage: 125/179
Outcome counts: {'CORPORATE_ACTION_REVIEW': 73, 'INELIGIBLE_DATA': 4655, 'MATURE': 9210, 'MISSING_SESSIONS': 23, 'PENDING': 12014}
Cycle fingerprints saved: 129/209
Signal states: BUY=6, SELL=1, NO_TRADE=202
Cycle ledger: pending entries=5; open positions=38; closed trades=45; SPY pairs=45
Cycle-speed report card: READY; closed forward trades=45; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 9.617016450414194-67.97558506004424; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 15, '40_TO_49_999': 56, '50_TO_59_999': 50, '60_TO_69_999': 8, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=1; viability NO_TRADE=128
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=105; REVIEW=24; INSUFFICIENT=86
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| MWH | 67.976 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.842042335413549 | [15.21, 17.93, 9.84] | [9.76, 11.38, 13.52] | 1.3365853122913098 | 3 | STABLE_3_OF_3 | [3, 9, 5] | [9, 11, 17] | [4, 11, 2] | [12, 19, 5] | 0.3939393939393939 | STABLE_OR_MIXED | False | 9.842042335413549 | 11.421858318531408 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 47.5 | 35.23344052246027 | HIGH |
| TRNS | 63.256 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.145248611633328 | [9.97, 25.28, 9.15] | [13.37, 5.38, 7.42] | 1.3442016749303707 | 3 | STABLE_3_OF_3 | [6, 4, 3] | [17, 9, 12] | [6, 4, 11] | [9, 14, 4] | 0.5 | STABLE_OR_MIXED | False | 9.145248611633328 | 8.703646615928049 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 34 | 17.870775968554845 | MEDIUM |
| GAP | 62.463 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.557896664268096 | [5.48, 8.0, 3.49] | [16.71, 5.69, 3.84] | 0.9643884665975666 | 2 | UNSTABLE | [8, 4, 3] | [21, 5, 9] | [5, 3, 9] | [12, 8, 9] | 0.5 | STABLE_OR_MIXED | False | 3.491620186142308 | 9.514671418958427 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | MIXED | 33.5 | 18.83983656332584 | HIGH |
| ASAN | 61.952 | CANDIDATE | NO_TRADE | IRREGULAR | 13.151926162682571 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [13, 11, 14] | [16, 9, 5] | 1.0555555555555556 | DISSIPATING | False | 13.151926162682571 | 14.895993054654037 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33 | 26.84147887311239 | MEDIUM |
| WRBY | 60.879 | CANDIDATE | NO_TRADE | IRREGULAR | 14.200592976461513 | [11.01, 41.9, 8.87] | [18.71, 12.65, 6.29] | 0.8703031911300206 | 3 | STABLE_3_OF_3 | [8, 11, 7] | [9, 3, 9] | [6, 13, 9] | [10, 6, 8] | 1.0069444444444444 | STABLE_OR_MIXED | False | 8.873453820565746 | 13.52327415134402 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 33.0 | 27.599794092840966 | HIGH |
| CLSK | 60.692 | CANDIDATE | NO_TRADE | IRREGULAR | 13.087941938589797 | [21.65, 5.18, 13.09] | [4.17, 10.42, 13.99] | 1.2554730345319052 | 3 | STABLE_3_OF_3 | [4, 2, 8] | [21, 5, 4] | [3, 3, 8] | [23, 6, 5] | 0.65 | STABLE_OR_MIXED | False | 13.087941938589797 | 12.459459516703387 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 27 | 29.073334378324457 | MEDIUM |
| CLFD | 60.202 | CANDIDATE | NO_TRADE | IRREGULAR | 8.506555191788268 | [20.95, 9.22, 4.02] | [10.79, 11.65, 3.83] | 0.8545877766856684 | 2 | UNSTABLE | [8, 10, 4] | [7, 13, 6] | [11, 7, 3] | [11, 13, 4] | 0.8896103896103895 | STABLE_OR_MIXED | False | 4.019572156577245 | 11.582608942268811 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 60.5 | 21.125000715255737 | HIGH |
| YARW | 59.675 | CANDIDATE | NO_TRADE | DOWNTREND | 34.284257921351355 | [10.38, 4.41, 44.34] | [4.8, 6.09, 7.53] | 1.7048948678909543 | 2 | WATCH_2_OF_3 | [3, 5, 12] | [10, 5, 5] | [5, 9, 11] | [4, 5, 3] | 1.625 | DISSIPATING | False | 44.33822507470566 | 14.903910187398981 | WATCH | NO_TRADE | FALLING | FALLING | 36.5 | 44.85373798163754 | MEDIUM |
| AMRZ | 59.183 | CANDIDATE | NO_TRADE | INSUFFICIENT | 5.194186899619213 | [2.66, 20.01, 5.19] | [2.83, 2.8, 3.89] | 1.8354149957111277 | 2 | WATCH_2_OF_3 | [3, 26, 2] | [4, 17, 12] | [12, 16, 13] | [16, 12, 4] | 0.6666666666666666 | STABLE_OR_MIXED | False | 5.194186899619213 | 6.734663076635209 | TOO_SMALL | NO_TRADE | INSUFFICIENT | MIXED | 29.0 | 12.542588382621943 | HIGH |
| SPGI | 59.114 | CANDIDATE | NO_TRADE | INSUFFICIENT | 14.272715050622754 | [7.88, 4.37, 24.7] | [6.24, 4.72, 4.3] | 1.6695164333270074 | 2 | WATCH_2_OF_3 | [11, 4, 43] | [8, 7, 13] | [12, 21, 35] | [9, 10, 7] | 1.8541666666666667 | DISSIPATING | False | 24.70293218258719 | 7.628868970437515 | WATCH | NO_TRADE | RISING | INSUFFICIENT | 35 | 12.362397606590037 | MEDIUM |
| ALKT | 58.950 | CANDIDATE | NO_TRADE | STABLE_RANGE | 14.677425036197334 | [3.04, 16.75, 14.68] | [3.34, 9.97, 7.18] | 2.0441371172551683 | 2 | WATCH_2_OF_3 | [5, 6, 11] | [15, 5, 19] | [2, 10, 15] | [5, 14, 11] | 0.6545454545454545 | STABLE_OR_MIXED | False | 14.677425036197334 | 10.299140171373956 | WATCH | NO_TRADE | FALLING | MIXED | 28.5 | 17.878296981068665 | MEDIUM |
| AKAM | 58.597 | CANDIDATE | NO_TRADE | DOWNTREND | 17.818606627850574 | [6.0, 14.14, 17.82] | [5.28, 5.39, 13.36] | 2.6259972073716815 | 3 | STABLE_3_OF_3 | [12, 12, 17] | [10, 8, 10] | [7, 13, 11] | [7, 9, 16] | 1.2111111111111112 | STABLE_OR_MIXED | False | 17.818606627850574 | 12.772893303530779 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 27 | 17.260784530300764 | MEDIUM |
| GLXY | 58.575 | CANDIDATE | NO_TRADE | DOWNTREND | 23.035445533438992 | [15.35, 23.04, 11.85] | [22.0, 7.7, 30.04] | 0.6977773326720461 | 3 | STABLE_3_OF_3 | [4, 6, 8] | [10, 21, 5] | [6, 3, 11] | [10, 23, 4] | 0.6 | DISSIPATING | False | 11.853831479972454 | 14.789359209428106 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 31.02357961284737 | MEDIUM |
| SGML | 58.442 | CANDIDATE | BUY | DOWNTREND | 14.36313617215552 | [7.87, 11.21, 14.36] | [18.3, 3.53, 12.97] | 0.8648232679139778 | 3 | STABLE_3_OF_3 | [6, 3, 10] | [11, 6, 8] | [3, 11, 2] | [9, 6, 7] | 0.5892857142857143 | STABLE_OR_MIXED | False | 14.36313617215552 | 15.617347337145342 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.0 | 26.039780922788825 | MEDIUM |
| JOE | 58.432 | CANDIDATE | NO_TRADE | IRREGULAR | 12.017291777646655 | [8.79, 6.26, 12.02] | [5.26, 17.63, 3.15] | 1.6701680140631905 | 3 | STABLE_3_OF_3 | [29, 5, 7] | [10, 42, 13] | [25, 7, 13] | [13, 44, 7] | 0.7692307692307692 | STABLE_OR_MIXED | False | 12.017291777646655 | 7.552825295314194 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 40 | 12.61559884494353 | MEDIUM |
| ESNT | 58.324 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.7060436752457626 | [8.31, 3.71, 3.73] | [3.06, 9.81, 6.74] | 0.5531912450411703 | 1 | UNSTABLE | [11, 3, 12] | [6, 24, 8] | [7, 12, 9] | [17, 21, 8] | 0.9522058823529411 | DISSIPATING | False | 3.7309879593349304 | 7.149500063450542 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 53 | 12.641914967787642 | HIGH |
| SMP | 57.716 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.083103898942907 | [2.91, 26.84, 2.73] | [7.53, 3.64, 12.21] | 0.38627950173654124 | 1 | UNSTABLE | [15, 27, 10] | [4, 3, 20] | [18, 24, 3] | [4, 16, 14] | 2.517857142857143 | DISSIPATING | False | 2.7312339569521393 | 7.489714164200367 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | FALLING | 34.5 | 10.74892724482146 | HIGH |
| AAL | 57.662 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.512757256037862 | [7.88, 12.55, 9.51] | [3.18, 9.21, 4.16] | 2.288886940291178 | 3 | STABLE_3_OF_3 | [5, 9, 3] | [14, 22, 14] | [4, 9, 11] | [18, 20, 3] | 0.4285714285714286 | STABLE_OR_MIXED | False | 9.512757256037862 | 9.80029167422985 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 25 | 18.319717861852993 | MEDIUM |
| SMPL | 57.500 | CANDIDATE | BUY | STABLE_RANGE | 7.430826946479496 | [3.84, 36.31, 4.98] | [12.54, 3.66, 18.66] | 0.39717293579457325 | 1 | UNSTABLE | [4, 9, 6] | [11, 8, 22] | [4, 8, 12] | [12, 7, 19] | 0.606060606060606 | DISSIPATING | False | 4.979248284632765 | 9.885330149827801 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | RISING | 31.5 | 17.928629303548817 | LOW |
| SITM | 57.432 | CANDIDATE | NO_TRADE | IRREGULAR | 21.47603232950741 | [6.46, 33.12, 21.48] | [16.78, 7.85, 8.9] | 2.413013107129545 | 3 | STABLE_3_OF_3 | [4, 6, 8] | [11, 11, 5] | [3, 11, 2] | [17, 5, 6] | 0.5227272727272727 | STABLE_OR_MIXED | False | 21.47603232950741 | 14.977920422718327 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 32 | 27.82944861320112 | MEDIUM |
| SW | 57.117 | CANDIDATE | NO_TRADE | DOWNTREND | 12.050574200351338 | [10.17, 4.39, 12.05] | [5.55, 6.58, 4.78] | 1.8326494076968836 | 2 | WATCH_2_OF_3 | [19, 24, 6] | [5, 7, 9] | [25, 10, 17] | [4, 8, 15] | 2.419642857142857 | DISSIPATING | False | 12.050574200351338 | 9.889256421715894 | WATCH | NO_TRADE | FALLING | FALLING | 30 | 13.687514165769958 | MEDIUM |
| CD | 56.833 | CANDIDATE | NO_TRADE | DOWNTREND | 5.472637553583393 | [5.83, 9.84, 54.74] | [29.71, 32.16, 17.83] | 0.3310798357896869 | 3 | STABLE_3_OF_3 | [3, 7, 4] | [8, 5, 6] | [7, 3, 3] | [5, 9, 3] | 0.6333333333333333 | DISSIPATING | False | 54.73684705855779 | 19.953898427213446 | FADING | NO_TRADE | FALLING | FALLING | 15 | 34.63362346555654 | MEDIUM |
| LEGN | 56.812 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.118485670071902 | [11.24, 21.92, 15.12] | [11.49, 10.11, 17.0] | 1.3152434398607804 | 3 | STABLE_3_OF_3 | [11, 9, 8] | [6, 10, 19] | [4, 11, 14] | [11, 12, 18] | 0.9083333333333333 | STABLE_OR_MIXED | False | 15.118485670071902 | 14.934835332052627 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 43.5 | 24.778762331620573 | MEDIUM |
| TLN | 56.657 | CANDIDATE | BUY | IRREGULAR | 9.584876804487408 | [7.29, 22.28, 9.58] | [34.08, 6.38, 6.39] | 1.5009439453767632 | 3 | STABLE_3_OF_3 | [3, 7, 7] | [21, 4, 12] | [3, 11, 2] | [17, 11, 6] | 0.42803030303030304 | STABLE_OR_MIXED | False | 9.584876804487408 | 11.632957681172568 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 24.0 | 20.976205563333505 | MEDIUM |
| G | 56.654 | CANDIDATE | NO_TRADE | IRREGULAR | 7.7687414668975885 | [7.63, 25.5, 14.01] | [2.84, 13.0, 5.87] | 2.38590292695239 | 3 | STABLE_3_OF_3 | [13, 15, 17] | [6, 20, 6] | [3, 18, 16] | [10, 17, 13] | 1.8653846153846154 | DISSIPATING | False | 14.006175605914661 | 8.478262779151496 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 33.0 | 14.844393240957633 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 1 of 108 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| INSW | 49.787 | 11.389861328669504 | [22.64, 8.58, 11.39] | [2.76, 12.23, 18.66] | 0.9314794113654906 | 3 | [17, 9, 14] | [4, 12, 18] | [19, 12, 11] | [4, 11, 19] | 1.128787878787879 | 10.566918401212948 |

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
    "observations": 381,
    "positive_net_pct": 36.48293963254593,
    "average_net_pct": -1.8385883107902032,
    "average_positive_pct": 4.282744249302828,
    "average_nonpositive_pct": -5.354560318446947,
    "benchmark_pairs": 381,
    "average_excess_pct": -0.32506530384241933,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 2213,
    "positive_net_pct": 44.82602801626751,
    "average_net_pct": -0.8966155179054605,
    "average_positive_pct": 6.3677817416026095,
    "average_nonpositive_pct": -6.798566444549191,
    "benchmark_pairs": 2213,
    "average_excess_pct": 0.5114459712873468,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 259,
    "positive_net_pct": 42.47104247104247,
    "average_net_pct": -2.1461414282062354,
    "average_positive_pct": 4.778258777399848,
    "average_nonpositive_pct": -7.258114734358385,
    "benchmark_pairs": 259,
    "average_excess_pct": -0.6685130172664379,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 309,
    "positive_net_pct": 40.1294498381877,
    "average_net_pct": -3.0253653894673462,
    "average_positive_pct": 5.5882164524042,
    "average_nonpositive_pct": -8.798793218613678,
    "benchmark_pairs": 309,
    "average_excess_pct": -0.3988800241716139,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 1863,
    "positive_net_pct": 40.25764895330113,
    "average_net_pct": -2.146876907538018,
    "average_positive_pct": 9.614877768721854,
    "average_nonpositive_pct": -10.072587605826344,
    "benchmark_pairs": 1863,
    "average_excess_pct": 0.5534382801471469,
    "worst_adverse_excursion_pct": -88.15789411768027
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 208,
    "positive_net_pct": 45.19230769230769,
    "average_net_pct": -1.7511369005923838,
    "average_positive_pct": 7.986351668582686,
    "average_nonpositive_pct": -9.780294141842008,
    "benchmark_pairs": 208,
    "average_excess_pct": 0.6686412858271622,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 179,
    "positive_net_pct": 45.81005586592179,
    "average_net_pct": -5.226291709284672,
    "average_positive_pct": 6.817067644224477,
    "average_nonpositive_pct": -15.407275905034668,
    "benchmark_pairs": 179,
    "average_excess_pct": -0.7456384244160654,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 1098,
    "positive_net_pct": 40.43715846994535,
    "average_net_pct": -3.119064812634424,
    "average_positive_pct": 15.249993959977457,
    "average_nonpositive_pct": -15.589801961013114,
    "benchmark_pairs": 1098,
    "average_excess_pct": 1.5333124584142692,
    "worst_adverse_excursion_pct": -93.04037981042042
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 133,
    "positive_net_pct": 39.849624060150376,
    "average_net_pct": -3.870826018071251,
    "average_positive_pct": 11.4590727492479,
    "average_nonpositive_pct": -14.026883951420192,
    "benchmark_pairs": 133,
    "average_excess_pct": 0.4892488008582136,
    "worst_adverse_excursion_pct": -47.09677302750536
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 61,
    "positive_net_pct": 55.73770491803279,
    "average_net_pct": -6.027751914594039,
    "average_positive_pct": 5.751082435333558,
    "average_nonpositive_pct": -20.86035813302139,
    "benchmark_pairs": 61,
    "average_excess_pct": 0.4436235677644047,
    "worst_adverse_excursion_pct": -91.17210610065763
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 370,
    "positive_net_pct": 35.945945945945944,
    "average_net_pct": -4.548161815621687,
    "average_positive_pct": 17.86071636096034,
    "average_nonpositive_pct": -17.123608218513702,
    "benchmark_pairs": 370,
    "average_excess_pct": 1.8528082735763065,
    "worst_adverse_excursion_pct": -92.76315784314002
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 56,
    "positive_net_pct": 37.5,
    "average_net_pct": -10.73096050976395,
    "average_positive_pct": 13.00984976501259,
    "average_nonpositive_pct": -24.975446674629875,
    "benchmark_pairs": 56,
    "average_excess_pct": -4.212587576890847,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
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
- VABK: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- ACH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- IPFX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
