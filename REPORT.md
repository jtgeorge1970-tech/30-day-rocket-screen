# OFTS daily research

Market session: 2026-12-10
Selected: 208; refreshed: 133; refresh errors: 75
Qualified prediction cohorts saved: 44; current coverage: 133/208
Outcome counts: {'CORPORATE_ACTION_REVIEW': 110, 'INELIGIBLE_DATA': 7455, 'MATURE': 12950, 'MISSING_SESSIONS': 46, 'PENDING': 13034}
Cycle fingerprints saved: 129/247
Signal states: BUY=0, SELL=16, NO_TRADE=231
Cycle ledger: pending entries=0; open positions=43; closed trades=58; SPY pairs=58
Cycle-speed report card: READY; closed forward trades=58; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 9.093825339131268-63.715543243490444; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 20, '40_TO_49_999': 55, '50_TO_59_999': 44, '60_TO_69_999': 10, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=0; viability NO_TRADE=127
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=91; REVIEW=38; INSUFFICIENT=76
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| ASAN | 63.716 | CANDIDATE | SELL | IRREGULAR | 13.151926162682571 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [13, 11, 14] | [16, 9, 5] | 1.0555555555555556 | DISSIPATING | False | 13.151926162682571 | 14.768461996852771 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33.0 | 26.622301506424527 | MEDIUM |
| GAP | 62.783 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.474578036644093 | [8.0, 3.49, 26.02] | [5.69, 3.84, 5.48] | 1.459488873156669 | 2 | WATCH_2_OF_3 | [4, 3, 13] | [5, 9, 8] | [5, 3, 9] | [12, 8, 9] | 0.5277777777777778 | STABLE_OR_MIXED | False | 26.024476590671842 | 9.872959173064867 | WATCH | NO_TRADE | MIXED | MIXED | 34 | 19.09169071602654 | HIGH |
| GLXY | 61.718 | CANDIDATE | NO_TRADE | DOWNTREND | 9.783550612816239 | [11.85, 9.78, 8.99] | [30.04, 15.35, 23.04] | 0.4247172297411883 | 3 | STABLE_3_OF_3 | [8, 5, 6] | [5, 4, 6] | [11, 2, 9] | [4, 6, 3] | 1.725 | DISSIPATING | False | 8.989902804207194 | 14.873692124845535 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 31.02357961284737 | MEDIUM |
| TU | 61.602 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.996000093747809 | [19.55, 2.86, 4.0] | [14.77, 10.18, 12.32] | 0.3242471177718752 | 1 | UNSTABLE | [4, 2, 7] | [16, 10, 7] | [3, 4, 7] | [8, 13, 11] | 0.38181818181818183 | DISSIPATING | False | 3.996000093747809 | 7.837345907911398 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | INSUFFICIENT | 60 | 18.614688919329865 | HIGH |
| SGML | 61.000 | CANDIDATE | NO_TRADE | DOWNTREND | 17.721513002364063 | [14.36, 19.1, 8.08] | [12.97, 7.87, 11.21] | 1.2807131560848177 | 3 | STABLE_3_OF_3 | [10, 6, 5] | [8, 6, 3] | [11, 2, 9] | [6, 7, 3] | 1.25 | STABLE_OR_MIXED | False | 8.076924346607782 | 15.376207554305694 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.5 | 26.420078661121916 | MEDIUM |
| ALKT | 60.942 | CANDIDATE | NO_TRADE | STABLE_RANGE | 12.025316498142846 | [16.75, 14.68, 11.27] | [9.97, 7.18, 3.04] | 2.0441371172551683 | 3 | STABLE_3_OF_3 | [6, 11, 13] | [5, 19, 5] | [2, 10, 15] | [5, 14, 11] | 1.5545454545454547 | DISSIPATING | False | 11.270981787489042 | 10.749643187415638 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 28 | 19.143881255098826 | MEDIUM |
| TLN | 60.912 | CANDIDATE | SELL | STABLE_UPTREND | 8.223064981899942 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [11, 2, 9] | [11, 6, 3] | 1.25 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.301229790357384 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 21.0 | 20.36604803041353 | MEDIUM |
| CCCC | 60.791 | CANDIDATE | NO_TRADE | INSUFFICIENT | 22.539683068300185 | [13.93, 6.78, 45.08] | [11.74, 12.06, 21.84] | 1.1550526372035155 | 3 | STABLE_3_OF_3 | [4, 8, 13] | [20, 7, 9] | [8, 10, 12] | [8, 5, 8] | 1.0694444444444444 | STABLE_OR_MIXED | False | 45.081962247396 | 16.076148603875396 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 30.5 | 32.0284695546256 | HIGH |
| FPI | 60.086 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.009908581350023 | [4.88, 19.81, 11.86] | [3.23, 3.69, 22.89] | 3.2125571761550247 | 2 | WATCH_2_OF_3 | [18, 24, 3] | [24, 13, 54] | [7, 23, 3] | [9, 16, 57] | 0.59375 | STABLE_OR_MIXED | False | 11.860720373856948 | 9.760861491696353 | WATCH | NO_TRADE | INSUFFICIENT | MIXED | 74.0 | 20.271419432194115 | HIGH |
| SPGI | 59.666 | CANDIDATE | NO_TRADE | INSUFFICIENT | 8.88140168274687 | [4.37, 24.7, 8.88] | [4.72, 4.3, 7.88] | 1.881084837430375 | 2 | WATCH_2_OF_3 | [4, 43, 23] | [7, 13, 11] | [12, 21, 35] | [9, 10, 7] | 2.212121212121212 | DISSIPATING | False | 8.88140168274687 | 7.659215208859232 | WATCH | NO_TRADE | INSUFFICIENT | MIXED | 35.0 | 12.047373424014074 | MEDIUM |
| WRBY | 59.331 | CANDIDATE | NO_TRADE | INSUFFICIENT | 8.873453820565746 | [41.9, 8.87, 7.79] | [12.65, 6.29, 11.01] | 0.8058616269219123 | 3 | STABLE_3_OF_3 | [11, 7, 14] | [3, 9, 8] | [13, 9, 8] | [6, 8, 6] | 1.4375 | DISSIPATING | False | 7.787067722877428 | 12.791767661956198 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 33.0 | 26.538326823170223 | HIGH |
| CNM | 58.857 | CANDIDATE | NO_TRADE | INSUFFICIENT | 10.358463653103044 | [4.2, 10.36, 3.57] | [5.35, 6.01, 20.52] | 0.6989281125189875 | 1 | UNSTABLE | [3, 13, 7] | [18, 10, 32] | [20, 10, 10] | [24, 7, 20] | 0.4444444444444444 | DISSIPATING | False | 3.57234588470412 | 8.926674749245201 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | INSUFFICIENT | 50.0 | 16.820892711308378 | HIGH |
| GFR | 58.853 | CANDIDATE | NO_TRADE | STABLE_RANGE | 4.94752503645266 | [21.29, 6.36, 4.95] | [4.37, 14.36, 2.62] | 1.4549538830900355 | 2 | UNSTABLE | [18, 6, 3] | [7, 16, 2] | [10, 5, 10] | [7, 12, 11] | 0.8831168831168831 | STABLE_OR_MIXED | False | 4.94752503645266 | 8.279696274607089 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | FALLING | 16.5 | 14.64788698341325 | MEDIUM |
| ESNT | 58.572 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.7309879593349304 | [3.71, 3.73, 2.96] | [9.81, 6.74, 8.31] | 0.4459791677791262 | 0 | UNSTABLE | [3, 12, 6] | [24, 8, 11] | [12, 9, 9] | [21, 8, 7] | 0.8352272727272727 | DISSIPATING | False | 2.9596993932097027 | 6.810716361754857 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 54.0 | 12.918951281364032 | HIGH |
| TRNS | 58.336 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.14238472761752 | [25.28, 9.15, 20.02] | [5.38, 7.42, 9.97] | 2.6986292949909716 | 3 | STABLE_3_OF_3 | [4, 3, 15] | [9, 12, 6] | [6, 4, 11] | [9, 14, 4] | 0.5555555555555556 | STABLE_OR_MIXED | False | 20.017210246316928 | 9.85402761249449 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33.5 | 18.597523939979453 | MEDIUM |
| YARW | 58.220 | CANDIDATE | NO_TRADE | DOWNTREND | 6.188917472195277 | [9.48, 3.83, 6.19] | [4.41, 44.34, 47.75] | 0.13958424050055102 | 2 | WATCH_2_OF_3 | [3, 3, 2] | [5, 12, 10] | [6, 3, 2] | [5, 9, 11] | 0.31666666666666665 | DISSIPATING | False | 6.188917472195277 | 14.998500341866702 | WATCH | NO_TRADE | FALLING | FALLING | 36.5 | 45.79439252336449 | MEDIUM |
| EAT | 58.218 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.184630829250672 | [6.28, 5.25, 18.97] | [4.38, 10.58, 20.82] | 0.593960165519293 | 3 | STABLE_3_OF_3 | [5, 10, 11] | [7, 9, 9] | [7, 9, 4] | [8, 5, 12] | 0.9930555555555556 | DISSIPATING | False | 18.968844718986833 | 9.614082995048353 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 22.0 | 19.031726487111676 | MEDIUM |
| LEGN | 57.880 | CANDIDATE | SELL | STABLE_RANGE | 26.393440121509993 | [21.92, 15.12, 26.39] | [10.11, 17.0, 11.24] | 1.9504875288501737 | 3 | STABLE_3_OF_3 | [9, 8, 18] | [10, 19, 11] | [4, 11, 14] | [11, 12, 18] | 0.8674242424242424 | STABLE_OR_MIXED | False | 26.393440121509993 | 15.300159514002775 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 40 | 23.305826747969107 | MEDIUM |
| DNA | 57.816 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.389121728478148 | [3.89, 13.39, 5.57] | [37.18, 18.27, 24.2] | 0.23025482697169786 | 2 | WATCH_2_OF_3 | [10, 7, 3] | [13, 5, 3] | [11, 3, 7] | [10, 7, 3] | 1.2 | DISSIPATING | False | 5.571426664079948 | 16.07073659902465 | WATCH | NO_TRADE | FALLING | RISING | 20 | 27.279563867987545 | MEDIUM |
| BOLT | 57.583 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 13.849293814829466 | [59.18, 5.29, 13.85] | [24.2, 6.53, 7.75] | 1.787005983375746 | 3 | STABLE_3_OF_3 | [4, 6, 20] | [9, 2, 3] | [3, 8, 14] | [4, 8, 2] | 2.0 | DISSIPATING | False | 13.849293814829466 | 11.142060719249805 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 31 | 24.03589597271901 | HIGH |
| RITM | 57.475 | CANDIDATE | NO_TRADE | INSUFFICIENT | 11.801239587031787 | [4.31, 12.56, 11.8] | [14.14, 4.43, 3.1] | 2.666003958252883 | 2 | WATCH_2_OF_3 | [17, 14, 16] | [13, 11, 23] | [3, 24, 11] | [10, 30, 18] | 0.920940170940171 | STABLE_OR_MIXED | False | 11.801239587031787 | 7.602121295520963 | WATCH | NO_TRADE | FALLING | INSUFFICIENT | 80.0 | 15.590207612148067 | MEDIUM |
| WYFI | 57.215 | CANDIDATE | NO_TRADE | STABLE_RANGE | 16.220475988620485 | [13.25, 16.22, 72.15] | [24.68, 13.28, 22.69] | 0.7148008545355105 | 3 | STABLE_3_OF_3 | [2, 8, 7] | [24, 4, 4] | [3, 8, 3] | [23, 5, 3] | 1.175 | STABLE_OR_MIXED | False | 72.15383969820464 | 19.673425117759855 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 16.0 | 35.01805181550155 | MEDIUM |
| CD | 57.132 | CANDIDATE | NO_TRADE | IRREGULAR | 29.94791361076441 | [54.74, 16.23, 29.95] | [17.83, 5.83, 9.84] | 3.0447055090577675 | 3 | STABLE_3_OF_3 | [4, 4, 4] | [6, 3, 7] | [3, 3, 6] | [9, 3, 7] | 0.5476190476190476 | STABLE_OR_MIXED | False | 29.94791361076441 | 20.070353718177245 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 14.5 | 35.00000127724241 | MEDIUM |
| LEN | 57.113 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.582510426823253 | [3.2, 8.58, 3.8] | [4.25, 23.79, 7.09] | 0.5362684983338827 | 1 | UNSTABLE | [3, 12, 9] | [12, 17, 2] | [3, 9, 12] | [11, 7, 14] | 0.7840909090909092 | DISSIPATING | False | 3.7997923709053305 | 8.194015013705856 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 31 | 12.792253413911897 | MEDIUM |
| GLSI | 56.996 | CANDIDATE | NO_TRADE | STABLE_RANGE | 25.46973437880462 | [12.76, 49.56, 25.47] | [17.37, 13.88, 22.74] | 1.4662044504184901 | 3 | STABLE_3_OF_3 | [7, 7, 9] | [10, 7, 6] | [10, 7, 7] | [11, 6, 4] | 1.0833333333333335 | STABLE_OR_MIXED | False | 25.46973437880462 | 18.098158113943118 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 21 | 28.03240100746764 | LOW |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 0 of 105 scored CANDIDATE names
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
    "observations": 490,
    "positive_net_pct": 37.142857142857146,
    "average_net_pct": -1.5511695262271796,
    "average_positive_pct": 4.478662680491493,
    "average_nonpositive_pct": -5.1142521938336705,
    "benchmark_pairs": 490,
    "average_excess_pct": -0.4455432124348307,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 2804,
    "positive_net_pct": 44.86447931526391,
    "average_net_pct": -0.6588799310721772,
    "average_positive_pct": 6.5443627621211,
    "average_nonpositive_pct": -6.520250764213932,
    "benchmark_pairs": 2804,
    "average_excess_pct": 0.5077303635775159,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 326,
    "positive_net_pct": 45.70552147239264,
    "average_net_pct": -1.4025792284925258,
    "average_positive_pct": 5.420750707022075,
    "average_nonpositive_pct": -7.146512338050018,
    "benchmark_pairs": 326,
    "average_excess_pct": -0.3370971088242087,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 430,
    "positive_net_pct": 44.41860465116279,
    "average_net_pct": -1.9904511121936947,
    "average_positive_pct": 5.644464693317257,
    "average_nonpositive_pct": -8.09199470571918,
    "benchmark_pairs": 430,
    "average_excess_pct": -0.2301581413395183,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 2408,
    "positive_net_pct": 43.27242524916944,
    "average_net_pct": -1.29855561520997,
    "average_positive_pct": 9.305944012024936,
    "average_nonpositive_pct": -9.38778593115344,
    "benchmark_pairs": 2408,
    "average_excess_pct": 0.7217251820144491,
    "worst_adverse_excursion_pct": -88.15789411768027
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 292,
    "positive_net_pct": 51.36986301369863,
    "average_net_pct": -0.5122218245259287,
    "average_positive_pct": 7.434432418164686,
    "average_nonpositive_pct": -8.906574897790668,
    "benchmark_pairs": 292,
    "average_excess_pct": 1.1512815516385784,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 280,
    "positive_net_pct": 44.285714285714285,
    "average_net_pct": -4.873355676969012,
    "average_positive_pct": 6.646257702096916,
    "average_nonpositive_pct": -14.029971439816277,
    "benchmark_pairs": 280,
    "average_excess_pct": -0.6280949441830984,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 1713,
    "positive_net_pct": 37.36135434909515,
    "average_net_pct": -4.03416684589088,
    "average_positive_pct": 13.627201790303626,
    "average_nonpositive_pct": -14.568440776146682,
    "benchmark_pairs": 1713,
    "average_excess_pct": 0.19067769955165537,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 189,
    "positive_net_pct": 41.7989417989418,
    "average_net_pct": -3.2952014146409576,
    "average_positive_pct": 11.30224155373714,
    "average_nonpositive_pct": -13.778819546476132,
    "benchmark_pairs": 189,
    "average_excess_pct": 0.7966051349787067,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 150,
    "positive_net_pct": 44.666666666666664,
    "average_net_pct": -7.802051667852257,
    "average_positive_pct": 6.356366582192068,
    "average_nonpositive_pct": -19.231136279333818,
    "benchmark_pairs": 150,
    "average_excess_pct": -2.140249632880083,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 947,
    "positive_net_pct": 38.01478352692714,
    "average_net_pct": -4.014842186924607,
    "average_positive_pct": 16.179858076761022,
    "average_nonpositive_pct": -16.400007595658536,
    "benchmark_pairs": 947,
    "average_excess_pct": 1.7539648358393471,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 117,
    "positive_net_pct": 44.44444444444444,
    "average_net_pct": -7.195469245632874,
    "average_positive_pct": 10.889218324661746,
    "average_nonpositive_pct": -21.663219301868576,
    "benchmark_pairs": 117,
    "average_excess_pct": -1.2501334961114485,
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
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- AES: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- DSGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ACHV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- EZRA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- JATT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- KPTI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- LAB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- TCBI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- OMEX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
