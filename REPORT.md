# OFTS daily research

Market session: 2026-12-31
Selected: 238; refreshed: 124; refresh errors: 130
Qualified prediction cohorts saved: 45; current coverage: 124/238
Outcome counts: {'CORPORATE_ACTION_REVIEW': 172, 'INELIGIBLE_DATA': 7860, 'MATURE': 18246, 'MISSING_SESSIONS': 83, 'PENDING': 8229}
Cycle fingerprints saved: 92/238
Signal states: BUY=1, SELL=2, NO_TRADE=235
Cycle ledger: pending entries=0; open positions=32; closed trades=70; SPY pairs=70
Cycle-speed report card: READY; closed forward trades=70; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 10.270924214900012-67.10427217085284; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 10, '40_TO_49_999': 34, '50_TO_59_999': 45, '60_TO_69_999': 3, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=1; viability NO_TRADE=89
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=47; REVIEW=45; INSUFFICIENT=38
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| BLLN | 67.104 | CANDIDATE | NO_TRADE | DOWNTREND | 12.70130751521914 | [19.03, 5.2, 12.7] | [10.38, 17.04, 4.11] | 1.223716602926407 | 3 | STABLE_3_OF_3 | [16, 4, 7] | [15, 10, 7] | [14, 10, 4] | [15, 4, 11] | 0.8045454545454545 | STABLE_OR_MIXED | False | 12.70130751521914 | 12.403562997366258 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 15.0 | 21.77468416164202 | HIGH |
| ATS | 62.048 | CANDIDATE | NO_TRADE | STABLE_RANGE | 11.306982472568382 | [4.54, 11.31, 11.4] | [11.07, 3.15, 4.54] | 2.4919398795278105 | 2 | WATCH_2_OF_3 | [5, 12, 17] | [17, 3, 5] | [4, 6, 13] | [9, 12, 5] | 1.5333333333333332 | DISSIPATING | False | 11.404559639449285 | 8.232061044899792 | WATCH | NO_TRADE | FALLING | MIXED | 24.0 | 12.782913999373125 | MEDIUM |
| ESNT | 59.864 | CANDIDATE | NO_TRADE | INSUFFICIENT | 4.004832680236237 | [3.71, 3.73, 2.96] | [9.81, 6.74, 8.31] | 0.4459791677791262 | 0 | UNSTABLE | [3, 12, 6] | [24, 8, 11] | [9, 9, 8] | [8, 7, 12] | 0.8352272727272727 | DISSIPATING | False | 2.9596993932097027 | 6.771672736117994 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 53 | 12.430741413416257 | HIGH |
| YARW | 58.514 | CANDIDATE | NO_TRADE | DOWNTREND | 8.333328959826991 | [10.69, 8.33, 5.01] | [3.83, 6.19, 9.39] | 1.3464921769058698 | 3 | STABLE_3_OF_3 | [3, 4, 3] | [3, 2, 4] | [3, 4, 4] | [3, 2, 3] | 1.1666666666666665 | STABLE_OR_MIXED | False | 5.008076573730147 | 13.812042967166951 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 36.5 | 44.85373798163754 | MEDIUM |
| DNLI | 58.452 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.699239362043819 | [3.09, 28.33, 7.7] | [2.63, 7.5, 13.85] | 1.0271487970524855 | 2 | WATCH_2_OF_3 | [3, 17, 8] | [4, 3, 11] | [9, 8, 14] | [4, 2, 5] | 2.125 | DISSIPATING | False | 7.699239362043819 | 9.200003355906947 | WATCH | NO_TRADE | MIXED | MIXED | 17 | 15.371976090483379 | LOW |
| NAMS | 58.434 | CANDIDATE | NO_TRADE | INSUFFICIENT | 13.086794780757227 | [9.69, 41.74, 6.66] | [8.83, 7.89, 7.0] | 1.2285729389995281 | 3 | STABLE_3_OF_3 | [5, 15, 10] | [16, 4, 5] | [3, 11, 13] | [23, 6, 5] | 1.9166666666666665 | DISSIPATING | False | 6.657849244107994 | 11.604320498885526 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 31 | 26.016122974996758 | MEDIUM |
| GLXY | 58.425 | CANDIDATE | NO_TRADE | DOWNTREND | 12.040444906594704 | [8.99, 23.78, 11.81] | [23.04, 11.85, 9.78] | 0.9961111805665209 | 3 | STABLE_3_OF_3 | [6, 7, 4] | [6, 8, 5] | [9, 5, 5] | [3, 11, 2] | 1.3333333333333335 | STABLE_OR_MIXED | False | 11.807734069751952 | 14.983032201744907 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 27.5 | 32.00628895502275 | MEDIUM |
| WYFI | 58.027 | CANDIDATE | NO_TRADE | STABLE_RANGE | 29.97601863621373 | [16.22, 72.15, 29.98] | [13.28, 22.69, 13.25] | 2.2567320547748015 | 3 | STABLE_3_OF_3 | [8, 7, 11] | [4, 4, 2] | [8, 3, 10] | [5, 3, 3] | 2.333333333333333 | DISSIPATING | False | 29.97601863621373 | 19.715959290130684 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 15.5 | 34.28811907383199 | MEDIUM |
| ALKT | 58.017 | CANDIDATE | NO_TRADE | DECAYING | 6.0796676718966935 | [14.68, 11.27, 5.34] | [7.18, 3.04, 16.75] | 1.569718950217338 | 3 | STABLE_3_OF_3 | [11, 13, 11] | [19, 5, 6] | [15, 13, 4] | [11, 2, 10] | 1.5666666666666667 | DISSIPATING | False | 5.344527493117024 | 10.73754230852547 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 23.5 | 16.918032286597075 | MEDIUM |
| LEN | 57.919 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.582510426823253 | [3.2, 8.58, 3.8] | [4.25, 23.79, 7.09] | 0.5362684983338827 | 1 | UNSTABLE | [3, 12, 9] | [12, 17, 2] | [3, 9, 12] | [11, 7, 14] | 0.7840909090909092 | DISSIPATING | False | 3.7997923709053305 | 7.431086133291924 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 30.0 | 12.389701607936932 | MEDIUM |
| NYAX | 57.736 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 4.4580781945826375 | [15.12, 4.46, 7.15] | [14.84, 4.03, 4.98] | 1.4367212833071388 | 2 | WATCH_2_OF_3 | [6, 7, 8] | [5, 5, 4] | [3, 10, 7] | [4, 8, 3] | 1.575 | DISSIPATING | False | 7.151517001065333 | 8.781094352138489 | TOO_SMALL | NO_TRADE | RISING | RISING | 16 | 12.709597450716391 | MEDIUM |
| WRBY | 57.212 | CANDIDATE | NO_TRADE | INSUFFICIENT | 6.556626960990131 | [7.79, 6.56, 3.69] | [11.01, 41.9, 8.87] | 0.595454056193725 | 2 | UNSTABLE | [14, 2, 8] | [8, 11, 7] | [8, 8, 8] | [6, 13, 9] | 0.9444444444444444 | DISSIPATING | False | 3.6898320778491867 | 12.386477957660057 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | INSUFFICIENT | 29.0 | 26.164478698982762 | MEDIUM |
| VRCA | 57.116 | CANDIDATE | NO_TRADE | STABLE_RANGE | 28.538283884065507 | [23.36, 11.8, 38.81] | [11.34, 7.63, 26.54] | 2.060266838419402 | 3 | STABLE_3_OF_3 | [9, 2, 5] | [6, 9, 5] | [3, 3, 10] | [10, 3, 11] | 0.5666666666666667 | STABLE_OR_MIXED | False | 38.808370895457166 | 14.903987558507477 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 23.5 | 30.586368396834917 | MEDIUM |
| TLN | 57.105 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 5.436387020548905 | [14.55, 3.57, 24.31] | [7.29, 22.28, 9.58] | 1.518093123081582 | 2 | WATCH_2_OF_3 | [7, 4, 13] | [3, 7, 7] | [2, 9, 2] | [6, 3, 11] | 0.6666666666666666 | STABLE_OR_MIXED | False | 24.31420061347167 | 11.058452884614146 | FADING | NO_TRADE | RISING | RISING | 18 | 16.55473669717868 | MEDIUM |
| SGML | 56.996 | CANDIDATE | NO_TRADE | DOWNTREND | 16.963229577794937 | [19.1, 8.08, 20.57] | [7.87, 11.21, 14.36] | 1.7026797436127938 | 3 | STABLE_3_OF_3 | [6, 5, 10] | [6, 3, 10] | [9, 5, 10] | [3, 11, 2] | 2.0 | DISSIPATING | False | 20.571422576904297 | 15.178011756996026 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24 | 26.29020632417295 | MEDIUM |
| DNA | 56.766 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.499347239312876 | [5.57, 23.06, 8.94] | [24.2, 3.89, 13.39] | 0.6676611477427021 | 3 | STABLE_3_OF_3 | [3, 9, 5] | [3, 10, 7] | [7, 6, 6] | [3, 11, 3] | 1.3571428571428572 | DISSIPATING | False | 8.939396380502473 | 16.165714914612504 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 20 | 27.279563867987545 | MEDIUM |
| GLSI | 56.248 | CANDIDATE | NO_TRADE | STABLE_RANGE | 16.84210048018693 | [49.56, 25.47, 9.46] | [13.88, 22.74, 12.76] | 1.8345778764764504 | 3 | STABLE_3_OF_3 | [7, 9, 10] | [7, 6, 7] | [7, 13, 5] | [4, 10, 7] | 1.1428571428571428 | STABLE_OR_MIXED | False | 9.460275849576938 | 16.454052223652415 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 21.5 | 28.485855851155463 | LOW |
| GFR | 55.650 | CANDIDATE | NO_TRADE | INSUFFICIENT | 21.714285441807334 | [6.36, 4.95, 41.42] | [14.36, 2.62, 21.29] | 0.4427697303378492 | 2 | WATCH_2_OF_3 | [6, 3, 22] | [16, 2, 18] | [10, 5, 10] | [7, 12, 11] | 0.6420454545454546 | DISSIPATING | False | 41.42335717200065 | 8.870584570976368 | WATCH | NO_TRADE | INSUFFICIENT | FALLING | 16.0 | 14.64788698341325 | MEDIUM |
| TRNS | 55.460 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.47302341043913 | [9.15, 20.02, 7.13] | [7.42, 9.97, 25.28] | 0.9172141874893422 | 3 | STABLE_3_OF_3 | [3, 15, 13] | [12, 6, 4] | [4, 11, 16] | [14, 4, 6] | 2.0 | DISSIPATING | False | 7.128003956015827 | 9.041245606856961 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 20 | 15.292279761170054 | LOW |
| PI | 55.153 | CANDIDATE | SELL | STABLE_RANGE | 21.02237760890646 | [11.62, 26.59, 21.02] | [4.77, 14.36, 8.85] | 2.3743771161561407 | 3 | STABLE_3_OF_3 | [8, 6, 11] | [2, 13, 8] | [11, 3, 7] | [3, 7, 10] | 1.0 | STABLE_OR_MIXED | False | 21.02237760890646 | 11.490709228005086 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 14 | 18.75585290622528 | LOW |
| COP | 55.043 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.09164775404737 | [23.08, 5.81, 6.42] | [17.25, 9.03, 3.25] | 0.7109837613560841 | 3 | STABLE_3_OF_3 | [26, 10, 12] | [14, 17, 7] | [28, 10, 15] | [16, 17, 6] | 0.8973214285714286 | STABLE_OR_MIXED | True | 6.422566062163604 | 8.828531160113036 | REVIEW | REVIEW | MIXED | MIXED | 32 | 11.959249158719153 | LOW |
| RITM | 54.897 | CANDIDATE | NO_TRADE | DOWNTREND | 7.168457739978695 | [11.8, 2.95, 12.36] | [3.1, 4.31, 12.56] | 2.7372346952507405 | 2 | WATCH_2_OF_3 | [16, 11, 8] | [23, 17, 14] | [24, 11, 6] | [30, 18, 3] | 0.6290849673202614 | STABLE_OR_MIXED | False | 12.355206739593093 | 7.741891994751566 | WATCH | NO_TRADE | FALLING | FALLING | 62 | 15.426681749574751 | LOW |
| SMP | 54.511 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.734633698810419 | [3.62, 3.73, 3.59] | [2.91, 26.84, 2.73] | 1.243712476589775 | 0 | UNSTABLE | [6, 5, 16] | [15, 27, 10] | [3, 7, 13] | [14, 18, 24] | 0.3944444444444445 | STABLE_OR_MIXED | False | 3.587557158251564 | 7.390945840523604 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 35.5 | 10.74892724482146 | MEDIUM |
| ASAN | 54.267 | CANDIDATE | NO_TRADE | IRREGULAR | 13.151926162682571 | [5.24, 13.15, 5.23] | [8.51, 20.88, 21.91] | 0.25113514951321103 | 3 | STABLE_3_OF_3 | [8, 16, 14] | [6, 10, 6] | [11, 14, 17] | [5, 3, 10] | 2.5666666666666664 | DISSIPATING | True | 5.234154622916409 | 14.211730679057782 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 28 | 21.948092190772357 | MEDIUM |
| NEWP | 54.172 | CANDIDATE | NO_TRADE | DOWNTREND | 18.458415397526963 | [6.34, 21.73, 6.22] | [14.46, 14.85, 7.66] | 0.4384674284386858 | 3 | STABLE_3_OF_3 | [4, 9, 12] | [12, 3, 6] | [4, 2, 14] | [14, 2, 7] | 1.0357142857142856 | DISSIPATING | False | 6.218905502143346 | 14.948154966986458 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 20 | 24.173546989109667 | LOW |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 1 of 71 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| COP | 55.043 | 7.09164775404737 | [23.08, 5.81, 6.42] | [17.25, 9.03, 3.25] | 0.7109837613560841 | 3 | [26, 10, 12] | [14, 17, 7] | [28, 10, 15] | [16, 17, 6] | 0.8973214285714286 | 8.828531160113036 |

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
    "observations": 471,
    "positive_net_pct": 46.07218683651805,
    "average_net_pct": -3.4244875576982383,
    "average_positive_pct": 6.93534616355916,
    "average_nonpositive_pct": -12.275211642394499,
    "benchmark_pairs": 471,
    "average_excess_pct": -0.356587960677765,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 2719,
    "positive_net_pct": 36.0794409709452,
    "average_net_pct": -3.8984418267718057,
    "average_positive_pct": 12.415621516065235,
    "average_nonpositive_pct": -13.106782528338636,
    "benchmark_pairs": 2719,
    "average_excess_pct": -0.6428355208442724,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 320,
    "positive_net_pct": 41.875,
    "average_net_pct": -3.2517307827055113,
    "average_positive_pct": 11.24862359270817,
    "average_nonpositive_pct": -13.698222644562684,
    "benchmark_pairs": 320,
    "average_excess_pct": -0.15856822016455335,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 329,
    "positive_net_pct": 44.07294832826748,
    "average_net_pct": -6.260814663012148,
    "average_positive_pct": 6.888422497824915,
    "average_nonpositive_pct": -16.622985251715267,
    "benchmark_pairs": 329,
    "average_excess_pct": -1.573756132087004,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1998,
    "positive_net_pct": 33.733733733733736,
    "average_net_pct": -5.554807154838487,
    "average_positive_pct": 14.554316271689402,
    "average_nonpositive_pct": -15.791626784354943,
    "benchmark_pairs": 1998,
    "average_excess_pct": -0.6116242878527974,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 231,
    "positive_net_pct": 38.52813852813853,
    "average_net_pct": -4.024330212912036,
    "average_positive_pct": 15.607782701878248,
    "average_nonpositive_pct": -16.328964363731316,
    "benchmark_pairs": 231,
    "average_excess_pct": 0.83097768389497,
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
- BOWN: ValueError: EMPTY_PROVIDER_RESPONSE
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
- MIMI: ValueError: EMPTY_PROVIDER_RESPONSE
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
- BEPC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- RACC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SPKL: ValueError: EMPTY_PROVIDER_RESPONSE
- ACH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LAWR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PULM: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RYET: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- HOWL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SVAQ: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- AFJK: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ASPC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BCCQ: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BDL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BRAG: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CET: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- FTRA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- IPVV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MERC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MHNC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MPV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SAGU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SKK: ValueError: EMPTY_PROVIDER_RESPONSE
- SOS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- TRIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- VRNS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- XPON: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
