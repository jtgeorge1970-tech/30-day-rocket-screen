# OFTS daily research

Market session: 2026-12-09
Selected: 196; refreshed: 129; refresh errors: 73
Qualified prediction cohorts saved: 43; current coverage: 129/196
Outcome counts: {'CORPORATE_ACTION_REVIEW': 107, 'INELIGIBLE_DATA': 7050, 'MATURE': 12486, 'MISSING_SESSIONS': 40, 'PENDING': 12872}
Cycle fingerprints saved: 127/233
Signal states: BUY=1, SELL=4, NO_TRADE=228
Cycle ledger: pending entries=1; open positions=44; closed trades=56; SPY pairs=56
Cycle-speed report card: READY; closed forward trades=56; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 12.438280144549319-63.18056038084679; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 19, '40_TO_49_999': 52, '50_TO_59_999': 47, '60_TO_69_999': 9, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=1; viability NO_TRADE=125
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=89; REVIEW=38; INSUFFICIENT=71
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| GAP | 63.181 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.474578036644093 | [8.0, 3.49, 26.02] | [5.69, 3.84, 5.48] | 1.459488873156669 | 2 | WATCH_2_OF_3 | [4, 3, 13] | [5, 9, 8] | [5, 3, 9] | [12, 8, 9] | 0.5277777777777778 | STABLE_OR_MIXED | False | 26.024476590671842 | 9.890934096291794 | WATCH | NO_TRADE | MIXED | MIXED | 34 | 19.09169071602654 | HIGH |
| GLXY | 61.611 | CANDIDATE | NO_TRADE | DOWNTREND | 9.783550612816239 | [23.04, 11.85, 9.78] | [7.7, 30.04, 15.35] | 0.7720866998804073 | 3 | STABLE_3_OF_3 | [6, 8, 5] | [21, 5, 4] | [11, 2, 9] | [4, 6, 3] | 1.725 | DISSIPATING | False | 9.783550612816239 | 14.954291978552908 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 31.02357961284737 | MEDIUM |
| TU | 61.512 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.996000093747809 | [19.55, 2.86, 4.0] | [14.77, 10.18, 12.32] | 0.3242471177718752 | 1 | UNSTABLE | [4, 2, 7] | [16, 10, 7] | [3, 4, 7] | [8, 13, 11] | 0.38181818181818183 | DISSIPATING | False | 3.996000093747809 | 7.84403427584088 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | INSUFFICIENT | 60 | 18.614688919329865 | HIGH |
| ALKT | 61.087 | CANDIDATE | NO_TRADE | STABLE_RANGE | 12.025316498142846 | [16.75, 14.68, 11.27] | [9.97, 7.18, 3.04] | 2.0441371172551683 | 3 | STABLE_3_OF_3 | [6, 11, 13] | [5, 19, 5] | [2, 10, 15] | [5, 14, 11] | 1.5545454545454547 | DISSIPATING | False | 11.270981787489042 | 10.749643187415638 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 28 | 19.143881255098826 | MEDIUM |
| SGML | 61.014 | CANDIDATE | NO_TRADE | DOWNTREND | 17.721513002364063 | [11.21, 14.36, 19.1] | [3.53, 12.97, 7.87] | 1.8251699476761865 | 3 | STABLE_3_OF_3 | [3, 10, 6] | [6, 8, 6] | [11, 2, 9] | [6, 7, 3] | 1.25 | STABLE_OR_MIXED | False | 19.09547106538958 | 15.503214742516684 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.5 | 26.420078661121916 | MEDIUM |
| CCCC | 60.848 | CANDIDATE | NO_TRADE | INSUFFICIENT | 22.539683068300185 | [13.93, 6.78, 45.08] | [11.74, 12.06, 21.84] | 1.1550526372035155 | 3 | STABLE_3_OF_3 | [4, 8, 13] | [20, 7, 9] | [8, 10, 12] | [8, 5, 8] | 1.0694444444444444 | STABLE_OR_MIXED | False | 45.081962247396 | 16.08182405422596 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 30.5 | 32.0284695546256 | HIGH |
| TLN | 60.115 | CANDIDATE | NO_TRADE | IRREGULAR | 8.223064981899942 | [22.28, 9.58, 14.55] | [6.38, 6.39, 7.29] | 2.2785726816074017 | 3 | STABLE_3_OF_3 | [7, 7, 7] | [4, 12, 3] | [11, 2, 9] | [11, 6, 3] | 1.625 | DISSIPATING | False | 14.550735562476502 | 11.340878660730528 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 22 | 20.671126796873516 | MEDIUM |
| TMS | 60.109 | CANDIDATE | NO_TRADE | IRREGULAR | 22.012579144473744 | [12.53, 22.01, 18.31] | [7.52, 48.29, 8.21] | 2.2286832134687735 | 3 | STABLE_3_OF_3 | [2, 6, 2] | [4, 13, 6] | [3, 3, 5] | [3, 6, 13] | 0.41666666666666663 | STABLE_OR_MIXED | False | 18.306006070032655 | 19.78982470561231 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 42.6085126008458 | MEDIUM |
| FPI | 60.071 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.009908581350023 | [4.88, 19.81, 11.86] | [3.23, 3.69, 22.89] | 3.2125571761550247 | 2 | WATCH_2_OF_3 | [18, 24, 3] | [24, 13, 54] | [7, 23, 3] | [9, 16, 57] | 0.59375 | STABLE_OR_MIXED | False | 11.860720373856948 | 9.760861491696353 | WATCH | NO_TRADE | INSUFFICIENT | MIXED | 74.0 | 20.271419432194115 | HIGH |
| SPGI | 59.681 | CANDIDATE | NO_TRADE | INSUFFICIENT | 14.272715050622754 | [7.88, 4.37, 24.7] | [6.24, 4.72, 4.3] | 1.6695164333270074 | 2 | WATCH_2_OF_3 | [11, 4, 43] | [8, 7, 13] | [12, 21, 35] | [9, 10, 7] | 1.8541666666666667 | DISSIPATING | False | 24.70293218258719 | 7.628868970437515 | WATCH | NO_TRADE | INSUFFICIENT | MIXED | 35.0 | 12.047373424014074 | MEDIUM |
| WRBY | 59.346 | CANDIDATE | NO_TRADE | INSUFFICIENT | 14.200592976461513 | [11.01, 41.9, 8.87] | [18.71, 12.65, 6.29] | 0.8703031911300206 | 3 | STABLE_3_OF_3 | [8, 11, 7] | [9, 3, 9] | [13, 9, 8] | [6, 8, 6] | 1.1944444444444444 | STABLE_OR_MIXED | False | 8.873453820565746 | 13.16514142817243 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 33.0 | 26.538326823170223 | HIGH |
| GFR | 59.160 | CANDIDATE | NO_TRADE | STABLE_RANGE | 4.94752503645266 | [21.29, 6.36, 4.95] | [4.37, 14.36, 2.62] | 1.4549538830900355 | 2 | UNSTABLE | [18, 6, 3] | [7, 16, 2] | [10, 5, 10] | [7, 12, 11] | 0.8831168831168831 | STABLE_OR_MIXED | False | 4.94752503645266 | 8.299295884409442 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | FALLING | 16.5 | 14.64788698341325 | MEDIUM |
| CNM | 59.029 | CANDIDATE | NO_TRADE | INSUFFICIENT | 13.463258072819018 | [20.52, 4.2, 10.36] | [10.05, 5.35, 6.01] | 1.7244277111563664 | 2 | WATCH_2_OF_3 | [32, 3, 13] | [31, 18, 10] | [20, 10, 10] | [24, 7, 20] | 0.6111111111111112 | STABLE_OR_MIXED | False | 10.358463653103044 | 9.119944604170518 | WATCH | NO_TRADE | MIXED | INSUFFICIENT | 50.0 | 16.820892711308378 | HIGH |
| ESNT | 58.566 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.7309879593349304 | [3.71, 3.73, 2.96] | [9.81, 6.74, 8.31] | 0.4459791677791262 | 0 | UNSTABLE | [3, 12, 6] | [24, 8, 11] | [12, 9, 9] | [21, 8, 7] | 0.8352272727272727 | DISSIPATING | False | 2.9596993932097027 | 6.906656790525174 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 54.0 | 12.918951281364032 | HIGH |
| TRNS | 58.215 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.14238472761752 | [25.28, 9.15, 20.02] | [5.38, 7.42, 9.97] | 2.6986292949909716 | 3 | STABLE_3_OF_3 | [4, 3, 15] | [9, 12, 6] | [6, 4, 11] | [9, 14, 4] | 0.5555555555555556 | STABLE_OR_MIXED | False | 20.017210246316928 | 9.89379918094308 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33.5 | 18.597523939979453 | MEDIUM |
| YARW | 58.206 | CANDIDATE | NO_TRADE | DOWNTREND | 5.984885729750966 | [47.75, 9.48, 3.83] | [10.38, 4.41, 44.34] | 0.9134151120164171 | 2 | UNSTABLE | [10, 3, 3] | [3, 5, 12] | [6, 3, 2] | [5, 9, 11] | 0.4666666666666667 | STABLE_OR_MIXED | False | 3.831884550004827 | 15.023263063000865 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | FALLING | 36.5 | 45.79439252336449 | MEDIUM |
| ASAN | 58.028 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.151926162682571 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [13, 11, 14] | [16, 9, 5] | 1.0555555555555556 | DISSIPATING | False | 13.151926162682571 | 14.819859088842168 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 33.0 | 26.78421977268759 | MEDIUM |
| DNA | 57.938 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.389121728478148 | [24.2, 3.89, 13.39] | [14.64, 37.18, 18.27] | 0.7326828335128797 | 2 | WATCH_2_OF_3 | [3, 10, 7] | [4, 13, 5] | [11, 3, 7] | [10, 7, 3] | 1.2 | STABLE_OR_MIXED | False | 13.389121728478148 | 16.041104983670223 | WATCH | NO_TRADE | FALLING | RISING | 20 | 27.279563867987545 | MEDIUM |
| RITM | 57.499 | CANDIDATE | NO_TRADE | INSUFFICIENT | 11.801239587031787 | [4.31, 12.56, 11.8] | [14.14, 4.43, 3.1] | 2.666003958252883 | 2 | WATCH_2_OF_3 | [17, 14, 16] | [13, 11, 23] | [3, 24, 11] | [10, 30, 18] | 0.920940170940171 | STABLE_OR_MIXED | False | 11.801239587031787 | 7.602121295520963 | WATCH | NO_TRADE | FALLING | INSUFFICIENT | 80.0 | 15.590207612148067 | MEDIUM |
| LEGN | 57.446 | CANDIDATE | NO_TRADE | INSUFFICIENT | 26.393440121509993 | [21.92, 15.12, 26.39] | [10.11, 17.0, 11.24] | 1.9504875288501737 | 3 | STABLE_3_OF_3 | [9, 8, 18] | [10, 19, 11] | [4, 11, 14] | [11, 12, 18] | 0.8674242424242424 | STABLE_OR_MIXED | False | 26.393440121509993 | 15.343282495684758 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 43.5 | 24.501562578031542 | MEDIUM |
| LEN | 57.259 | CANDIDATE | NO_TRADE | STABLE_RANGE | 12.063603076688034 | [7.09, 3.2, 8.58] | [8.67, 4.25, 23.79] | 0.8168232538680533 | 2 | WATCH_2_OF_3 | [2, 3, 12] | [20, 12, 17] | [3, 9, 12] | [11, 7, 14] | 0.4973262032085562 | STABLE_OR_MIXED | False | 8.582510426823253 | 8.29166440576809 | WATCH | NO_TRADE | MIXED | MIXED | 31 | 12.792253413911897 | MEDIUM |
| SMP | 57.242 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.619178552713742 | [26.84, 2.73, 3.62] | [3.64, 12.21, 2.91] | 0.9954031359721262 | 1 | UNSTABLE | [27, 10, 6] | [3, 20, 15] | [24, 3, 7] | [16, 14, 18] | 0.5520833333333333 | STABLE_OR_MIXED | False | 3.619178552713742 | 7.395308114198062 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | INSUFFICIENT | 35 | 11.480922231912803 | MEDIUM |
| WYFI | 57.228 | CANDIDATE | NO_TRADE | STABLE_RANGE | 16.220475988620485 | [13.25, 16.22, 72.15] | [24.68, 13.28, 22.69] | 0.7148008545355105 | 3 | STABLE_3_OF_3 | [2, 8, 7] | [24, 4, 4] | [3, 8, 3] | [23, 5, 3] | 1.175 | STABLE_OR_MIXED | False | 72.15383969820464 | 19.71513056684085 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 16.0 | 35.01805181550155 | MEDIUM |
| CD | 57.123 | CANDIDATE | SELL | IRREGULAR | 29.94791361076441 | [54.74, 16.23, 29.95] | [17.83, 5.83, 9.84] | 3.0447055090577675 | 3 | STABLE_3_OF_3 | [4, 4, 4] | [6, 3, 7] | [3, 3, 6] | [9, 3, 7] | 0.5476190476190476 | STABLE_OR_MIXED | False | 29.94791361076441 | 20.100937864753735 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 14.5 | 35.00000127724241 | MEDIUM |
| AKAM | 57.041 | CANDIDATE | NO_TRADE | DOWNTREND | 17.818606627850574 | [6.0, 14.14, 17.82] | [5.28, 5.39, 13.36] | 2.6259972073716815 | 3 | STABLE_3_OF_3 | [12, 12, 17] | [10, 8, 10] | [7, 13, 11] | [7, 9, 16] | 1.2111111111111112 | STABLE_OR_MIXED | False | 17.818606627850574 | 12.857687559078423 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 32 | 19.64519470497008 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 1 of 109 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| SUNB | 49.913 | 12.37397695193967 | [12.77, 9.44, 15.93] | [17.91, 14.67, 7.96] | 0.870720746667969 | 3 | [17, 9, 15] | [16, 26, 10] | [21, 11, 10] | [24, 14, 9] | 0.8616071428571428 | 8.62979522013452 |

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
    "observations": 477,
    "positive_net_pct": 38.15513626834382,
    "average_net_pct": -1.4566682192836287,
    "average_positive_pct": 4.478662680491493,
    "average_nonpositive_pct": -5.118465587958451,
    "benchmark_pairs": 477,
    "average_excess_pct": -0.4399991508558743,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 2731,
    "positive_net_pct": 45.77077993409008,
    "average_net_pct": -0.5465345222025206,
    "average_positive_pct": 6.545247393430562,
    "average_nonpositive_pct": -6.532170845322954,
    "benchmark_pairs": 2731,
    "average_excess_pct": 0.5344574741904918,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 320,
    "positive_net_pct": 46.5625,
    "average_net_pct": -1.2639151837761777,
    "average_positive_pct": 5.420750707022075,
    "average_nonpositive_pct": -7.088565579851853,
    "benchmark_pairs": 320,
    "average_excess_pct": -0.2603866418422704,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 417,
    "positive_net_pct": 44.36450839328537,
    "average_net_pct": -1.9711345439019636,
    "average_positive_pct": 5.7527379406889505,
    "average_nonpositive_pct": -8.130256999286958,
    "benchmark_pairs": 417,
    "average_excess_pct": -0.25823355355182515,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 2341,
    "positive_net_pct": 43.69927381460914,
    "average_net_pct": -1.2353441365439888,
    "average_positive_pct": 9.319595562169443,
    "average_nonpositive_pct": -9.427835268398194,
    "benchmark_pairs": 2341,
    "average_excess_pct": 0.7488693933543756,
    "worst_adverse_excursion_pct": -88.15789411768027
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 281,
    "positive_net_pct": 52.313167259786475,
    "average_net_pct": -0.36420749521985557,
    "average_positive_pct": 7.554155388237874,
    "average_nonpositive_pct": -9.050769762893637,
    "benchmark_pairs": 281,
    "average_excess_pct": 1.2359977898927368,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 261,
    "positive_net_pct": 44.06130268199234,
    "average_net_pct": -5.200356886631316,
    "average_positive_pct": 6.744622758010797,
    "average_nonpositive_pct": -14.609073730013796,
    "benchmark_pairs": 261,
    "average_excess_pct": -1.1479989063109428,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 1638,
    "positive_net_pct": 37.97313797313797,
    "average_net_pct": -3.898546797560139,
    "average_positive_pct": 13.736355431846006,
    "average_nonpositive_pct": -14.694717256901301,
    "benchmark_pairs": 1638,
    "average_excess_pct": 0.20403168379663125,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 182,
    "positive_net_pct": 43.40659340659341,
    "average_net_pct": -2.8996789640329106,
    "average_positive_pct": 11.30224155373714,
    "average_nonpositive_pct": -13.792414118439062,
    "benchmark_pairs": 182,
    "average_excess_pct": 1.0843072457615222,
    "worst_adverse_excursion_pct": -47.09677302750536
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 141,
    "positive_net_pct": 44.680851063829785,
    "average_net_pct": -8.29163156441201,
    "average_positive_pct": 6.141003484921449,
    "average_nonpositive_pct": -19.94875987348903,
    "benchmark_pairs": 141,
    "average_excess_pct": -2.823282396894633,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 872,
    "positive_net_pct": 38.87614678899082,
    "average_net_pct": -3.6320322114071266,
    "average_positive_pct": 16.256200659286705,
    "average_nonpositive_pct": -16.28139608226116,
    "benchmark_pairs": 872,
    "average_excess_pct": 1.8853049201010932,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 107,
    "positive_net_pct": 44.85981308411215,
    "average_net_pct": -7.246898161375231,
    "average_positive_pct": 11.363481181830243,
    "average_nonpositive_pct": -22.38754576262715,
    "benchmark_pairs": 107,
    "average_excess_pct": -1.5583126805992153,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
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
- BOW: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PASG: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- VAL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BNT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- TECH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- AES: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- DSGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ACHV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- EZRA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- JATT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- KPTI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LAB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- TCBI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
