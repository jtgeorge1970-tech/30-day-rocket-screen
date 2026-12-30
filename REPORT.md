# OFTS daily research

Market session: 2026-12-29
Selected: 234; refreshed: 122; refresh errors: 127
Qualified prediction cohorts saved: 45; current coverage: 122/234
Outcome counts: {'CORPORATE_ACTION_REVIEW': 167, 'INELIGIBLE_DATA': 7860, 'MATURE': 17771, 'MISSING_SESSIONS': 79, 'PENDING': 8713}
Cycle fingerprints saved: 91/234
Signal states: BUY=1, SELL=1, NO_TRADE=232
Cycle ledger: pending entries=0; open positions=32; closed trades=70; SPY pairs=70
Cycle-speed report card: READY; closed forward trades=70; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 11.003739728346606-62.744600164738316; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 13, '40_TO_49_999': 27, '50_TO_59_999': 46, '60_TO_69_999': 5, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=1; viability NO_TRADE=90
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=56; REVIEW=35; INSUFFICIENT=45
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| Q | 62.745 | CANDIDATE | NO_TRADE | STABLE_RANGE | 3.3135688235212624 | [12.24, 2.76, 13.14] | [3.05, 15.02, 10.83] | 1.1297192893567896 | 2 | WATCH_2_OF_3 | [7, 6, 4] | [4, 6, 8] | [3, 10, 3] | [7, 3, 11] | 0.7142857142857143 | STABLE_OR_MIXED | False | 13.143803057477466 | 9.241341359989006 | TOO_SMALL | NO_TRADE | MIXED | FALLING | 18 | 15.558687260850146 | LOW |
| ALKT | 61.486 | CANDIDATE | NO_TRADE | DECAYING | 6.0796676718966935 | [14.68, 11.27, 5.34] | [9.97, 7.18, 16.75] | 1.1301276186000886 | 3 | STABLE_3_OF_3 | [11, 13, 11] | [5, 19, 11] | [15, 13, 4] | [14, 13, 10] | 1.0 | STABLE_OR_MIXED | False | 5.344527493117024 | 11.265820631056167 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 27.0 | 19.540231696270084 | MEDIUM |
| TLN | 61.154 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 5.436387020548905 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [2, 9, 2] | [6, 3, 11] | 0.6666666666666666 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.398870009019252 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 20 | 20.35840112770681 | MEDIUM |
| BE | 60.049 | CANDIDATE | NO_TRADE | STABLE_RANGE | 23.627368130379466 | [18.09, 48.62, 23.63] | [9.05, 15.74, 12.97] | 1.8216158002324032 | 3 | STABLE_3_OF_3 | [8, 5, 16] | [4, 4, 2] | [8, 3, 11] | [6, 3, 3] | 2.333333333333333 | DISSIPATING | False | 23.627368130379466 | 15.686269860877998 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 17 | 27.785201402745912 | MEDIUM |
| ESNT | 59.920 | CANDIDATE | NO_TRADE | INSUFFICIENT | 4.004832680236237 | [3.71, 3.73, 2.96] | [9.81, 6.74, 8.31] | 0.4459791677791262 | 0 | UNSTABLE | [3, 12, 6] | [24, 8, 11] | [9, 9, 8] | [8, 7, 12] | 0.8352272727272727 | DISSIPATING | False | 2.9596993932097027 | 6.781364440190682 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 53 | 12.430741413416257 | HIGH |
| WNC | 59.433 | CANDIDATE | NO_TRADE | DOWNTREND | 21.24873707785746 | [10.27, 4.24, 21.25] | [11.27, 13.87, 12.72] | 0.8067876886737142 | 2 | WATCH_2_OF_3 | [10, 5, 13] | [14, 5, 18] | [7, 3, 17] | [4, 13, 14] | 0.6263736263736264 | STABLE_OR_MIXED | False | 21.24873707785746 | 12.836480752109273 | WATCH | NO_TRADE | FALLING | FALLING | 44.5 | 23.23492206007853 | MEDIUM |
| GLXY | 59.393 | CANDIDATE | NO_TRADE | DOWNTREND | 12.040444906594704 | [8.99, 23.78, 11.81] | [23.04, 11.85, 9.78] | 0.9961111805665209 | 3 | STABLE_3_OF_3 | [6, 7, 4] | [6, 8, 5] | [9, 5, 5] | [3, 11, 2] | 1.3333333333333335 | STABLE_OR_MIXED | False | 11.807734069751952 | 14.983032201744907 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 27.5 | 32.00628895502275 | MEDIUM |
| WYFI | 58.903 | CANDIDATE | NO_TRADE | STABLE_RANGE | 29.97601863621373 | [16.22, 72.15, 29.98] | [13.28, 22.69, 13.25] | 2.2567320547748015 | 3 | STABLE_3_OF_3 | [8, 7, 11] | [4, 4, 2] | [8, 3, 10] | [5, 3, 3] | 2.333333333333333 | DISSIPATING | False | 29.97601863621373 | 19.5179403347134 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 15.5 | 34.28811907383199 | MEDIUM |
| YARW | 58.755 | CANDIDATE | NO_TRADE | DOWNTREND | 10.691821719821949 | [9.39, 10.69, 8.33] | [9.48, 3.83, 6.19] | 1.5177233984129148 | 3 | STABLE_3_OF_3 | [4, 3, 4] | [3, 3, 2] | [3, 3, 4] | [6, 3, 2] | 1.1666666666666665 | STABLE_OR_MIXED | False | 8.333328959826991 | 14.05158835683868 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 36.5 | 44.85373798163754 | MEDIUM |
| TRNS | 58.504 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.47302341043913 | [9.15, 20.02, 7.13] | [7.42, 9.97, 25.28] | 0.9172141874893422 | 3 | STABLE_3_OF_3 | [3, 15, 13] | [12, 6, 4] | [4, 11, 16] | [14, 4, 6] | 2.0 | DISSIPATING | False | 7.128003956015827 | 8.941486384071 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 28.0 | 15.751826154054527 | MEDIUM |
| WFG | 58.473 | CANDIDATE | NO_TRADE | STABLE_RANGE | 10.209347791769375 | [10.58, 5.92, 11.9] | [13.25, 5.7, 12.03] | 0.879920663540136 | 3 | STABLE_3_OF_3 | [24, 7, 16] | [8, 8, 23] | [24, 20, 12] | [7, 13, 10] | 2.0 | DISSIPATING | False | 11.897158878976066 | 7.937463180683988 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 31.5 | 11.108013525512582 | MEDIUM |
| DNLI | 58.473 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.699239362043819 | [3.09, 28.33, 7.7] | [2.63, 7.5, 13.85] | 1.0271487970524855 | 2 | WATCH_2_OF_3 | [3, 17, 8] | [4, 3, 11] | [9, 8, 14] | [4, 2, 5] | 2.125 | DISSIPATING | False | 7.699239362043819 | 9.206831077702569 | WATCH | NO_TRADE | MIXED | MIXED | 17 | 15.371976090483379 | LOW |
| WRBY | 58.303 | CANDIDATE | NO_TRADE | INSUFFICIENT | 6.556626960990131 | [7.79, 6.56, 3.69] | [11.01, 41.9, 8.87] | 0.595454056193725 | 2 | UNSTABLE | [14, 2, 8] | [8, 11, 7] | [8, 8, 8] | [6, 13, 9] | 0.9444444444444444 | DISSIPATING | False | 3.6898320778491867 | 12.275140264331988 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | INSUFFICIENT | 29.0 | 26.164478698982762 | MEDIUM |
| CNXC | 58.284 | CANDIDATE | NO_TRADE | STABLE_RANGE | 23.844536391057236 | [34.47, 12.99, 23.84] | [8.56, 3.85, 8.98] | 2.7852194737316354 | 3 | STABLE_3_OF_3 | [10, 14, 11] | [7, 2, 3] | [16, 12, 18] | [3, 2, 4] | 4.5 | DISSIPATING | True | 23.844536391057236 | 12.952186564572212 | DISSIPATING | NO_TRADE | MIXED | FALLING | 25 | 23.667536811288862 | LOW |
| BIRK | 57.521 | CANDIDATE | NO_TRADE | IRREGULAR | 18.784064866166904 | [3.5, 8.42, 18.78] | [10.74, 4.21, 22.57] | 0.784212452513646 | 2 | WATCH_2_OF_3 | [7, 6, 19] | [14, 5, 12] | [14, 3, 16] | [11, 15, 5] | 0.928030303030303 | STABLE_OR_MIXED | False | 18.784064866166904 | 11.245646764498073 | WATCH | NO_TRADE | MIXED | MIXED | 44 | 22.200168718156796 | MEDIUM |
| ASAN | 57.448 | CANDIDATE | NO_TRADE | IRREGULAR | 13.151926162682571 | [5.24, 13.15, 5.23] | [4.3, 26.61, 21.91] | 0.23938436435494395 | 3 | STABLE_3_OF_3 | [8, 16, 14] | [4, 16, 6] | [11, 14, 17] | [9, 5, 13] | 1.9444444444444446 | DISSIPATING | True | 5.234154622916409 | 14.72460290914723 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 33 | 22.30797789781989 | MEDIUM |
| DNA | 57.446 | CANDIDATE | NO_TRADE | STABLE_RANGE | 16.102842743167432 | [13.39, 5.57, 23.06] | [18.27, 24.2, 3.89] | 0.7326828335128797 | 3 | STABLE_3_OF_3 | [7, 3, 9] | [5, 3, 10] | [7, 6, 6] | [3, 11, 3] | 1.7 | DISSIPATING | False | 23.064521760772028 | 16.305371349812727 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 20 | 27.279563867987545 | MEDIUM |
| SGML | 57.047 | CANDIDATE | NO_TRADE | DOWNTREND | 16.963229577794937 | [19.1, 8.08, 20.57] | [7.87, 11.21, 14.36] | 1.7026797436127938 | 3 | STABLE_3_OF_3 | [6, 5, 10] | [6, 3, 10] | [2, 9, 5] | [7, 3, 11] | 0.8571428571428572 | STABLE_OR_MIXED | False | 20.571422576904297 | 15.233362105170508 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24 | 26.29020632417295 | MEDIUM |
| GLSI | 56.310 | CANDIDATE | NO_TRADE | STABLE_RANGE | 16.84210048018693 | [49.56, 25.47, 9.46] | [13.88, 22.74, 12.76] | 1.8345778764764504 | 3 | STABLE_3_OF_3 | [7, 9, 10] | [7, 6, 7] | [7, 13, 5] | [4, 10, 7] | 1.1428571428571428 | STABLE_OR_MIXED | False | 9.460275849576938 | 16.652625873892706 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 21.5 | 28.485855851155463 | LOW |
| RDDT | 56.065 | CANDIDATE | NO_TRADE | DOWNTREND | 15.785773973581364 | [12.63, 15.79, 23.46] | [12.28, 7.24, 12.0] | 1.315047727508123 | 3 | STABLE_3_OF_3 | [5, 13, 16] | [15, 3, 14] | [3, 11, 13] | [8, 10, 13] | 1.0142857142857142 | STABLE_OR_MIXED | False | 23.460225865002627 | 11.518199983583573 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 20 | 18.767799496188317 | LOW |
| VFS | 55.278 | CANDIDATE | NO_TRADE | INSUFFICIENT | 10.689652847761844 | [10.2, 11.81, 10.69] | [6.47, 19.86, 5.4] | 1.6527854097909798 | 3 | STABLE_3_OF_3 | [15, 7, 13] | [18, 10, 4] | [14, 5, 8] | [24, 4, 9] | 1.0944444444444446 | STABLE_OR_MIXED | False | 10.689652847761844 | 10.816122289834388 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 36 | 15.958972833095448 | MEDIUM |
| BOLT | 55.128 | CANDIDATE | SELL | INSUFFICIENT | 11.933797388394352 | [9.86, 12.11, 5.84] | [59.18, 5.29, 13.85] | 0.7118890296244044 | 3 | STABLE_3_OF_3 | [9, 2, 5] | [4, 6, 20] | [13, 4, 4] | [3, 8, 14] | 0.6666666666666667 | STABLE_OR_MIXED | False | 5.8358078399955104 | 11.052616408280139 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 34.5 | 25.806458559542577 | MEDIUM |
| RITM | 55.099 | CANDIDATE | NO_TRADE | DOWNTREND | 7.168457739978695 | [12.56, 11.8, 2.95] | [4.43, 3.1, 4.31] | 2.7372346952507405 | 2 | UNSTABLE | [14, 16, 11] | [11, 23, 17] | [24, 11, 6] | [30, 18, 3] | 0.7173202614379085 | STABLE_OR_MIXED | False | 2.9520266634666337 | 7.588114836590182 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | FALLING | 62 | 15.426681749574751 | LOW |
| LEN | 55.061 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.582510426823253 | [3.2, 8.58, 3.8] | [4.25, 23.79, 7.09] | 0.5362684983338827 | 1 | UNSTABLE | [3, 12, 9] | [12, 17, 2] | [3, 9, 12] | [11, 7, 14] | 0.7840909090909092 | DISSIPATING | False | 3.7997923709053305 | 7.431086133291924 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 32.0 | 12.389701607936932 | MEDIUM |
| CGNX | 54.917 | CANDIDATE | NO_TRADE | STABLE_RANGE | 12.447415710323995 | [9.27, 12.52, 9.72] | [8.0, 3.49, 8.88] | 1.2142283087188468 | 3 | STABLE_3_OF_3 | [8, 5, 14] | [6, 3, 6] | [11, 2, 13] | [4, 6, 4] | 2.0416666666666665 | DISSIPATING | False | 9.718280572102934 | 9.656225480121375 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 17 | 13.550698081419434 | LOW |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 1 of 67 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| CTSH | 46.922 | 15.374210101414532 | [29.17, 6.43, 17.24] | [14.18, 10.14, 7.28] | 1.7010012297469743 | 3 | [15, 10, 20] | [15, 6, 13] | [16, 15, 18] | [16, 13, 7] | 1.1923076923076923 | 10.299270652289488 |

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
    "observations": 447,
    "positive_net_pct": 46.5324384787472,
    "average_net_pct": -3.2737413801196746,
    "average_positive_pct": 7.110716661938114,
    "average_nonpositive_pct": -12.311261349776643,
    "benchmark_pairs": 447,
    "average_excess_pct": -0.11554121726922892,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 2565,
    "positive_net_pct": 36.88109161793372,
    "average_net_pct": -3.757033087158838,
    "average_positive_pct": 12.567488752593967,
    "average_nonpositive_pct": -13.29563571866357,
    "benchmark_pairs": 2565,
    "average_excess_pct": -0.39217510914967274,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 307,
    "positive_net_pct": 42.99674267100977,
    "average_net_pct": -2.822676282158302,
    "average_positive_pct": 11.298348222298742,
    "average_nonpositive_pct": -13.473963336948758,
    "benchmark_pairs": 307,
    "average_excess_pct": 0.3413959722211961,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 301,
    "positive_net_pct": 42.524916943521596,
    "average_net_pct": -6.8348815777006005,
    "average_positive_pct": 6.68418752007548,
    "average_nonpositive_pct": -16.83742981189331,
    "benchmark_pairs": 301,
    "average_excess_pct": -1.8483348178625527,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1854,
    "positive_net_pct": 33.926645091693636,
    "average_net_pct": -5.687512628131585,
    "average_positive_pct": 14.557272370669265,
    "average_nonpositive_pct": -16.082589986699528,
    "benchmark_pairs": 1854,
    "average_excess_pct": -0.47548560749306806,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 208,
    "positive_net_pct": 37.01923076923077,
    "average_net_pct": -5.109784178939187,
    "average_positive_pct": 14.467132305004256,
    "average_nonpositive_pct": -16.61682669240214,
    "benchmark_pairs": 208,
    "average_excess_pct": 0.12068191668615715,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
- NXTC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KVUE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- HTCO: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- KTTA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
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
- BCCQ: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BDL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BOXL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- CPAC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- FFAI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SPLIT_REQUIRES_DAILY_ACTION_AUDIT
- GCDT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- HOWL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- MCI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MHNC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- NMI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RDIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SVAQ: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- VRNS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- WHG: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
