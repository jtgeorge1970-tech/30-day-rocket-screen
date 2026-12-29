# OFTS daily research

Market session: 2026-12-28
Selected: 231; refreshed: 123; refresh errors: 126
Qualified prediction cohorts saved: 45; current coverage: 123/231
Outcome counts: {'CORPORATE_ACTION_REVIEW': 164, 'INELIGIBLE_DATA': 7860, 'MATURE': 17536, 'MISSING_SESSIONS': 75, 'PENDING': 8955}
Cycle fingerprints saved: 91/231
Signal states: BUY=0, SELL=2, NO_TRADE=229
Cycle ledger: pending entries=0; open positions=32; closed trades=70; SPY pairs=70
Cycle-speed report card: READY; closed forward trades=70; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 11.353873351982907-63.58630348345277; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 12, '40_TO_49_999': 30, '50_TO_59_999': 43, '60_TO_69_999': 6, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=0; viability NO_TRADE=91
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=51; REVIEW=40; INSUFFICIENT=41
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| GNRC | 62.157 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.37127853353291 | [18.36, 4.3, 14.46] | [6.72, 10.68, 5.97] | 2.150911365637222 | 2 | WATCH_2_OF_3 | [7, 4, 7] | [2, 5, 3] | [9, 2, 8] | [4, 4, 2] | 2.166666666666667 | DISSIPATING | False | 14.459313285408948 | 10.553008485266671 | WATCH | NO_TRADE | MIXED | MIXED | 33.5 | 19.562111280121197 | MEDIUM |
| PBH | 61.659 | CANDIDATE | NO_TRADE | INSUFFICIENT | 6.657908291034831 | [21.2, 5.62, 6.66] | [11.5, 3.21, 12.43] | 0.5787858052639522 | 3 | STABLE_3_OF_3 | [15, 6, 6] | [14, 4, 9] | [16, 7, 4] | [14, 4, 8] | 0.7708333333333333 | DISSIPATING | False | 6.657908291034831 | 8.155957520648156 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 66.0 | 20.590621797723884 | MEDIUM |
| ALKT | 61.558 | CANDIDATE | NO_TRADE | DECAYING | 6.0796676718966935 | [14.68, 11.27, 5.34] | [9.97, 7.18, 16.75] | 1.1301276186000886 | 3 | STABLE_3_OF_3 | [11, 13, 11] | [5, 19, 11] | [15, 13, 4] | [14, 13, 10] | 1.0 | STABLE_OR_MIXED | False | 5.344527493117024 | 11.443840205803022 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 27.0 | 19.540231696270084 | MEDIUM |
| TLN | 61.165 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 5.436387020548905 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [2, 9, 2] | [6, 3, 11] | 0.6666666666666666 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.398870009019252 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 20 | 20.35840112770681 | MEDIUM |
| ESNT | 59.918 | CANDIDATE | NO_TRADE | INSUFFICIENT | 4.004832680236237 | [3.71, 3.73, 2.96] | [9.81, 6.74, 8.31] | 0.4459791677791262 | 0 | UNSTABLE | [3, 12, 6] | [24, 8, 11] | [9, 9, 8] | [8, 7, 12] | 0.8352272727272727 | DISSIPATING | False | 2.9596993932097027 | 6.786186011327691 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 53 | 12.430741413416257 | HIGH |
| GAP | 59.829 | CANDIDATE | NO_TRADE | IRREGULAR | 17.73648947978034 | [2.53, 26.02, 3.18] | [5.48, 8.0, 3.49] | 0.5803855937937848 | 1 | UNSTABLE | [7, 6, 15] | [8, 4, 3] | [7, 2, 17] | [9, 5, 3] | 1.575 | DISSIPATING | False | 3.1827559230128255 | 8.747508525209867 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | MIXED | 23.5 | 16.54427640093935 | MEDIUM |
| VMET | 59.815 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.783098617803582 | [13.29, 22.19, 3.15] | [3.06, 6.11, 8.97] | 2.174407958258589 | 2 | UNSTABLE | [8, 17, 4] | [13, 8, 5] | [15, 11, 6] | [8, 6, 6] | 1.4166666666666665 | STABLE_OR_MIXED | False | 3.1454753278958414 | 12.0334463937294 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | INSUFFICIENT | 16.0 | 20.276495225036363 | MEDIUM |
| GLXY | 59.465 | CANDIDATE | NO_TRADE | DOWNTREND | 18.53568125181465 | [9.78, 8.99, 23.78] | [15.35, 23.04, 11.85] | 0.6372411585675571 | 3 | STABLE_3_OF_3 | [5, 6, 7] | [4, 6, 8] | [9, 5, 5] | [3, 11, 2] | 1.3333333333333335 | DISSIPATING | False | 23.777021179273095 | 14.884854951192825 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 27.5 | 32.00628895502275 | MEDIUM |
| CXDO | 59.444 | CANDIDATE | SELL | INSUFFICIENT | 7.311820833927674 | [13.71, 13.26, 7.31] | [2.77, 5.56, 8.17] | 2.3860458506945292 | 3 | STABLE_3_OF_3 | [24, 28, 7] | [3, 5, 29] | [23, 25, 16] | [6, 2, 25] | 4.316666666666666 | DISSIPATING | False | 7.311820833927674 | 9.683719658524325 | CYCLE_TIMING | NO_TRADE | FALLING | INSUFFICIENT | 30.5 | 21.847510417178672 | MEDIUM |
| WYFI | 59.018 | CANDIDATE | NO_TRADE | STABLE_RANGE | 29.97601863621373 | [16.22, 72.15, 29.98] | [13.28, 22.69, 13.25] | 2.2567320547748015 | 3 | STABLE_3_OF_3 | [8, 7, 11] | [4, 4, 2] | [8, 3, 10] | [5, 3, 3] | 2.333333333333333 | DISSIPATING | False | 29.97601863621373 | 19.552665206563614 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 15.5 | 34.28811907383199 | MEDIUM |
| YARW | 58.703 | CANDIDATE | NO_TRADE | DOWNTREND | 10.691821719821949 | [9.39, 10.69, 8.33] | [9.48, 3.83, 6.19] | 1.5177233984129148 | 3 | STABLE_3_OF_3 | [4, 3, 4] | [3, 3, 2] | [3, 3, 4] | [6, 3, 2] | 1.1666666666666665 | STABLE_OR_MIXED | False | 8.333328959826991 | 14.076579762949914 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 36.5 | 44.85373798163754 | MEDIUM |
| BOLT | 58.655 | CANDIDATE | NO_TRADE | INSUFFICIENT | 11.933797388394352 | [13.85, 9.86, 12.11] | [7.75, 59.18, 5.29] | 1.5625000349245972 | 3 | STABLE_3_OF_3 | [20, 9, 2] | [3, 4, 6] | [13, 4, 4] | [3, 8, 14] | 1.375 | STABLE_OR_MIXED | False | 12.1093730354914 | 11.123113821365067 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | RISING | 32 | 25.182485254867125 | HIGH |
| TRNS | 58.478 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.47302341043913 | [9.15, 20.02, 7.13] | [7.42, 9.97, 25.28] | 0.9172141874893422 | 3 | STABLE_3_OF_3 | [3, 15, 13] | [12, 6, 4] | [4, 11, 16] | [14, 4, 6] | 2.0 | DISSIPATING | False | 7.128003956015827 | 8.944707779553434 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 28.0 | 15.751826154054527 | MEDIUM |
| WRBY | 58.297 | CANDIDATE | NO_TRADE | INSUFFICIENT | 6.556626960990131 | [7.79, 6.56, 3.69] | [11.01, 41.9, 8.87] | 0.595454056193725 | 2 | UNSTABLE | [14, 2, 8] | [8, 11, 7] | [8, 8, 8] | [6, 13, 9] | 0.9444444444444444 | DISSIPATING | False | 3.6898320778491867 | 12.347379851614386 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | INSUFFICIENT | 29.0 | 26.164478698982762 | MEDIUM |
| NVAX | 58.122 | CANDIDATE | NO_TRADE | DOWNTREND | 8.069163374096956 | [11.35, 12.32, 8.07] | [5.64, 11.38, 11.75] | 0.997075786459984 | 3 | STABLE_3_OF_3 | [3, 15, 12] | [5, 7, 4] | [11, 17, 2] | [5, 5, 3] | 2.3 | DISSIPATING | False | 8.069163374096956 | 13.411136684023802 | FADING | NO_TRADE | FALLING | FALLING | 18 | 21.450853291899946 | MEDIUM |
| DNLI | 58.031 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.699239362043819 | [3.09, 28.33, 7.7] | [2.63, 7.5, 13.85] | 1.0271487970524855 | 2 | WATCH_2_OF_3 | [3, 17, 8] | [4, 3, 11] | [9, 8, 14] | [4, 2, 5] | 2.125 | DISSIPATING | False | 7.699239362043819 | 9.23451394139616 | WATCH | NO_TRADE | MIXED | MIXED | 19 | 16.32133841087751 | MEDIUM |
| SGML | 58.005 | CANDIDATE | NO_TRADE | DOWNTREND | 16.963229577794937 | [19.1, 8.08, 20.57] | [7.87, 11.21, 14.36] | 1.7026797436127938 | 3 | STABLE_3_OF_3 | [6, 5, 10] | [6, 3, 10] | [2, 9, 5] | [7, 3, 11] | 0.8571428571428572 | STABLE_OR_MIXED | False | 20.571422576904297 | 15.149593504459137 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24 | 26.29020632417295 | MEDIUM |
| ASAN | 57.446 | CANDIDATE | NO_TRADE | IRREGULAR | 13.151926162682571 | [5.24, 13.15, 5.23] | [4.3, 26.61, 21.91] | 0.23938436435494395 | 3 | STABLE_3_OF_3 | [8, 16, 14] | [4, 16, 6] | [11, 14, 17] | [9, 5, 13] | 1.9444444444444446 | DISSIPATING | True | 5.234154622916409 | 14.72460290914723 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 33 | 22.30797789781989 | MEDIUM |
| DNA | 57.433 | CANDIDATE | NO_TRADE | STABLE_RANGE | 16.102842743167432 | [13.39, 5.57, 23.06] | [18.27, 24.2, 3.89] | 0.7326828335128797 | 3 | STABLE_3_OF_3 | [7, 3, 9] | [5, 3, 10] | [3, 7, 6] | [7, 3, 11] | 1.1285714285714286 | STABLE_OR_MIXED | False | 23.064521760772028 | 16.34725230668586 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 20 | 27.279563867987545 | MEDIUM |
| XMTR | 57.293 | CANDIDATE | NO_TRADE | STABLE_RANGE | 14.504468404182536 | [4.81, 13.33, 22.94] | [13.43, 21.22, 12.35] | 0.9925658784279192 | 2 | WATCH_2_OF_3 | [5, 8, 14] | [10, 4, 5] | [8, 5, 11] | [7, 5, 4] | 1.6 | DISSIPATING | False | 22.935326419659518 | 13.879291890275178 | WATCH | NO_TRADE | MIXED | MIXED | 30.0 | 19.23076679842297 | MEDIUM |
| FLR | 57.058 | CANDIDATE | NO_TRADE | STABLE_RANGE | 5.122537765350598 | [7.54, 16.02, 3.45] | [2.72, 10.53, 12.54] | 0.7167755675356529 | 2 | UNSTABLE | [8, 8, 5] | [11, 9, 6] | [2, 11, 3] | [2, 10, 11] | 0.5944444444444444 | STABLE_OR_MIXED | False | 3.4497088201558057 | 8.304070370460328 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | MIXED | 19.0 | 12.805279641645084 | MEDIUM |
| TAYD | 56.542 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.32969660762616 | [7.61, 3.13, 12.4] | [9.87, 9.68, 10.26] | 0.7714244063874239 | 2 | WATCH_2_OF_3 | [3, 7, 10] | [15, 6, 21] | [7, 4, 17] | [14, 11, 13] | 0.5025641025641026 | STABLE_OR_MIXED | False | 12.396539073558133 | 7.934652916084737 | WATCH | NO_TRADE | MIXED | MIXED | 25.0 | 15.12968266446595 | MEDIUM |
| MBI | 56.123 | CANDIDATE | NO_TRADE | INSUFFICIENT | 5.405411738324428 | [7.9, 5.94, 3.04] | [3.42, 7.51, 5.53] | 1.0738331977963098 | 2 | UNSTABLE | [6, 12, 8] | [17, 13, 17] | [13, 11, 6] | [8, 13, 11] | 0.7352941176470589 | STABLE_OR_MIXED | False | 3.0379777855453316 | 7.679060621491577 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 28 | 14.235000165398525 | MEDIUM |
| ECOR | 56.042 | CANDIDATE | NO_TRADE | DOWNTREND | 11.244014581178963 | [6.58, 10.88, 63.07] | [7.52, 7.93, 24.66] | 1.3708632360403001 | 3 | STABLE_3_OF_3 | [3, 6, 8] | [3, 6, 7] | [7, 6, 3] | [5, 6, 3] | 1.1 | STABLE_OR_MIXED | False | 63.07277974467749 | 19.342696658398523 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 32 | 37.24943090318483 | MEDIUM |
| NGS | 55.894 | CANDIDATE | NO_TRADE | STABLE_RANGE | 5.229176745713482 | [2.56, 13.36, 4.46] | [6.5, 9.45, 11.32] | 0.47195070211268625 | 1 | UNSTABLE | [4, 8, 5] | [17, 17, 11] | [3, 10, 5] | [17, 10, 8] | 0.3970588235294118 | DISSIPATING | False | 4.4618509492827085 | 7.780265490170766 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | MIXED | 22 | 11.602350817710638 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 0 of 75 scored CANDIDATE names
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
    "observations": 437,
    "positive_net_pct": 46.453089244851256,
    "average_net_pct": -3.278375294894795,
    "average_positive_pct": 7.17756380987615,
    "average_nonpositive_pct": -12.349125885785806,
    "benchmark_pairs": 437,
    "average_excess_pct": -0.0501483852396423,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 2484,
    "positive_net_pct": 36.87600644122383,
    "average_net_pct": -3.7422772604949137,
    "average_positive_pct": 12.66954183274196,
    "average_nonpositive_pct": -13.329794026697067,
    "benchmark_pairs": 2484,
    "average_excess_pct": -0.2708923264903861,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 299,
    "positive_net_pct": 43.47826086956522,
    "average_net_pct": -2.735188440808592,
    "average_positive_pct": 11.323091522955032,
    "average_nonpositive_pct": -13.549249951395995,
    "benchmark_pairs": 299,
    "average_excess_pct": 0.5109183534209336,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 288,
    "positive_net_pct": 42.708333333333336,
    "average_net_pct": -6.900350301910713,
    "average_positive_pct": 6.881657863622658,
    "average_nonpositive_pct": -17.17421093439923,
    "benchmark_pairs": 288,
    "average_excess_pct": -1.778368376043237,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1784,
    "positive_net_pct": 33.74439461883408,
    "average_net_pct": -5.6809406811891225,
    "average_positive_pct": 14.912377347383996,
    "average_nonpositive_pct": -16.169246479159522,
    "benchmark_pairs": 1784,
    "average_excess_pct": -0.3423372555626047,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 197,
    "positive_net_pct": 37.56345177664975,
    "average_net_pct": -5.176994779002668,
    "average_positive_pct": 14.32890019005462,
    "average_nonpositive_pct": -16.912248662825764,
    "benchmark_pairs": 197,
    "average_excess_pct": 0.23462675238949,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
- NXTC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- IPXG: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WLYB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- CSTE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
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
- AYTU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MKTX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BEPC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RACC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SPKL: ValueError: EMPTY_PROVIDER_RESPONSE
- ACH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ASA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- ASPC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BCCQ: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BRAG: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- CPAC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- GCDT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LAWR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LVWR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MFAN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MPV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MTAL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- PULM: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RDIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RYET: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SITC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- TRIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- XPON: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
