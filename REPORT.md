# OFTS daily research

Market session: 2026-12-24
Selected: 229; refreshed: 125; refresh errors: 256
Qualified prediction cohorts saved: 45; current coverage: 125/229
Outcome counts: {'CORPORATE_ACTION_REVIEW': 158, 'INELIGIBLE_DATA': 7860, 'MATURE': 17178, 'MISSING_SESSIONS': 83, 'PENDING': 9311}
Cycle fingerprints saved: 93/229
Signal states: BUY=3, SELL=0, NO_TRADE=226
Cycle ledger: pending entries=0; open positions=32; closed trades=70; SPY pairs=70
Cycle-speed report card: READY; closed forward trades=70; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 11.964284374538257-62.20596773885578; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 10, '40_TO_49_999': 31, '50_TO_59_999': 45, '60_TO_69_999': 7, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=0; viability NO_TRADE=92
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=60; REVIEW=33; INSUFFICIENT=44
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| NRG | 62.201 | CANDIDATE | NO_TRADE | STABLE_RANGE | 4.613110345940596 | [11.3, 13.2, 4.51] | [2.88, 5.67, 21.73] | 1.9941775963245711 | 2 | UNSTABLE | [7, 7, 4] | [7, 9, 10] | [2, 9, 3] | [7, 9, 11] | 0.5555555555555556 | STABLE_OR_MIXED | False | 4.512204869875469 | 9.947231994207884 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | MIXED | 22 | 14.69472193979553 | MEDIUM |
| TRNS | 62.149 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.47302341043913 | [9.15, 20.02, 7.13] | [7.42, 9.97, 25.28] | 0.9172141874893422 | 3 | STABLE_3_OF_3 | [3, 15, 13] | [12, 6, 4] | [4, 11, 16] | [14, 4, 6] | 2.0 | DISSIPATING | False | 7.128003956015827 | 8.944707779553434 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 33 | 18.635039410029545 | MEDIUM |
| ALKT | 61.365 | CANDIDATE | BUY | DECAYING | 6.0796676718966935 | [14.68, 11.27, 5.34] | [9.97, 7.18, 16.75] | 1.1301276186000886 | 3 | STABLE_3_OF_3 | [11, 13, 11] | [5, 19, 11] | [15, 13, 4] | [14, 13, 10] | 1.0 | STABLE_OR_MIXED | False | 5.344527493117024 | 11.443840205803022 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 27.0 | 19.540231696270084 | MEDIUM |
| TLN | 61.241 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 5.436387020548905 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [2, 9, 2] | [6, 3, 11] | 0.6666666666666666 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.398870009019252 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 20 | 20.35840112770681 | MEDIUM |
| GLXY | 60.894 | CANDIDATE | NO_TRADE | DOWNTREND | 18.53568125181465 | [9.78, 8.99, 23.78] | [15.35, 23.04, 11.85] | 0.6372411585675571 | 3 | STABLE_3_OF_3 | [5, 6, 7] | [4, 6, 8] | [9, 5, 5] | [3, 11, 2] | 1.3333333333333335 | DISSIPATING | False | 23.777021179273095 | 14.93857157878001 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 27.5 | 32.00628895502275 | MEDIUM |
| ORCL | 60.759 | CANDIDATE | NO_TRADE | IRREGULAR | 8.620692316546052 | [11.48, 12.34, 6.31] | [5.53, 15.13, 5.85] | 1.9635686653900686 | 3 | STABLE_3_OF_3 | [6, 8, 4] | [5, 11, 4] | [11, 3, 7] | [10, 7, 3] | 1.1 | STABLE_OR_MIXED | False | 6.314983982898048 | 11.794905207779307 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 19.5 | 15.434150403654412 | MEDIUM |
| ESNT | 59.861 | CANDIDATE | BUY | INSUFFICIENT | 4.004832680236237 | [3.71, 3.73, 2.96] | [9.81, 6.74, 8.31] | 0.4459791677791262 | 0 | UNSTABLE | [3, 12, 6] | [24, 8, 11] | [9, 9, 8] | [8, 7, 12] | 0.8352272727272727 | DISSIPATING | False | 2.9596993932097027 | 6.786186011327691 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 53 | 12.430741413416257 | HIGH |
| WRBY | 58.965 | CANDIDATE | NO_TRADE | INSUFFICIENT | 10.9795940165617 | [8.87, 7.79, 6.56] | [6.29, 11.01, 41.9] | 0.7071991572847357 | 3 | STABLE_3_OF_3 | [7, 14, 2] | [9, 8, 11] | [8, 8, 8] | [6, 13, 9] | 0.8333333333333333 | STABLE_OR_MIXED | False | 6.556626960990131 | 12.601602610885367 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 29.0 | 26.164478698982762 | MEDIUM |
| WYFI | 58.887 | CANDIDATE | NO_TRADE | STABLE_RANGE | 29.97601863621373 | [16.22, 72.15, 29.98] | [13.28, 22.69, 13.25] | 2.2567320547748015 | 3 | STABLE_3_OF_3 | [8, 7, 11] | [4, 4, 2] | [8, 3, 10] | [5, 3, 3] | 2.333333333333333 | DISSIPATING | False | 29.97601863621373 | 19.611261601595327 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 15.5 | 34.28811907383199 | MEDIUM |
| JKS | 58.757 | CANDIDATE | NO_TRADE | INSUFFICIENT | 5.915494111766195 | [12.32, 8.23, 9.73] | [4.67, 4.35, 36.61] | 2.0839552379734108 | 3 | STABLE_3_OF_3 | [14, 8, 3] | [7, 8, 28] | [11, 2, 3] | [8, 15, 24] | 0.6 | STABLE_OR_MIXED | False | 9.730540599865446 | 11.359024345125416 | FADING | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 35.0 | 23.568078110675295 | MEDIUM |
| ASAN | 58.649 | CANDIDATE | NO_TRADE | IRREGULAR | 13.151926162682571 | [5.24, 13.15, 5.23] | [4.3, 26.61, 21.91] | 0.23938436435494395 | 3 | STABLE_3_OF_3 | [8, 16, 14] | [4, 16, 6] | [11, 14, 17] | [9, 5, 13] | 1.9444444444444446 | DISSIPATING | True | 5.234154622916409 | 14.72460290914723 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 33 | 22.30797789781989 | MEDIUM |
| GAP | 58.046 | CANDIDATE | NO_TRADE | IRREGULAR | 17.73648947978034 | [3.49, 26.02, 3.18] | [3.84, 5.48, 8.0] | 0.6367079675774443 | 1 | UNSTABLE | [3, 13, 15] | [9, 8, 4] | [3, 9, 17] | [8, 9, 5] | 1.375 | DISSIPATING | False | 3.1827559230128255 | 9.018116401162898 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | MIXED | 26 | 17.245863598438387 | MEDIUM |
| YARW | 58.018 | CANDIDATE | NO_TRADE | DOWNTREND | 10.691821719821949 | [6.19, 9.39, 10.69] | [47.75, 9.48, 3.83] | 0.9910006662658913 | 3 | STABLE_3_OF_3 | [2, 4, 3] | [10, 3, 3] | [3, 3, 4] | [6, 3, 2] | 1.0 | STABLE_OR_MIXED | False | 10.691821719821949 | 14.18919252379546 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 36.5 | 44.85373798163754 | MEDIUM |
| SGML | 57.956 | CANDIDATE | NO_TRADE | DOWNTREND | 16.963229577794937 | [19.1, 8.08, 20.57] | [7.87, 11.21, 14.36] | 1.7026797436127938 | 3 | STABLE_3_OF_3 | [6, 5, 10] | [6, 3, 10] | [2, 9, 5] | [7, 3, 11] | 0.8571428571428572 | STABLE_OR_MIXED | False | 20.571422576904297 | 15.045304303560394 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24 | 26.29020632417295 | MEDIUM |
| DNA | 57.334 | CANDIDATE | NO_TRADE | STABLE_RANGE | 16.102842743167432 | [13.39, 5.57, 23.06] | [18.27, 24.2, 3.89] | 0.7326828335128797 | 3 | STABLE_3_OF_3 | [7, 3, 9] | [5, 3, 10] | [3, 7, 6] | [7, 3, 11] | 1.1285714285714286 | STABLE_OR_MIXED | False | 23.064521760772028 | 16.232288957734166 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 20 | 27.279563867987545 | MEDIUM |
| RBRK | 56.690 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.930697230856389 | [8.11, 21.62, 8.44] | [5.18, 13.79, 6.5] | 1.2974747552680352 | 3 | STABLE_3_OF_3 | [4, 4, 2] | [3, 8, 2] | [3, 4, 5] | [8, 3, 3] | 1.3333333333333333 | STABLE_OR_MIXED | False | 8.436679272053427 | 12.649019249977995 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 35 | 22.24065754296758 | MEDIUM |
| HCM | 55.409 | CANDIDATE | NO_TRADE | STABLE_RANGE | 3.552631372560089 | [17.58, 15.85, 2.66] | [2.82, 3.15, 9.35] | 5.0399849659922245 | 2 | UNSTABLE | [15, 13, 6] | [4, 3, 7] | [14, 14, 9] | [6, 4, 4] | 3.375 | DISSIPATING | False | 2.660302506016743 | 8.033566977527482 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 19.5 | 14.55604099938963 | LOW |
| RMBS | 55.059 | CANDIDATE | NO_TRADE | IRREGULAR | 5.5655752924003155 | [14.06, 22.27, 5.57] | [6.28, 4.96, 22.5] | 2.2386496567033323 | 3 | STABLE_3_OF_3 | [8, 7, 4] | [5, 4, 6] | [2, 7, 4] | [6, 3, 11] | 1.0333333333333332 | STABLE_OR_MIXED | False | 5.5655752924003155 | 14.360110047971558 | FADING | NO_TRADE | MIXED | FALLING | 27 | 24.009523490473924 | MEDIUM |
| RITM | 55.055 | CANDIDATE | NO_TRADE | DOWNTREND | 7.168457739978695 | [12.56, 11.8, 2.95] | [4.43, 3.1, 4.31] | 2.7372346952507405 | 2 | UNSTABLE | [14, 16, 11] | [11, 23, 17] | [24, 11, 6] | [30, 18, 3] | 0.7173202614379085 | STABLE_OR_MIXED | False | 2.9520266634666337 | 7.588114836590182 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | FALLING | 62 | 15.426681749574751 | LOW |
| LEN | 55.012 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.582510426823253 | [3.2, 8.58, 3.8] | [4.25, 23.79, 7.09] | 0.5362684983338827 | 1 | UNSTABLE | [3, 12, 9] | [12, 17, 2] | [3, 9, 12] | [11, 7, 14] | 0.7840909090909092 | DISSIPATING | False | 3.7997923709053305 | 7.834769508244612 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 32.0 | 12.389701607936932 | MEDIUM |
| GLSI | 54.981 | CANDIDATE | NO_TRADE | STABLE_RANGE | 16.84210048018693 | [49.56, 25.47, 9.46] | [13.88, 22.74, 12.76] | 1.8345778764764504 | 3 | STABLE_3_OF_3 | [7, 9, 10] | [7, 6, 7] | [7, 13, 5] | [4, 10, 7] | 1.1428571428571428 | STABLE_OR_MIXED | False | 9.460275849576938 | 17.032256990490005 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 21.5 | 28.485855851155463 | LOW |
| BOLT | 54.641 | CANDIDATE | NO_TRADE | INSUFFICIENT | 11.933797388394352 | [13.85, 9.86, 12.11] | [7.75, 59.18, 5.29] | 1.5625000349245972 | 3 | STABLE_3_OF_3 | [20, 9, 2] | [3, 4, 6] | [13, 4, 4] | [3, 8, 14] | 1.375 | STABLE_OR_MIXED | False | 12.1093730354914 | 11.157339033435495 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | RISING | 33 | 26.957370183423468 | MEDIUM |
| SMP | 54.454 | CANDIDATE | NO_TRADE | INSUFFICIENT | 4.093437422374735 | [2.73, 3.62, 3.73] | [12.21, 2.91, 26.84] | 0.2963402181324908 | 0 | UNSTABLE | [10, 6, 5] | [20, 15, 27] | [3, 7, 13] | [14, 18, 24] | 0.34444444444444444 | DISSIPATING | False | 3.734633698810419 | 7.491035016372868 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 35.5 | 10.74892724482146 | MEDIUM |
| DNLI | 54.395 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.699239362043819 | [3.09, 28.33, 7.7] | [2.63, 7.5, 13.85] | 1.0271487970524855 | 2 | WATCH_2_OF_3 | [3, 17, 8] | [4, 3, 11] | [9, 8, 14] | [4, 2, 5] | 2.125 | DISSIPATING | False | 7.699239362043819 | 9.245692355061331 | WATCH | NO_TRADE | FALLING | MIXED | 20.0 | 16.463769000509508 | MEDIUM |
| GFR | 54.391 | CANDIDATE | NO_TRADE | STABLE_RANGE | 21.714285441807334 | [6.36, 4.95, 41.42] | [14.36, 2.62, 21.29] | 0.4427697303378492 | 2 | WATCH_2_OF_3 | [6, 3, 22] | [16, 2, 18] | [10, 5, 10] | [7, 12, 11] | 0.6420454545454546 | DISSIPATING | False | 41.42335717200065 | 8.779237382944128 | WATCH | NO_TRADE | RISING | FALLING | 16.0 | 14.64788698341325 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 0 of 69 scored CANDIDATE names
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
    "observations": 560,
    "positive_net_pct": 43.214285714285715,
    "average_net_pct": -2.1817368624212254,
    "average_positive_pct": 5.50144001792406,
    "average_nonpositive_pct": -8.028682790231146,
    "benchmark_pairs": 560,
    "average_excess_pct": -0.5409182795090124,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 3150,
    "positive_net_pct": 39.714285714285715,
    "average_net_pct": -1.8972418411835705,
    "average_positive_pct": 8.972436830022481,
    "average_nonpositive_pct": -9.057835847333548,
    "benchmark_pairs": 3150,
    "average_excess_pct": 0.02519012547062683,
    "worst_adverse_excursion_pct": -90.10638271901553
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 368,
    "positive_net_pct": 46.73913043478261,
    "average_net_pct": -1.4913953100926347,
    "average_positive_pct": 7.253296012570236,
    "average_nonpositive_pct": -9.165308103449858,
    "benchmark_pairs": 368,
    "average_excess_pct": 0.05299640909443516,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 425,
    "positive_net_pct": 45.88235294117647,
    "average_net_pct": -3.3706361531335256,
    "average_positive_pct": 7.224975203945387,
    "average_nonpositive_pct": -12.353871868917802,
    "benchmark_pairs": 425,
    "average_excess_pct": -0.030863674305325692,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 2404,
    "positive_net_pct": 37.2712146422629,
    "average_net_pct": -3.7145109083426835,
    "average_positive_pct": 12.763716825352718,
    "average_nonpositive_pct": -13.50528812942431,
    "benchmark_pairs": 2404,
    "average_excess_pct": -0.10268788342431384,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 292,
    "positive_net_pct": 43.15068493150685,
    "average_net_pct": -2.594114141220282,
    "average_positive_pct": 11.545184790915846,
    "average_nonpositive_pct": -13.32635308970915,
    "benchmark_pairs": 292,
    "average_excess_pct": 0.7471267793203347,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 276,
    "positive_net_pct": 43.11594202898551,
    "average_net_pct": -6.939174545496181,
    "average_positive_pct": 6.920405242670682,
    "average_nonpositive_pct": -17.444206359457056,
    "benchmark_pairs": 276,
    "average_excess_pct": -1.7261225294216307,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1704,
    "positive_net_pct": 34.03755868544601,
    "average_net_pct": -5.588676020258422,
    "average_positive_pct": 15.041085980018575,
    "average_nonpositive_pct": -16.233926874493882,
    "benchmark_pairs": 1704,
    "average_excess_pct": -0.13979687399008434,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 189,
    "positive_net_pct": 38.62433862433863,
    "average_net_pct": -5.0339830440608875,
    "average_positive_pct": 14.428500704227666,
    "average_nonpositive_pct": -17.281925402897663,
    "benchmark_pairs": 189,
    "average_excess_pct": 0.4785591933751803,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
