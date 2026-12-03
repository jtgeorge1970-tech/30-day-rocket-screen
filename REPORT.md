# OFTS daily research

Market session: 2026-12-02
Selected: 185; refreshed: 130; refresh errors: 63
Qualified prediction cohorts saved: 38; current coverage: 130/185
Outcome counts: {'CORPORATE_ACTION_REVIEW': 81, 'INELIGIBLE_DATA': 5285, 'MATURE': 10148, 'MISSING_SESSIONS': 26, 'PENDING': 12275}
Cycle fingerprints saved: 137/226
Signal states: BUY=2, SELL=2, NO_TRADE=222
Cycle ledger: pending entries=2; open positions=48; closed trades=46; SPY pairs=46
Cycle-speed report card: READY; closed forward trades=46; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 11.548769499111433-63.01917963353686; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 14, '40_TO_49_999': 63, '50_TO_59_999': 54, '60_TO_69_999': 6, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=0; viability NO_TRADE=132
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=107; REVIEW=30; INSUFFICIENT=90
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| TRNS | 63.019 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.145248611633328 | [9.97, 25.28, 9.15] | [13.37, 5.38, 7.42] | 1.3442016749303707 | 3 | STABLE_3_OF_3 | [6, 4, 3] | [28, 9, 12] | [6, 4, 11] | [9, 14, 4] | 0.5 | STABLE_OR_MIXED | False | 9.145248611633328 | 9.603464313611806 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 34 | 17.870775968554845 | MEDIUM |
| WRBY | 62.742 | CANDIDATE | NO_TRADE | INSUFFICIENT | 14.200592976461513 | [11.01, 41.9, 8.87] | [18.71, 12.65, 6.29] | 0.8703031911300206 | 3 | STABLE_3_OF_3 | [8, 11, 7] | [9, 3, 9] | [13, 9, 8] | [6, 8, 6] | 1.1944444444444444 | STABLE_OR_MIXED | False | 8.873453820565746 | 13.730568018676472 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 33.0 | 27.91928135796663 | HIGH |
| ASAN | 62.010 | CANDIDATE | NO_TRADE | IRREGULAR | 13.151926162682571 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [13, 11, 14] | [16, 9, 5] | 1.0555555555555556 | DISSIPATING | False | 13.151926162682571 | 14.774322761949163 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33 | 26.84147887311239 | MEDIUM |
| MWH | 61.762 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.842042335413549 | [15.21, 17.93, 9.84] | [9.76, 11.38, 13.52] | 1.3365853122913098 | 3 | STABLE_3_OF_3 | [3, 9, 5] | [9, 11, 17] | [4, 11, 2] | [12, 19, 5] | 0.3939393939393939 | STABLE_OR_MIXED | False | 9.842042335413549 | 11.421858318531408 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 47.5 | 35.23344052246027 | HIGH |
| GLXY | 60.611 | CANDIDATE | NO_TRADE | DOWNTREND | 11.853831479972454 | [15.35, 23.04, 11.85] | [22.0, 7.7, 30.04] | 0.6977773326720461 | 3 | STABLE_3_OF_3 | [4, 6, 8] | [10, 21, 5] | [3, 11, 2] | [23, 4, 6] | 0.55 | DISSIPATING | False | 11.853831479972454 | 14.77289191317096 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 31.02357961284737 | MEDIUM |
| CCCC | 60.052 | CANDIDATE | NO_TRADE | INSUFFICIENT | 22.539683068300185 | [13.93, 6.78, 45.08] | [11.74, 12.06, 21.84] | 1.1550526372035155 | 3 | STABLE_3_OF_3 | [4, 8, 13] | [20, 7, 9] | [8, 8, 10] | [18, 8, 5] | 0.9444444444444444 | STABLE_OR_MIXED | False | 45.081962247396 | 16.29964094972374 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 31 | 31.237700920009118 | MEDIUM |
| SPGI | 59.824 | CANDIDATE | BUY | INSUFFICIENT | 14.272715050622754 | [7.88, 4.37, 24.7] | [6.24, 4.72, 4.3] | 1.6695164333270074 | 2 | WATCH_2_OF_3 | [11, 4, 43] | [8, 7, 13] | [12, 21, 35] | [9, 10, 7] | 1.8541666666666667 | DISSIPATING | False | 24.70293218258719 | 7.628868970437515 | WATCH | NO_TRADE | INSUFFICIENT | MIXED | 35.0 | 12.047373424014074 | MEDIUM |
| ALKT | 59.807 | CANDIDATE | NO_TRADE | STABLE_RANGE | 12.025316498142846 | [16.75, 14.68, 11.27] | [9.97, 7.18, 3.04] | 2.0441371172551683 | 3 | STABLE_3_OF_3 | [6, 11, 13] | [5, 19, 5] | [2, 10, 15] | [5, 14, 11] | 1.5545454545454547 | DISSIPATING | False | 11.270981787489042 | 10.42173274825587 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 28.0 | 18.39246839011701 | MEDIUM |
| YARW | 59.489 | CANDIDATE | NO_TRADE | DOWNTREND | 34.284257921351355 | [4.41, 44.34, 47.75] | [6.09, 7.53, 10.38] | 5.890651628669596 | 2 | WATCH_2_OF_3 | [5, 12, 10] | [5, 5, 3] | [9, 11, 6] | [5, 3, 5] | 1.9 | DISSIPATING | False | 47.75193821373098 | 15.846489425952145 | WATCH | NO_TRADE | FALLING | FALLING | 36 | 45.324065252501015 | MEDIUM |
| COUR | 59.184 | CANDIDATE | NO_TRADE | DOWNTREND | 12.391932657401771 | [13.58, 5.17, 12.39] | [3.94, 17.69, 3.83] | 3.14304087975574 | 3 | STABLE_3_OF_3 | [18, 5, 14] | [4, 12, 9] | [12, 12, 15] | [3, 18, 11] | 1.323232323232323 | STABLE_OR_MIXED | False | 12.391932657401771 | 11.140025633515046 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 37 | 19.5178384773631 | MEDIUM |
| AMRZ | 58.973 | CANDIDATE | NO_TRADE | INSUFFICIENT | 11.551533663773373 | [20.01, 5.19, 13.32] | [2.8, 3.89, 2.66] | 4.750589207959454 | 3 | STABLE_3_OF_3 | [26, 2, 16] | [17, 12, 3] | [12, 16, 13] | [16, 12, 4] | 1.2083333333333333 | STABLE_OR_MIXED | False | 13.316263417501872 | 6.850129749281993 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | MIXED | 29.0 | 12.542588382621943 | HIGH |
| GAP | 58.787 | CANDIDATE | NO_TRADE | INSUFFICIENT | 15.474578036644093 | [8.0, 3.49, 26.02] | [5.69, 3.84, 5.48] | 1.459488873156669 | 2 | WATCH_2_OF_3 | [4, 3, 13] | [5, 9, 8] | [5, 3, 9] | [12, 8, 9] | 0.5277777777777778 | STABLE_OR_MIXED | False | 26.024476590671842 | 9.839640470468867 | WATCH | NO_TRADE | INSUFFICIENT | MIXED | 37.0 | 19.343544868727246 | MEDIUM |
| JOE | 58.521 | CANDIDATE | NO_TRADE | IRREGULAR | 12.017291777646655 | [6.26, 12.02, 4.61] | [17.63, 3.15, 8.79] | 0.712388764372316 | 2 | UNSTABLE | [5, 7, 13] | [42, 13, 29] | [25, 7, 13] | [13, 44, 7] | 0.6206896551724138 | STABLE_OR_MIXED | False | 4.610765963239638 | 7.460885941186864 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 40 | 12.61559884494353 | MEDIUM |
| SGML | 58.520 | CANDIDATE | NO_TRADE | DOWNTREND | 14.36313617215552 | [7.87, 11.21, 14.36] | [18.3, 3.53, 12.97] | 0.8648232679139778 | 3 | STABLE_3_OF_3 | [6, 3, 10] | [11, 6, 8] | [3, 11, 2] | [9, 6, 7] | 0.5892857142857143 | STABLE_OR_MIXED | False | 14.36313617215552 | 15.510949894543584 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.0 | 26.039780922788825 | MEDIUM |
| ESNT | 58.237 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.7060436752457626 | [8.31, 3.71, 3.73] | [3.06, 9.81, 6.74] | 0.5531912450411703 | 1 | UNSTABLE | [11, 3, 12] | [6, 24, 8] | [7, 12, 9] | [17, 21, 8] | 0.9522058823529411 | DISSIPATING | False | 3.7309879593349304 | 7.149500063450542 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 53 | 12.641914967787642 | HIGH |
| LEGN | 58.110 | CANDIDATE | NO_TRADE | INSUFFICIENT | 15.118485670071902 | [11.24, 21.92, 15.12] | [11.49, 10.11, 17.0] | 1.3152434398607804 | 3 | STABLE_3_OF_3 | [11, 9, 8] | [6, 10, 19] | [4, 11, 14] | [11, 12, 18] | 0.9083333333333333 | STABLE_OR_MIXED | False | 15.118485670071902 | 15.179484437413775 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 43.5 | 24.778762331620573 | MEDIUM |
| APA | 57.961 | CANDIDATE | NO_TRADE | STABLE_RANGE | 11.407541712723646 | [3.31, 27.15, 11.41] | [11.06, 8.52, 10.85] | 1.0515099751168626 | 2 | WATCH_2_OF_3 | [6, 27, 10] | [8, 9, 8] | [6, 26, 12] | [10, 7, 11] | 1.225 | STABLE_OR_MIXED | False | 11.407541712723646 | 8.726426372830428 | WATCH | NO_TRADE | MIXED | RISING | 23.0 | 15.168544262170002 | MEDIUM |
| SCM | 57.639 | CANDIDATE | NO_TRADE | INSUFFICIENT | 16.164387319789853 | [27.1, 3.6, 9.94] | [3.8, 7.8, 3.58] | 2.6144598647116233 | 2 | WATCH_2_OF_3 | [20, 24, 37] | [39, 10, 12] | [37, 27, 20] | [14, 10, 11] | 2.2272727272727275 | DISSIPATING | True | 9.939764119281392 | 10.416984742884496 | WATCH | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 80.5 | 24.580647868494832 | HIGH |
| AKAM | 57.638 | CANDIDATE | NO_TRADE | DOWNTREND | 7.196596379901754 | [14.14, 6.74, 14.22] | [5.39, 13.36, 6.0] | 2.358770686329672 | 3 | STABLE_3_OF_3 | [12, 8, 9] | [8, 10, 12] | [13, 2, 9] | [9, 16, 7] | 0.95 | STABLE_OR_MIXED | False | 14.223437587153875 | 11.589583904512967 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 26.0 | 16.609463968815994 | MEDIUM |
| EDU | 57.630 | CANDIDATE | NO_TRADE | STABLE_RANGE | 4.178328935347908 | [12.96, 3.39, 4.18] | [4.1, 4.27, 12.24] | 0.9774432393997059 | 1 | UNSTABLE | [13, 6, 9] | [5, 8, 18] | [23, 9, 8] | [14, 8, 5] | 1.125 | STABLE_OR_MIXED | False | 4.178328935347908 | 7.451350591986239 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 29.0 | 15.02839941364651 | MEDIUM |
| SMPL | 57.608 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.430826946479496 | [3.84, 36.31, 4.98] | [12.54, 3.66, 18.66] | 0.39717293579457325 | 1 | UNSTABLE | [4, 9, 6] | [11, 8, 22] | [4, 8, 12] | [12, 7, 19] | 0.606060606060606 | DISSIPATING | False | 4.979248284632765 | 9.69459805197363 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | RISING | 31.5 | 17.928629303548817 | LOW |
| TLN | 56.989 | CANDIDATE | NO_TRADE | IRREGULAR | 9.584876804487408 | [7.29, 22.28, 9.58] | [34.08, 6.38, 6.39] | 1.5009439453767632 | 3 | STABLE_3_OF_3 | [3, 7, 7] | [21, 4, 12] | [3, 11, 2] | [17, 11, 6] | 0.42803030303030304 | STABLE_OR_MIXED | False | 9.584876804487408 | 11.518084931083715 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 24.0 | 20.976205563333505 | MEDIUM |
| VSAT | 56.871 | CANDIDATE | NO_TRADE | STABLE_RANGE | 26.507243845299566 | [32.64, 26.51, 36.28] | [7.66, 6.82, 6.39] | 4.783777616816457 | 3 | STABLE_3_OF_3 | [5, 10, 13] | [12, 3, 8] | [4, 10, 11] | [10, 7, 6] | 1.3392857142857144 | STABLE_OR_MIXED | False | 36.277995834209435 | 14.931034240495325 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 27.0 | 24.334402789640276 | MEDIUM |
| CLFD | 56.869 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.506555191788268 | [20.95, 9.22, 4.02] | [10.79, 11.65, 3.83] | 0.8545877766856684 | 2 | UNSTABLE | [8, 10, 4] | [7, 13, 6] | [11, 7, 3] | [11, 13, 4] | 0.8896103896103895 | STABLE_OR_MIXED | False | 4.019572156577245 | 11.747988023279655 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 59 | 22.453658414214992 | MEDIUM |
| CD | 56.797 | CANDIDATE | NO_TRADE | DOWNTREND | 16.225750686325924 | [9.84, 54.74, 16.23] | [32.16, 17.83, 5.83] | 0.9099146299706931 | 3 | STABLE_3_OF_3 | [7, 4, 4] | [5, 6, 3] | [7, 3, 3] | [5, 9, 3] | 0.7 | STABLE_OR_MIXED | False | 16.225750686325924 | 19.776734584514305 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 15 | 34.63362346555654 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 0 of 117 scored CANDIDATE names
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
    "observations": 417,
    "positive_net_pct": 38.1294964028777,
    "average_net_pct": -1.3934208988995096,
    "average_positive_pct": 4.606651140088897,
    "average_nonpositive_pct": -5.0911397136249255,
    "benchmark_pairs": 417,
    "average_excess_pct": -0.36059546507332774,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 2348,
    "positive_net_pct": 46.252129471890974,
    "average_net_pct": -0.5169615108814383,
    "average_positive_pct": 6.658609970647159,
    "average_nonpositive_pct": -6.691819378504299,
    "benchmark_pairs": 2348,
    "average_excess_pct": 0.5816253845348497,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 281,
    "positive_net_pct": 46.619217081850536,
    "average_net_pct": -1.3973135889372226,
    "average_positive_pct": 5.264708490145426,
    "average_nonpositive_pct": -7.215479538002742,
    "benchmark_pairs": 281,
    "average_excess_pct": -0.34904952616913826,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 338,
    "positive_net_pct": 41.42011834319526,
    "average_net_pct": -2.49748663759822,
    "average_positive_pct": 6.0468934263027565,
    "average_nonpositive_pct": -8.538967490861534,
    "benchmark_pairs": 338,
    "average_excess_pct": -0.1122140675960589,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 2007,
    "positive_net_pct": 41.106128550074736,
    "average_net_pct": -1.8659902356290614,
    "average_positive_pct": 9.528052948395143,
    "average_nonpositive_pct": -9.818685351381998,
    "benchmark_pairs": 2007,
    "average_excess_pct": 0.6225689484187145,
    "worst_adverse_excursion_pct": -88.15789411768027
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 231,
    "positive_net_pct": 47.18614718614719,
    "average_net_pct": -1.1853008096410529,
    "average_positive_pct": 8.045670348966079,
    "average_nonpositive_pct": -9.432643893970377,
    "benchmark_pairs": 231,
    "average_excess_pct": 0.976023633828744,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 196,
    "positive_net_pct": 46.42857142857143,
    "average_net_pct": -4.9671275035713105,
    "average_positive_pct": 6.793659562367752,
    "average_nonpositive_pct": -15.159809627385156,
    "benchmark_pairs": 196,
    "average_excess_pct": -0.6520831897248357,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 1254,
    "positive_net_pct": 39.154704944178626,
    "average_net_pct": -3.421932340710589,
    "average_positive_pct": 14.75404851460023,
    "average_nonpositive_pct": -15.118402327548855,
    "benchmark_pairs": 1254,
    "average_excess_pct": 0.9948995103396954,
    "worst_adverse_excursion_pct": -93.04037981042042
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 144,
    "positive_net_pct": 41.666666666666664,
    "average_net_pct": -3.6433574669514095,
    "average_positive_pct": 10.999592977310037,
    "average_nonpositive_pct": -14.10260778428102,
    "benchmark_pairs": 144,
    "average_excess_pct": 0.5844692430539729,
    "worst_adverse_excursion_pct": -47.09677302750536
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 85,
    "positive_net_pct": 48.23529411764706,
    "average_net_pct": -6.652528984828422,
    "average_positive_pct": 5.764386122746277,
    "average_nonpositive_pct": -18.222836244159392,
    "benchmark_pairs": 85,
    "average_excess_pct": -0.8337663965961809,
    "worst_adverse_excursion_pct": -96.8500000735124
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 505,
    "positive_net_pct": 38.415841584158414,
    "average_net_pct": -3.524287101615741,
    "average_positive_pct": 17.017294830847113,
    "average_nonpositive_pct": -16.338007020901237,
    "benchmark_pairs": 505,
    "average_excess_pct": 2.2530600686677853,
    "worst_adverse_excursion_pct": -92.76315784314002
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 71,
    "positive_net_pct": 40.84507042253521,
    "average_net_pct": -8.757836429029219,
    "average_positive_pct": 12.77988108906075,
    "average_nonpositive_pct": -23.629117572472296,
    "benchmark_pairs": 71,
    "average_excess_pct": -2.7765256558937055,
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
- ACH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- IPFX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- BOW: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- AES: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- CCU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- CET: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- HQL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- KTN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- PASG: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PSNL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- VAL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
