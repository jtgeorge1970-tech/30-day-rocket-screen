# OFTS daily research

Market session: 2026-12-18
Selected: 218; refreshed: 126; refresh errors: 97
Qualified prediction cohorts saved: 45; current coverage: 126/218
Outcome counts: {'CORPORATE_ACTION_REVIEW': 140, 'INELIGIBLE_DATA': 7860, 'MATURE': 15764, 'MISSING_SESSIONS': 61, 'PENDING': 10765}
Cycle fingerprints saved: 90/218
Signal states: BUY=6, SELL=3, NO_TRADE=209
Cycle ledger: pending entries=0; open positions=32; closed trades=70; SPY pairs=70
Cycle-speed report card: READY; closed forward trades=70; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 12.565614419228925-66.33157654018521; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 8, '40_TO_49_999': 27, '50_TO_59_999': 47, '60_TO_69_999': 8, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=0; viability NO_TRADE=87
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=54; REVIEW=36; INSUFFICIENT=38
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| DLO | 66.332 | CANDIDATE | NO_TRADE | DOWNTREND | 3.7468759424581055 | [4.47, 2.54, 3.75] | [7.23, 3.45, 5.07] | 0.7395477310593447 | 0 | UNSTABLE | [3, 8, 2] | [3, 7, 3] | [8, 3, 3] | [8, 3, 2] | 1.0 | STABLE_OR_MIXED | False | 3.7468759424581055 | 6.7023868905611375 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | FALLING | 23.0 | 15.309933817568167 | MEDIUM |
| ASAN | 65.640 | CANDIDATE | NO_TRADE | IRREGULAR | 24.226808980432878 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [11, 14, 17] | [9, 5, 13] | 1.1111111111111112 | DISSIPATING | False | 13.151926162682571 | 15.015023006657135 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33 | 24.467612574741906 | HIGH |
| GAP | 63.351 | CANDIDATE | NO_TRADE | IRREGULAR | 17.73648947978034 | [8.0, 3.49, 26.02] | [5.69, 3.84, 5.48] | 1.459488873156669 | 2 | WATCH_2_OF_3 | [4, 3, 13] | [5, 9, 8] | [3, 9, 17] | [8, 9, 5] | 0.8125 | STABLE_OR_MIXED | False | 26.024476590671842 | 9.37891020835165 | WATCH | NO_TRADE | FALLING | MIXED | 31.5 | 18.69582692892934 | MEDIUM |
| TRNS | 62.397 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.14238472761752 | [25.28, 9.15, 20.02] | [5.38, 7.42, 9.97] | 2.6986292949909716 | 3 | STABLE_3_OF_3 | [4, 3, 15] | [9, 12, 6] | [4, 11, 16] | [14, 4, 6] | 1.1388888888888888 | STABLE_OR_MIXED | False | 20.017210246316928 | 9.492903278860632 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 33 | 18.635039410029545 | MEDIUM |
| TLN | 61.073 | CANDIDATE | BUY | STABLE_UPTREND | 5.436387020548905 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [2, 9, 2] | [6, 3, 11] | 0.6666666666666666 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.41473351171643 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 20 | 20.35840112770681 | MEDIUM |
| GLXY | 60.479 | CANDIDATE | NO_TRADE | DOWNTREND | 18.53568125181465 | [11.85, 9.78, 8.99] | [30.04, 15.35, 23.04] | 0.4247172297411883 | 3 | STABLE_3_OF_3 | [8, 5, 6] | [5, 4, 6] | [2, 9, 5] | [6, 3, 11] | 1.0166666666666666 | DISSIPATING | False | 8.989902804207194 | 14.79154092331765 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 27.5 | 32.00628895502275 | MEDIUM |
| SGML | 59.684 | CANDIDATE | NO_TRADE | DOWNTREND | 16.963229577794937 | [14.36, 19.1, 8.08] | [12.97, 7.87, 11.21] | 1.2807131560848177 | 3 | STABLE_3_OF_3 | [10, 6, 5] | [8, 6, 3] | [2, 9, 5] | [7, 3, 11] | 0.8571428571428572 | STABLE_OR_MIXED | False | 8.076924346607782 | 15.207984251904863 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.5 | 26.420078661121916 | MEDIUM |
| BOLT | 58.874 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.859160334822214 | [13.85, 9.86, 12.11] | [7.75, 59.18, 5.29] | 1.5625000349245972 | 3 | STABLE_3_OF_3 | [20, 9, 2] | [3, 4, 6] | [14, 13, 4] | [2, 3, 8] | 3.2916666666666665 | DISSIPATING | False | 12.1093730354914 | 11.059793860190481 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | RISING | 32 | 25.182485254867125 | HIGH |
| WRBY | 58.738 | CANDIDATE | NO_TRADE | INSUFFICIENT | 7.787067722877428 | [8.87, 7.79, 6.56] | [6.29, 11.01, 41.9] | 0.7071991572847357 | 3 | STABLE_3_OF_3 | [7, 14, 2] | [9, 8, 11] | [9, 8, 8] | [8, 6, 13] | 0.8888888888888888 | STABLE_OR_MIXED | False | 6.556626960990131 | 12.50974357880341 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 33.0 | 26.538326823170223 | HIGH |
| RMBS | 58.304 | CANDIDATE | NO_TRADE | IRREGULAR | 5.5655752924003155 | [14.06, 22.27, 5.57] | [6.28, 4.96, 22.5] | 2.2386496567033323 | 3 | STABLE_3_OF_3 | [8, 7, 4] | [5, 4, 6] | [2, 7, 4] | [6, 3, 11] | 1.0333333333333332 | STABLE_OR_MIXED | False | 5.5655752924003155 | 14.058899018205164 | FADING | NO_TRADE | MIXED | FALLING | 27 | 24.009523490473924 | MEDIUM |
| YARW | 58.056 | CANDIDATE | NO_TRADE | DOWNTREND | 9.393064858397281 | [3.83, 6.19, 9.39] | [44.34, 47.75, 9.48] | 0.13958424050055102 | 2 | WATCH_2_OF_3 | [3, 2, 4] | [12, 10, 3] | [2, 3, 3] | [11, 6, 3] | 0.4 | DISSIPATING | False | 9.393064858397281 | 13.93562310033718 | WATCH | NO_TRADE | FALLING | FALLING | 36.5 | 45.79439252336449 | MEDIUM |
| WYFI | 57.339 | CANDIDATE | NO_TRADE | STABLE_RANGE | 25.469164742343864 | [13.25, 16.22, 72.15] | [24.68, 13.28, 22.69] | 0.7148008545355105 | 3 | STABLE_3_OF_3 | [2, 8, 7] | [24, 4, 4] | [8, 3, 10] | [5, 3, 3] | 2.208333333333333 | DISSIPATING | False | 72.15383969820464 | 19.64966465723202 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 16 | 34.65308544466677 | MEDIUM |
| FLNT | 57.309 | CANDIDATE | BUY | STABLE_RANGE | 27.07774759513636 | [9.62, 15.48, 30.15] | [3.88, 5.99, 47.69] | 2.5832068564630655 | 3 | STABLE_3_OF_3 | [6, 4, 12] | [7, 8, 20] | [2, 12, 7] | [6, 6, 22] | 0.9583333333333334 | STABLE_OR_MIXED | False | 30.147056052119716 | 16.36819621470156 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 34 | 27.456837759204532 | LOW |
| CRGY | 57.011 | CANDIDATE | BUY | DOWNTREND | 13.943891058917634 | [6.53, 10.38, 7.96] | [5.66, 3.16, 10.07] | 1.4051544802750513 | 3 | STABLE_3_OF_3 | [10, 10, 12] | [8, 5, 3] | [12, 10, 15] | [8, 4, 5] | 2.2 | DISSIPATING | True | 7.957813033755867 | 9.751933638534787 | DISSIPATING | NO_TRADE | FALLING | FALLING | 30 | 18.042627787811938 | MEDIUM |
| RITM | 56.903 | CANDIDATE | BUY | DOWNTREND | 7.168457739978695 | [12.56, 11.8, 2.95] | [4.43, 3.1, 4.31] | 2.7372346952507405 | 2 | UNSTABLE | [14, 16, 11] | [11, 23, 17] | [24, 11, 6] | [30, 18, 3] | 0.7173202614379085 | STABLE_OR_MIXED | False | 2.9520266634666337 | 7.438129095921073 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | FALLING | 75 | 15.426681749574751 | MEDIUM |
| MNKD | 56.824 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.983454201594798 | [29.28, 12.5, 12.21] | [5.32, 20.06, 5.63] | 2.2205873655024364 | 3 | STABLE_3_OF_3 | [14, 4, 17] | [13, 17, 10] | [14, 11, 14] | [18, 14, 2] | 1.0384615384615383 | STABLE_OR_MIXED | False | 12.2077994460019 | 12.535357139523969 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 28 | 19.219942776876927 | MEDIUM |
| BMY | 56.635 | CANDIDATE | NO_TRADE | STABLE_RANGE | 11.210142412966672 | [7.09, 5.98, 11.21] | [4.0, 4.46, 6.88] | 1.5877089771589428 | 3 | STABLE_3_OF_3 | [5, 9, 21] | [11, 16, 13] | [7, 16, 18] | [23, 14, 4] | 0.9175824175824175 | STABLE_OR_MIXED | False | 11.210142412966672 | 6.369368277347395 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 34.5 | 11.05610085304438 | MEDIUM |
| LEN | 56.587 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.582510426823253 | [3.2, 8.58, 3.8] | [4.25, 23.79, 7.09] | 0.5362684983338827 | 1 | UNSTABLE | [3, 12, 9] | [12, 17, 2] | [3, 9, 12] | [11, 7, 14] | 0.7840909090909092 | DISSIPATING | False | 3.7997923709053305 | 7.777894544352345 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 31 | 12.081972389679846 | MEDIUM |
| WULF | 56.322 | CANDIDATE | NO_TRADE | DOWNTREND | 19.142418986793363 | [10.76, 30.47, 5.97] | [18.55, 14.53, 32.54] | 0.5800914182546828 | 3 | STABLE_3_OF_3 | [8, 6, 5] | [5, 4, 6] | [2, 9, 4] | [7, 3, 11] | 0.8857142857142857 | DISSIPATING | False | 5.965900906559507 | 14.040362249097763 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 20.0 | 25.115964014942293 | LOW |
| CD | 55.819 | CANDIDATE | SELL | STABLE_RANGE | 29.94791361076441 | [16.23, 29.95, 48.31] | [5.83, 9.84, 54.74] | 3.0447055090577675 | 3 | STABLE_3_OF_3 | [4, 4, 7] | [3, 7, 4] | [3, 6, 4] | [3, 7, 3] | 1.1666666666666665 | STABLE_OR_MIXED | False | 48.31461501895093 | 20.337615698125386 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 14 | 35.042419048053254 | MEDIUM |
| DEC | 55.088 | CANDIDATE | NO_TRADE | DOWNTREND | 5.891236755703644 | [8.98, 7.64, 2.89] | [11.14, 2.77, 3.16] | 2.418355785997633 | 2 | UNSTABLE | [15, 11, 6] | [27, 3, 5] | [11, 9, 7] | [11, 4, 12] | 1.5090909090909093 | DISSIPATING | False | 2.8892428216299226 | 7.664957593792521 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | FALLING | 24.0 | 12.587413753330612 | LOW |
| GLSI | 55.085 | CANDIDATE | NO_TRADE | STABLE_RANGE | 25.46973437880462 | [49.56, 25.47, 9.46] | [13.88, 22.74, 12.76] | 1.8345778764764504 | 3 | STABLE_3_OF_3 | [7, 9, 10] | [7, 6, 7] | [7, 7, 13] | [6, 4, 10] | 1.2261904761904763 | STABLE_OR_MIXED | False | 9.460275849576938 | 17.823863895298523 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 21.5 | 28.485855851155463 | LOW |
| DNA | 55.017 | CANDIDATE | BUY | STABLE_RANGE | 13.89914020337779 | [3.89, 13.39, 5.57] | [37.18, 18.27, 24.2] | 0.23025482697169786 | 2 | WATCH_2_OF_3 | [10, 7, 3] | [13, 5, 3] | [3, 7, 6] | [7, 3, 11] | 1.1285714285714286 | DISSIPATING | False | 5.571426664079948 | 16.040163533836726 | WATCH | NO_TRADE | FALLING | MIXED | 20 | 27.386773102125556 | MEDIUM |
| PCTY | 55.006 | CANDIDATE | NO_TRADE | INSUFFICIENT | 4.587210473970149 | [8.78, 4.59, 7.3] | [4.45, 24.95, 3.38] | 1.6383577279799761 | 2 | WATCH_2_OF_3 | [10, 8, 7] | [9, 28, 7] | [5, 10, 7] | [18, 12, 22] | 0.6388888888888888 | STABLE_OR_MIXED | False | 7.297778481155048 | 7.9099359282961395 | TOO_SMALL | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 59.0 | 18.760711999600876 | MEDIUM |
| UFPI | 54.836 | CANDIDATE | NO_TRADE | INSUFFICIENT | 5.238327654514152 | [10.23, 3.43, 10.25] | [2.76, 4.82, 12.81] | 2.1209590126984583 | 2 | WATCH_2_OF_3 | [9, 3, 13] | [18, 5, 22] | [13, 7, 7] | [16, 6, 15] | 0.48333333333333334 | STABLE_OR_MIXED | False | 10.25149826578109 | 7.773321667845103 | TOO_SMALL | NO_TRADE | MIXED | INSUFFICIENT | 34.0 | 10.71583251674536 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 0 of 66 scored CANDIDATE names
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
    "observations": 507,
    "positive_net_pct": 42.998027613412226,
    "average_net_pct": -2.345193543484592,
    "average_positive_pct": 5.283959448061307,
    "average_nonpositive_pct": -8.100056353716438,
    "benchmark_pairs": 507,
    "average_excess_pct": -0.2894057837631807,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 2870,
    "positive_net_pct": 39.825783972125436,
    "average_net_pct": -1.8482331942341255,
    "average_positive_pct": 9.225650380137413,
    "average_nonpositive_pct": -9.177387175419243,
    "benchmark_pairs": 2870,
    "average_excess_pct": 0.4777162183829804,
    "worst_adverse_excursion_pct": -90.10638271901553
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 332,
    "positive_net_pct": 47.28915662650602,
    "average_net_pct": -1.4727362834816302,
    "average_positive_pct": 7.29481450880922,
    "average_nonpositive_pct": -9.338481851422573,
    "benchmark_pairs": 332,
    "average_excess_pct": 0.47841093338018165,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 363,
    "positive_net_pct": 44.62809917355372,
    "average_net_pct": -4.218957761142671,
    "average_positive_pct": 7.151074753646937,
    "average_nonpositive_pct": -13.382864564107416,
    "benchmark_pairs": 363,
    "average_excess_pct": 0.08459742453211508,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 2143,
    "positive_net_pct": 35.93093793747084,
    "average_net_pct": -4.102775121098992,
    "average_positive_pct": 13.156569793852519,
    "average_nonpositive_pct": -13.782087272965459,
    "benchmark_pairs": 2143,
    "average_excess_pct": 0.2073673143152343,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 248,
    "positive_net_pct": 40.32258064516129,
    "average_net_pct": -3.40584149947029,
    "average_positive_pct": 11.777020144640737,
    "average_nonpositive_pct": -13.664531799545307,
    "benchmark_pairs": 248,
    "average_excess_pct": 0.9053976165479779,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 216,
    "positive_net_pct": 43.05555555555556,
    "average_net_pct": -7.551603685003624,
    "average_positive_pct": 6.642969336725076,
    "average_nonpositive_pct": -18.28408572582289,
    "benchmark_pairs": 216,
    "average_excess_pct": -1.571045427842407,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1400,
    "positive_net_pct": 35.57142857142857,
    "average_net_pct": -5.341924097914475,
    "average_positive_pct": 15.460301080892696,
    "average_nonpositive_pct": -16.826966380670537,
    "benchmark_pairs": 1400,
    "average_excess_pct": 0.776105720985066,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 159,
    "positive_net_pct": 40.25157232704402,
    "average_net_pct": -6.15207694138608,
    "average_positive_pct": 12.203984318864729,
    "average_nonpositive_pct": -18.518265579870846,
    "benchmark_pairs": 159,
    "average_excess_pct": -0.060069625984846185,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
- NXTC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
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
- MGPI: ValueError: EMPTY_PROVIDER_RESPONSE
- ITGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- VSME: ValueError: EMPTY_PROVIDER_RESPONSE
- IBO: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KAZR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KNRX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LXFR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SSTI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ARI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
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
- FULC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- JACS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- RPID: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GWH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SLE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CCHH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- AYTU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- IRDM: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RDIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SST: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