- NXTC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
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
- IRDM: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SST: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BOLD: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- LVWR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- AYTU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MKTX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- AFJK: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BEPC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BHK: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- HKD: ValueError: EMPTY_PROVIDER_RESPONSE
- HKPD: ValueError: EMPTY_PROVIDER_RESPONSE
- HLF: ValueError: EMPTY_PROVIDER_RESPONSE
- HLI: ValueError: EMPTY_PROVIDER_RESPONSE
- HLIT: ValueError: EMPTY_PROVIDER_RESPONSE
- HLLY: ValueError: EMPTY_PROVIDER_RESPONSE
- HLMN: ValueError: EMPTY_PROVIDER_RESPONSE
- HLN: ValueError: EMPTY_PROVIDER_RESPONSE
- HLNE: ValueError: EMPTY_PROVIDER_RESPONSE
- HLP: ValueError: EMPTY_PROVIDER_RESPONSE
- HLSQ: ValueError: EMPTY_PROVIDER_RESPONSE
- HLT: ValueError: EMPTY_PROVIDER_RESPONSE
- HLXC: ValueError: EMPTY_PROVIDER_RESPONSE
- HMC: ValueError: EMPTY_PROVIDER_RESPONSE
- HMH: ValueError: EMPTY_PROVIDER_RESPONSE
- HMN: ValueError: EMPTY_PROVIDER_RESPONSE
- HMY: ValueError: EMPTY_PROVIDER_RESPONSE
- HNGE: ValueError: EMPTY_PROVIDER_RESPONSE
- HNNA: ValueError: EMPTY_PROVIDER_RESPONSE
- HNRG: ValueError: EMPTY_PROVIDER_RESPONSE
- HNVR: ValueError: EMPTY_PROVIDER_RESPONSE
- HODO: ValueError: EMPTY_PROVIDER_RESPONSE
- HOFT: ValueError: EMPTY_PROVIDER_RESPONSE
- HOG: ValueError: EMPTY_PROVIDER_RESPONSE
- HOMB: ValueError: EMPTY_PROVIDER_RESPONSE
- HON: ValueError: EMPTY_PROVIDER_RESPONSE
- HONA: ValueError: EMPTY_PROVIDER_RESPONSE
- HOOD: ValueError: EMPTY_PROVIDER_RESPONSE
- HOS: ValueError: EMPTY_PROVIDER_RESPONSE
- HOST: ValueError: EMPTY_PROVIDER_RESPONSE
- HOUR: ValueError: EMPTY_PROVIDER_RESPONSE
- HOV: ValueError: EMPTY_PROVIDER_RESPONSE
- HOVNP: ValueError: EMPTY_PROVIDER_RESPONSE
- HOVR: ValueError: EMPTY_PROVIDER_RESPONSE
- HOWL: ValueError: EMPTY_PROVIDER_RESPONSE
- HP: ValueError: EMPTY_PROVIDER_RESPONSE
- HPE: ValueError: EMPTY_PROVIDER_RESPONSE
- HPK: ValueError: EMPTY_PROVIDER_RESPONSE
- HPP: ValueError: EMPTY_PROVIDER_RESPONSE
- HQ: ValueError: EMPTY_PROVIDER_RESPONSE
- HQH: ValueError: EMPTY_PROVIDER_RESPONSE
- HQI: ValueError: EMPTY_PROVIDER_RESPONSE
- HQL: ValueError: EMPTY_PROVIDER_RESPONSE
- HQY: ValueError: EMPTY_PROVIDER_RESPONSE
- HRB: ValueError: EMPTY_PROVIDER_RESPONSE
- HRI: ValueError: EMPTY_PROVIDER_RESPONSE
- HRMY: ValueError: EMPTY_PROVIDER_RESPONSE
- HROW: ValueError: EMPTY_PROVIDER_RESPONSE
- HRTG: ValueError: EMPTY_PROVIDER_RESPONSE
- HRTX: ValueError: EMPTY_PROVIDER_RESPONSE
- HRZN: ValueError: EMPTY_PROVIDER_RESPONSE
- HSBC: ValueError: EMPTY_PROVIDER_RESPONSE
- HSCS: ValueError: EMPTY_PROVIDER_RESPONSE
- HSHP: ValueError: EMPTY_PROVIDER_RESPONSE
- HSIC: ValueError: EMPTY_PROVIDER_RESPONSE
- HSLV: ValueError: EMPTY_PROVIDER_RESPONSE
- HST: ValueError: EMPTY_PROVIDER_RESPONSE
- HSTM: ValueError: EMPTY_PROVIDER_RESPONSE
- HSY: ValueError: EMPTY_PROVIDER_RESPONSE
- HTB: ValueError: EMPTY_PROVIDER_RESPONSE
- HTCO: ValueError: EMPTY_PROVIDER_RESPONSE
- HTCR: ValueError: EMPTY_PROVIDER_RESPONSE
- HTFL: ValueError: EMPTY_PROVIDER_RESPONSE
- HTH: ValueError: EMPTY_PROVIDER_RESPONSE
- HTHT: ValueError: EMPTY_PROVIDER_RESPONSE
- HTLD: ValueError: EMPTY_PROVIDER_RESPONSE
- HTO: ValueError: EMPTY_PROVIDER_RESPONSE
- HTOO: ValueError: EMPTY_PROVIDER_RESPONSE
- HTZ: ValueError: EMPTY_PROVIDER_RESPONSE
- HUBC: ValueError: EMPTY_PROVIDER_RESPONSE
- HUBG: ValueError: EMPTY_PROVIDER_RESPONSE
- HUBS: ValueError: EMPTY_PROVIDER_RESPONSE
- HUCK: ValueError: EMPTY_PROVIDER_RESPONSE
- HUHU: ValueError: EMPTY_PROVIDER_RESPONSE
- HUM: ValueError: EMPTY_PROVIDER_RESPONSE
- HUMA: ValueError: EMPTY_PROVIDER_RESPONSE
- HURA: ValueError: EMPTY_PROVIDER_RESPONSE
- HURC: ValueError: EMPTY_PROVIDER_RESPONSE
- HURN: ValueError: EMPTY_PROVIDER_RESPONSE
- HUT: ValueError: EMPTY_PROVIDER_RESPONSE
- HUYA: ValueError: EMPTY_PROVIDER_RESPONSE
- HVMC: ValueError: EMPTY_PROVIDER_RESPONSE
- HVT: ValueError: EMPTY_PROVIDER_RESPONSE
- HVT.A: ValueError: EMPTY_PROVIDER_RESPONSE
- HWBK: ValueError: EMPTY_PROVIDER_RESPONSE
- HWC: ValueError: EMPTY_PROVIDER_RESPONSE
- HWKN: ValueError: EMPTY_PROVIDER_RESPONSE
- HWM: ValueError: EMPTY_PROVIDER_RESPONSE
- HY: ValueError: EMPTY_PROVIDER_RESPONSE
- HYFT: ValueError: EMPTY_PROVIDER_RESPONSE
- HYLN: ValueError: EMPTY_PROVIDER_RESPONSE
- HYMC: ValueError: EMPTY_PROVIDER_RESPONSE
- HYNE: ValueError: EMPTY_PROVIDER_RESPONSE
- HYPD: ValueError: EMPTY_PROVIDER_RESPONSE
- HYPR: ValueError: EMPTY_PROVIDER_RESPONSE
- IA: ValueError: EMPTY_PROVIDER_RESPONSE
- IACO: ValueError: EMPTY_PROVIDER_RESPONSE
- IACQ: ValueError: EMPTY_PROVIDER_RESPONSE
- IAG: ValueError: EMPTY_PROVIDER_RESPONSE
- IART: ValueError: EMPTY_PROVIDER_RESPONSE
- IAUX: ValueError: EMPTY_PROVIDER_RESPONSE
- IBAC: ValueError: EMPTY_PROVIDER_RESPONSE
- IBCP: ValueError: EMPTY_PROVIDER_RESPONSE
- IBEX: ValueError: EMPTY_PROVIDER_RESPONSE
- IBIO: ValueError: EMPTY_PROVIDER_RESPONSE
- IBM: ValueError: EMPTY_PROVIDER_RESPONSE
- IBN: ValueError: EMPTY_PROVIDER_RESPONSE
- IBOC: ValueError: EMPTY_PROVIDER_RESPONSE
- IBP: ValueError: EMPTY_PROVIDER_RESPONSE
- IBRX: ValueError: EMPTY_PROVIDER_RESPONSE
- IBTA: ValueError: EMPTY_PROVIDER_RESPONSE
- ICCC: ValueError: EMPTY_PROVIDER_RESPONSE
- ICCM: ValueError: EMPTY_PROVIDER_RESPONSE
- ICE: ValueError: EMPTY_PROVIDER_RESPONSE
- ICFI: ValueError: EMPTY_PROVIDER_RESPONSE
- ICG: ValueError: EMPTY_PROVIDER_RESPONSE
- ICHR: ValueError: EMPTY_PROVIDER_RESPONSE
- ICL: ValueError: EMPTY_PROVIDER_RESPONSE
- ICMB: ValueError: EMPTY_PROVIDER_RESPONSE
- ICON: ValueError: EMPTY_PROVIDER_RESPONSE
- ICU: ValueError: EMPTY_PROVIDER_RESPONSE
- ICUI: ValueError: EMPTY_PROVIDER_RESPONSE
- IDAI: ValueError: EMPTY_PROVIDER_RESPONSE
- IDCC: ValueError: EMPTY_PROVIDER_RESPONSE
- IDN: ValueError: EMPTY_PROVIDER_RESPONSE
- IDR: ValueError: EMPTY_PROVIDER_RESPONSE
- IDT: ValueError: EMPTY_PROVIDER_RESPONSE
- IDYA: ValueError: EMPTY_PROVIDER_RESPONSE
- IE: ValueError: EMPTY_PROVIDER_RESPONSE
- IEAG: ValueError: EMPTY_PROVIDER_RESPONSE
- IEP: ValueError: EMPTY_PROVIDER_RESPONSE
- IESC: ValueError: EMPTY_PROVIDER_RESPONSE
- IEX: ValueError: EMPTY_PROVIDER_RESPONSE
- IFBD: ValueError: EMPTY_PROVIDER_RESPONSE
- IFS: ValueError: EMPTY_PROVIDER_RESPONSE
- IGAC: ValueError: EMPTY_PROVIDER_RESPONSE
- IGC: ValueError: EMPTY_PROVIDER_RESPONSE
- IGIC: ValueError: EMPTY_PROVIDER_RESPONSE
- IH: ValueError: EMPTY_PROVIDER_RESPONSE
- IHRT: ValueError: EMPTY_PROVIDER_RESPONSE
- III: ValueError: EMPTY_PROVIDER_RESPONSE
- IIIN: ValueError: EMPTY_PROVIDER_RESPONSE
- IIPR: ValueError: EMPTY_PROVIDER_RESPONSE
- IKT: ValueError: EMPTY_PROVIDER_RESPONSE
- ILLR: ValueError: EMPTY_PROVIDER_RESPONSE
- MFAN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MHNC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RACC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RDIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
