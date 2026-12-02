# OFTS daily research

Market session: 2026-12-01
Selected: 183; refreshed: 125; refresh errors: 60
Qualified prediction cohorts saved: 37; current coverage: 125/183
Outcome counts: {'CORPORATE_ACTION_REVIEW': 78, 'INELIGIBLE_DATA': 4965, 'MATURE': 9669, 'MISSING_SESSIONS': 25, 'PENDING': 12153}
Cycle fingerprints saved: 124/216
Signal states: BUY=8, SELL=2, NO_TRADE=206
Cycle ledger: pending entries=6; open positions=43; closed trades=45; SPY pairs=45
Cycle-speed report card: READY; closed forward trades=45; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 11.404127546471294-68.00694323349053; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 21, '40_TO_49_999': 45, '50_TO_59_999': 51, '60_TO_69_999': 7, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=0; viability NO_TRADE=124
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=98; REVIEW=26; INSUFFICIENT=82
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| MWH | 68.007 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.842042335413549 | [15.21, 17.93, 9.84] | [9.76, 11.38, 13.52] | 1.3365853122913098 | 3 | STABLE_3_OF_3 | [3, 9, 5] | [9, 11, 17] | [4, 11, 2] | [12, 19, 5] | 0.3939393939393939 | STABLE_OR_MIXED | False | 9.842042335413549 | 11.421858318531408 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 47.5 | 35.23344052246027 | HIGH |
| GAP | 63.155 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.557896664268096 | [5.48, 8.0, 3.49] | [16.71, 5.69, 3.84] | 0.9643884665975666 | 2 | UNSTABLE | [8, 4, 3] | [21, 5, 9] | [5, 3, 9] | [12, 8, 9] | 0.5 | STABLE_OR_MIXED | False | 3.491620186142308 | 9.514671418958427 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | MIXED | 33.5 | 18.83983656332584 | HIGH |
| TRNS | 62.982 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.145248611633328 | [9.97, 25.28, 9.15] | [13.37, 5.38, 7.42] | 1.3442016749303707 | 3 | STABLE_3_OF_3 | [6, 4, 3] | [28, 9, 12] | [6, 4, 11] | [9, 14, 4] | 0.5 | STABLE_OR_MIXED | False | 9.145248611633328 | 9.095619490408358 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 34 | 17.870775968554845 | MEDIUM |
| WRBY | 62.873 | CANDIDATE | NO_TRADE | IRREGULAR | 14.200592976461513 | [11.01, 41.9, 8.87] | [18.71, 12.65, 6.29] | 0.8703031911300206 | 3 | STABLE_3_OF_3 | [8, 11, 7] | [9, 3, 9] | [13, 9, 8] | [6, 8, 6] | 1.1944444444444444 | STABLE_OR_MIXED | False | 8.873453820565746 | 13.730568018676472 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 33.0 | 27.91928135796663 | HIGH |
| ASAN | 62.223 | CANDIDATE | NO_TRADE | IRREGULAR | 13.151926162682571 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [13, 11, 14] | [16, 9, 5] | 1.0555555555555556 | DISSIPATING | False | 13.151926162682571 | 14.895993054654037 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33 | 26.84147887311239 | MEDIUM |
| CCCC | 60.002 | CANDIDATE | NO_TRADE | INSUFFICIENT | 22.539683068300185 | [13.93, 6.78, 45.08] | [11.74, 12.06, 21.84] | 1.1550526372035155 | 3 | STABLE_3_OF_3 | [4, 8, 13] | [20, 7, 9] | [8, 8, 10] | [18, 8, 5] | 0.9444444444444444 | STABLE_OR_MIXED | False | 45.081962247396 | 16.077993980217236 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 31 | 31.237700920009118 | MEDIUM |
| YARW | 59.427 | CANDIDATE | SELL | DOWNTREND | 44.33822507470566 | [4.41, 44.34, 47.75] | [6.09, 7.53, 10.38] | 5.890651628669596 | 2 | WATCH_2_OF_3 | [5, 12, 10] | [5, 5, 3] | [5, 9, 11] | [4, 5, 3] | 2.125 | DISSIPATING | False | 47.75193821373098 | 15.809220170045274 | WATCH | NO_TRADE | FALLING | FALLING | 36 | 45.324065252501015 | MEDIUM |
| SPGI | 59.254 | CANDIDATE | NO_TRADE | INSUFFICIENT | 14.272715050622754 | [7.88, 4.37, 24.7] | [6.24, 4.72, 4.3] | 1.6695164333270074 | 2 | WATCH_2_OF_3 | [11, 4, 43] | [8, 7, 13] | [12, 21, 35] | [9, 10, 7] | 1.8541666666666667 | DISSIPATING | False | 24.70293218258719 | 7.628868970437515 | WATCH | NO_TRADE | RISING | INSUFFICIENT | 35 | 12.362397606590037 | MEDIUM |
| COUR | 59.182 | CANDIDATE | NO_TRADE | DOWNTREND | 12.391932657401771 | [13.58, 5.17, 12.39] | [3.94, 17.69, 3.83] | 3.14304087975574 | 3 | STABLE_3_OF_3 | [18, 5, 14] | [4, 12, 9] | [12, 12, 15] | [3, 18, 11] | 1.323232323232323 | STABLE_OR_MIXED | False | 12.391932657401771 | 10.422870141557658 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 37 | 19.5178384773631 | MEDIUM |
| AMRZ | 59.074 | CANDIDATE | NO_TRADE | INSUFFICIENT | 5.194186899619213 | [2.66, 20.01, 5.19] | [2.83, 2.8, 3.89] | 1.8354149957111277 | 2 | WATCH_2_OF_3 | [3, 26, 2] | [4, 17, 12] | [12, 16, 13] | [16, 12, 4] | 0.6666666666666666 | STABLE_OR_MIXED | False | 5.194186899619213 | 6.734663076635209 | TOO_SMALL | NO_TRADE | INSUFFICIENT | MIXED | 29.0 | 12.542588382621943 | HIGH |
| ALKT | 59.009 | CANDIDATE | NO_TRADE | STABLE_RANGE | 14.677425036197334 | [3.04, 16.75, 14.68] | [3.34, 9.97, 7.18] | 2.0441371172551683 | 2 | WATCH_2_OF_3 | [5, 6, 11] | [15, 5, 19] | [2, 10, 15] | [5, 14, 11] | 0.6545454545454545 | STABLE_OR_MIXED | False | 14.677425036197334 | 10.404747767471205 | WATCH | NO_TRADE | FALLING | MIXED | 28.5 | 17.878296981068665 | MEDIUM |
| AKAM | 58.684 | CANDIDATE | NO_TRADE | DOWNTREND | 17.818606627850574 | [6.0, 14.14, 17.82] | [5.28, 5.39, 13.36] | 2.6259972073716815 | 3 | STABLE_3_OF_3 | [12, 12, 17] | [10, 8, 10] | [7, 13, 11] | [7, 9, 16] | 1.2111111111111112 | STABLE_OR_MIXED | False | 17.818606627850574 | 12.734677609189697 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 27 | 17.260784530300764 | MEDIUM |
| GLXY | 58.609 | CANDIDATE | NO_TRADE | DOWNTREND | 11.853831479972454 | [15.35, 23.04, 11.85] | [22.0, 7.7, 30.04] | 0.6977773326720461 | 3 | STABLE_3_OF_3 | [4, 6, 8] | [10, 21, 5] | [3, 11, 2] | [23, 4, 6] | 0.55 | DISSIPATING | False | 11.853831479972454 | 14.806065559211396 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 31.02357961284737 | MEDIUM |
| JOE | 58.448 | CANDIDATE | NO_TRADE | IRREGULAR | 12.017291777646655 | [8.79, 6.26, 12.02] | [5.26, 17.63, 3.15] | 1.6701680140631905 | 3 | STABLE_3_OF_3 | [29, 5, 7] | [10, 42, 13] | [25, 7, 13] | [13, 44, 7] | 0.7692307692307692 | STABLE_OR_MIXED | False | 12.017291777646655 | 7.552825295314194 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 40 | 12.61559884494353 | MEDIUM |
| SGML | 58.445 | CANDIDATE | NO_TRADE | DOWNTREND | 14.36313617215552 | [7.87, 11.21, 14.36] | [18.3, 3.53, 12.97] | 0.8648232679139778 | 3 | STABLE_3_OF_3 | [6, 3, 10] | [11, 6, 8] | [3, 11, 2] | [9, 6, 7] | 0.5892857142857143 | STABLE_OR_MIXED | False | 14.36313617215552 | 15.617347337145342 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.0 | 26.039780922788825 | MEDIUM |
| ESNT | 58.283 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.7060436752457626 | [8.31, 3.71, 3.73] | [3.06, 9.81, 6.74] | 0.5531912450411703 | 1 | UNSTABLE | [11, 3, 12] | [6, 24, 8] | [7, 12, 9] | [17, 21, 8] | 0.9522058823529411 | DISSIPATING | False | 3.7309879593349304 | 7.149500063450542 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 53 | 12.641914967787642 | HIGH |
| LEGN | 58.040 | CANDIDATE | NO_TRADE | INSUFFICIENT | 15.118485670071902 | [11.24, 21.92, 15.12] | [11.49, 10.11, 17.0] | 1.3152434398607804 | 3 | STABLE_3_OF_3 | [11, 9, 8] | [6, 10, 19] | [4, 11, 14] | [11, 12, 18] | 0.9083333333333333 | STABLE_OR_MIXED | False | 15.118485670071902 | 15.179484437413775 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 43.5 | 24.778762331620573 | MEDIUM |
| SMP | 57.755 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.083103898942907 | [2.91, 26.84, 2.73] | [7.53, 3.64, 12.21] | 0.38627950173654124 | 1 | UNSTABLE | [15, 27, 10] | [4, 3, 20] | [18, 24, 3] | [4, 16, 14] | 2.517857142857143 | DISSIPATING | False | 2.7312339569521393 | 7.620066935006891 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | FALLING | 34.5 | 10.74892724482146 | HIGH |
| G | 57.680 | CANDIDATE | NO_TRADE | IRREGULAR | 7.7687414668975885 | [7.63, 25.5, 14.01] | [2.84, 13.0, 5.87] | 2.38590292695239 | 3 | STABLE_3_OF_3 | [13, 15, 17] | [6, 20, 6] | [3, 18, 16] | [10, 17, 13] | 1.8653846153846154 | DISSIPATING | False | 14.006175605914661 | 8.478262779151496 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 33.0 | 14.844393240957633 | MEDIUM |
| SMPL | 57.610 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.430826946479496 | [3.84, 36.31, 4.98] | [12.54, 3.66, 18.66] | 0.39717293579457325 | 1 | UNSTABLE | [4, 9, 6] | [11, 8, 22] | [4, 8, 12] | [12, 7, 19] | 0.606060606060606 | DISSIPATING | False | 4.979248284632765 | 9.85648230682675 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | RISING | 31.5 | 17.928629303548817 | LOW |
| EDU | 57.585 | CANDIDATE | NO_TRADE | STABLE_RANGE | 4.178328935347908 | [12.96, 3.39, 4.18] | [4.1, 4.27, 12.24] | 0.9774432393997059 | 1 | UNSTABLE | [13, 6, 9] | [5, 8, 18] | [23, 9, 8] | [14, 8, 5] | 1.125 | STABLE_OR_MIXED | False | 4.178328935347908 | 7.451350591986239 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 29.0 | 15.02839941364651 | MEDIUM |
| SCM | 57.465 | CANDIDATE | NO_TRADE | INSUFFICIENT | 16.164387319789853 | [27.1, 3.6, 9.94] | [3.8, 7.8, 3.58] | 2.6144598647116233 | 2 | WATCH_2_OF_3 | [20, 24, 37] | [39, 10, 12] | [37, 27, 20] | [14, 10, 11] | 2.2272727272727275 | DISSIPATING | True | 9.939764119281392 | 10.461613139839798 | WATCH | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 80.5 | 24.580647868494832 | HIGH |
| TLN | 57.081 | CANDIDATE | NO_TRADE | IRREGULAR | 9.584876804487408 | [7.29, 22.28, 9.58] | [34.08, 6.38, 6.39] | 1.5009439453767632 | 3 | STABLE_3_OF_3 | [3, 7, 7] | [21, 4, 12] | [3, 11, 2] | [17, 11, 6] | 0.42803030303030304 | STABLE_OR_MIXED | False | 9.584876804487408 | 11.572583281632228 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 24.0 | 20.976205563333505 | MEDIUM |
| CLSK | 57.023 | CANDIDATE | NO_TRADE | IRREGULAR | 13.087941938589797 | [21.65, 5.18, 13.09] | [4.17, 10.42, 13.99] | 1.2554730345319052 | 3 | STABLE_3_OF_3 | [4, 2, 8] | [21, 5, 4] | [3, 8, 5] | [6, 5, 3] | 0.9 | STABLE_OR_MIXED | False | 13.087941938589797 | 12.442837117917867 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 27 | 29.073334378324457 | MEDIUM |
| VSAT | 56.859 | CANDIDATE | NO_TRADE | STABLE_RANGE | 25.10650124531174 | [6.39, 32.64, 26.51] | [8.17, 7.66, 6.82] | 3.461975544888452 | 3 | STABLE_3_OF_3 | [8, 5, 10] | [8, 12, 3] | [4, 10, 11] | [10, 7, 6] | 1.2142857142857144 | STABLE_OR_MIXED | False | 26.507243845299566 | 14.618366996812997 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 27.0 | 24.334402789640276 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 0 of 103 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|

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
    "observations": 398,
    "positive_net_pct": 37.437185929648244,
    "average_net_pct": -1.5925474102363995,
    "average_positive_pct": 4.466341935423713,
    "average_nonpositive_pct": -5.218147862057112,
    "benchmark_pairs": 398,
    "average_excess_pct": -0.27787630802736324,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 2283,
    "positive_net_pct": 45.55409548839246,
    "average_net_pct": -0.7158313312403823,
    "average_positive_pct": 6.462539883269208,
    "average_nonpositive_pct": -6.721869998247594,
    "benchmark_pairs": 2283,
    "average_excess_pct": 0.5527203576408356,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 270,
    "positive_net_pct": 44.81481481481482,
    "average_net_pct": -1.8716089342846256,
    "average_positive_pct": 4.761361017872309,
    "average_nonpositive_pct": -7.258114734358385,
    "benchmark_pairs": 270,
    "average_excess_pct": -0.5821856103802839,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 325,
    "positive_net_pct": 41.23076923076923,
    "average_net_pct": -2.7509610701007365,
    "average_positive_pct": 5.627418610551764,
    "average_nonpositive_pct": -8.628986605218193,
    "benchmark_pairs": 325,
    "average_excess_pct": -0.24833369301591626,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 1928,
    "positive_net_pct": 40.404564315352694,
    "average_net_pct": -2.0824530104442807,
    "average_positive_pct": 9.478000931216332,
    "average_nonpositive_pct": -9.92021943390261,
    "benchmark_pairs": 1928,
    "average_excess_pct": 0.5305539881770708,
    "worst_adverse_excursion_pct": -88.15789411768027
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 221,
    "positive_net_pct": 45.70135746606335,
    "average_net_pct": -1.5184480934070295,
    "average_positive_pct": 7.952672066409312,
    "average_nonpositive_pct": -9.489974227919118,
    "benchmark_pairs": 221,
    "average_excess_pct": 0.7654972573267543,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 189,
    "positive_net_pct": 46.560846560846564,
    "average_net_pct": -4.858446896480594,
    "average_positive_pct": 6.922158491810548,
    "average_nonpositive_pct": -15.122736739744155,
    "benchmark_pairs": 189,
    "average_excess_pct": -0.508125330718478,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 1168,
    "positive_net_pct": 39.64041095890411,
    "average_net_pct": -3.245083977223717,
    "average_positive_pct": 15.12754133091985,
    "average_nonpositive_pct": -15.311077619309476,
    "benchmark_pairs": 1168,
    "average_excess_pct": 1.2493741641927032,
    "worst_adverse_excursion_pct": -93.04037981042042
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 139,
    "positive_net_pct": 41.007194244604314,
    "average_net_pct": -3.7115081273098984,
    "average_positive_pct": 11.238373236464316,
    "average_nonpositive_pct": -14.103498831396857,
    "benchmark_pairs": 139,
    "average_excess_pct": 0.5474433380149529,
    "worst_adverse_excursion_pct": -47.09677302750536
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 69,
    "positive_net_pct": 53.6231884057971,
    "average_net_pct": -6.1095157224391645,
    "average_positive_pct": 5.437475012845951,
    "average_nonpositive_pct": -19.460723760112582,
    "benchmark_pairs": 69,
    "average_excess_pct": 0.04061501434679081,
    "worst_adverse_excursion_pct": -91.17210610065763
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 433,
    "positive_net_pct": 36.95150115473441,
    "average_net_pct": -3.8482059627225156,
    "average_positive_pct": 18.027901285243694,
    "average_nonpositive_pct": -16.66936771977229,
    "benchmark_pairs": 433,
    "average_excess_pct": 2.1598753877772277,
    "worst_adverse_excursion_pct": -92.76315784314002
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 65,
    "positive_net_pct": 40.0,
    "average_net_pct": -9.498418220347064,
    "average_positive_pct": 12.434653473806499,
    "average_nonpositive_pct": -24.120466016449445,
    "benchmark_pairs": 65,
    "average_excess_pct": -3.370192986392367,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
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
