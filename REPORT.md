# OFTS daily research

Market session: 2026-12-16
Selected: 215; refreshed: 126; refresh errors: 103
Qualified prediction cohorts saved: 45; current coverage: 126/215
Outcome counts: {'CORPORATE_ACTION_REVIEW': 130, 'INELIGIBLE_DATA': 7860, 'MATURE': 14829, 'MISSING_SESSIONS': 57, 'PENDING': 11714}
Cycle fingerprints saved: 91/215
Signal states: BUY=4, SELL=2, NO_TRADE=209
Cycle ledger: pending entries=0; open positions=32; closed trades=70; SPY pairs=70
Cycle-speed report card: READY; closed forward trades=70; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 10.493320334191221-64.99890178987437; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 14, '40_TO_49_999': 23, '50_TO_59_999': 47, '60_TO_69_999': 7, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=2; viability NO_TRADE=88
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=56; REVIEW=35; INSUFFICIENT=40
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| ASAN | 64.999 | CANDIDATE | NO_TRADE | IRREGULAR | 13.151926162682571 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [13, 11, 14] | [16, 9, 5] | 1.0555555555555556 | DISSIPATING | False | 13.151926162682571 | 14.742422263766343 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33 | 26.703260639556056 | MEDIUM |
| TLN | 62.213 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 5.436387020548905 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [2, 9, 2] | [6, 3, 11] | 0.6666666666666666 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.43512301067481 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 20.0 | 20.36604803041353 | MEDIUM |
| GAP | 62.002 | CANDIDATE | NO_TRADE | IRREGULAR | 15.474578036644093 | [8.0, 3.49, 26.02] | [5.69, 3.84, 5.48] | 1.459488873156669 | 2 | WATCH_2_OF_3 | [4, 3, 13] | [5, 9, 8] | [5, 3, 9] | [12, 8, 9] | 0.5277777777777778 | STABLE_OR_MIXED | False | 26.024476590671842 | 9.21885674539043 | WATCH | NO_TRADE | FALLING | MIXED | 31 | 18.55103163664811 | MEDIUM |
| GLXY | 61.996 | CANDIDATE | NO_TRADE | DOWNTREND | 9.783550612816239 | [11.85, 9.78, 8.99] | [30.04, 15.35, 23.04] | 0.4247172297411883 | 3 | STABLE_3_OF_3 | [8, 5, 6] | [5, 4, 6] | [11, 2, 9] | [4, 6, 3] | 1.725 | DISSIPATING | False | 8.989902804207194 | 14.641117627615069 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 31.02357961284737 | MEDIUM |
| TRNS | 61.427 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.14238472761752 | [25.28, 9.15, 20.02] | [5.38, 7.42, 9.97] | 2.6986292949909716 | 3 | STABLE_3_OF_3 | [4, 3, 15] | [9, 12, 6] | [6, 4, 11] | [9, 14, 4] | 0.5555555555555556 | STABLE_OR_MIXED | False | 20.017210246316928 | 9.012618504082125 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 33 | 18.635039410029545 | MEDIUM |
| ALKT | 60.883 | CANDIDATE | NO_TRADE | STABLE_RANGE | 11.270981787489042 | [14.68, 11.27, 5.34] | [9.97, 7.18, 16.75] | 1.1301276186000886 | 3 | STABLE_3_OF_3 | [11, 13, 11] | [5, 19, 11] | [10, 15, 13] | [5, 14, 13] | 1.0 | STABLE_OR_MIXED | True | 5.344527493117024 | 11.618537959239642 | REVIEW | REVIEW | FALLING | MIXED | 28 | 19.143881255098826 | MEDIUM |
| SGML | 59.554 | CANDIDATE | NO_TRADE | DOWNTREND | 16.963229577794937 | [14.36, 19.1, 8.08] | [12.97, 7.87, 11.21] | 1.2807131560848177 | 3 | STABLE_3_OF_3 | [10, 6, 5] | [8, 6, 3] | [2, 9, 5] | [7, 3, 11] | 0.8571428571428572 | STABLE_OR_MIXED | False | 8.076924346607782 | 15.43565518304317 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.5 | 26.420078661121916 | MEDIUM |
| CD | 59.169 | CANDIDATE | NO_TRADE | STABLE_RANGE | 29.94791361076441 | [54.74, 16.23, 29.95] | [17.83, 5.83, 9.84] | 3.0447055090577675 | 3 | STABLE_3_OF_3 | [4, 4, 4] | [6, 3, 7] | [3, 6, 4] | [3, 7, 3] | 1.0 | STABLE_OR_MIXED | False | 29.94791361076441 | 20.147305106426312 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 14.5 | 35.00000127724241 | MEDIUM |
| WRBY | 58.756 | CANDIDATE | NO_TRADE | INSUFFICIENT | 7.787067722877428 | [8.87, 7.79, 6.56] | [6.29, 11.01, 41.9] | 0.7071991572847357 | 3 | STABLE_3_OF_3 | [7, 14, 2] | [9, 8, 11] | [9, 8, 8] | [8, 6, 13] | 0.8888888888888888 | STABLE_OR_MIXED | False | 6.556626960990131 | 12.512198491026675 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 33.0 | 26.538326823170223 | HIGH |
| RMBS | 58.418 | CANDIDATE | NO_TRADE | IRREGULAR | 5.5655752924003155 | [14.06, 22.27, 5.57] | [6.28, 4.96, 22.5] | 2.2386496567033323 | 3 | STABLE_3_OF_3 | [8, 7, 4] | [5, 4, 6] | [2, 7, 4] | [6, 3, 11] | 1.0333333333333332 | STABLE_OR_MIXED | False | 5.5655752924003155 | 13.920378592864806 | FADING | NO_TRADE | MIXED | FALLING | 27 | 24.009523490473924 | MEDIUM |
| DBX | 58.315 | CANDIDATE | NO_TRADE | STABLE_RANGE | 9.392415918514319 | [3.26, 15.46, 9.39] | [7.68, 10.46, 6.35] | 1.223698191333494 | 2 | WATCH_2_OF_3 | [8, 15, 8] | [13, 8, 6] | [12, 5, 13] | [14, 7, 7] | 1.3571428571428572 | STABLE_OR_MIXED | False | 9.392415918514319 | 8.268948688092259 | WATCH | NO_TRADE | RISING | MIXED | 25.5 | 13.061715011496089 | MEDIUM |
| YARW | 58.143 | CANDIDATE | NO_TRADE | DOWNTREND | 9.393064858397281 | [3.83, 6.19, 9.39] | [44.34, 47.75, 9.48] | 0.13958424050055102 | 2 | WATCH_2_OF_3 | [3, 2, 4] | [12, 10, 3] | [3, 2, 3] | [9, 11, 6] | 0.31666666666666665 | DISSIPATING | False | 9.393064858397281 | 14.617954927684517 | WATCH | NO_TRADE | FALLING | FALLING | 36.5 | 45.79439252336449 | MEDIUM |
| BOLT | 58.122 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 11.09124052723346 | [5.29, 13.85, 9.86] | [6.53, 7.75, 59.18] | 1.2721499554383642 | 3 | STABLE_3_OF_3 | [6, 20, 9] | [2, 3, 4] | [8, 14, 13] | [8, 2, 3] | 3.6666666666666665 | DISSIPATING | False | 9.859160334822214 | 11.034606680773779 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 31 | 24.03589597271901 | HIGH |
| RNA | 57.948 | CANDIDATE | NO_TRADE | DOWNTREND | 5.6497189220031885 | [18.2, 5.65, 3.61] | [9.61, 7.14, 14.59] | 0.5879235464642103 | 2 | UNSTABLE | [16, 4, 9] | [7, 25, 17] | [20, 9, 9] | [6, 23, 11] | 0.6737967914438503 | DISSIPATING | False | 3.6106754035412303 | 12.57222679705516 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | FALLING | 42 | 19.379959045892203 | HIGH |
| GFR | 57.301 | CANDIDATE | NO_TRADE | STABLE_RANGE | 21.714285441807334 | [6.36, 4.95, 41.42] | [14.36, 2.62, 21.29] | 0.4427697303378492 | 2 | WATCH_2_OF_3 | [6, 3, 22] | [16, 2, 18] | [10, 5, 10] | [7, 12, 11] | 0.6420454545454546 | DISSIPATING | False | 41.42335717200065 | 8.845042278939014 | WATCH | NO_TRADE | MIXED | FALLING | 16.5 | 14.64788698341325 | MEDIUM |
| WYFI | 57.296 | CANDIDATE | NO_TRADE | STABLE_RANGE | 25.469164742343864 | [13.25, 16.22, 72.15] | [24.68, 13.28, 22.69] | 0.7148008545355105 | 3 | STABLE_3_OF_3 | [2, 8, 7] | [24, 4, 4] | [8, 3, 10] | [5, 3, 3] | 2.208333333333333 | DISSIPATING | False | 72.15383969820464 | 19.479247053953664 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 16.0 | 35.01805181550155 | MEDIUM |
| SMP | 57.290 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.734633698810419 | [2.73, 3.62, 3.73] | [12.21, 2.91, 26.84] | 0.2963402181324908 | 0 | UNSTABLE | [10, 6, 5] | [20, 15, 27] | [24, 3, 7] | [16, 14, 18] | 0.36875 | DISSIPATING | False | 3.734633698810419 | 7.345008171837033 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | INSUFFICIENT | 35 | 10.721416574326291 | HIGH |
| RITM | 57.151 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.666665395100916 | [12.56, 11.8, 2.95] | [4.43, 3.1, 4.31] | 2.7372346952507405 | 2 | UNSTABLE | [14, 16, 11] | [11, 23, 17] | [3, 24, 11] | [10, 30, 18] | 0.7173202614379085 | STABLE_OR_MIXED | False | 2.9520266634666337 | 7.447118141119152 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | INSUFFICIENT | 80.0 | 15.590207612148067 | MEDIUM |
| BDSX | 56.007 | CANDIDATE | BUY | STABLE_RANGE | 26.885881709707448 | [16.71, 21.22, 30.95] | [12.14, 8.06, 6.33] | 2.6313711359230436 | 3 | STABLE_3_OF_3 | [18, 7, 17] | [11, 6, 5] | [10, 10, 13] | [8, 7, 16] | 2.041666666666667 | DISSIPATING | False | 30.952376897643184 | 19.17085310979266 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 22 | 29.491175055845815 | LOW |
| ESTC | 55.997 | CANDIDATE | NO_TRADE | IRREGULAR | 6.5829120153477305 | [3.26, 13.61, 6.58] | [5.63, 16.18, 7.2] | 0.914654615645352 | 2 | WATCH_2_OF_3 | [7, 7, 6] | [4, 9, 8] | [3, 10, 5] | [2, 14, 8] | 0.75 | STABLE_OR_MIXED | False | 6.5829120153477305 | 11.293912648532865 | WATCH | NO_TRADE | MIXED | MIXED | 39 | 18.541065523954998 | MEDIUM |
| KARO | 55.974 | CANDIDATE | NO_TRADE | DOWNTREND | 10.467035058507722 | [4.23, 10.47, 7.92] | [7.71, 9.46, 7.66] | 1.0270871397776569 | 2 | WATCH_2_OF_3 | [20, 10, 23] | [14, 17, 13] | [15, 12, 25] | [24, 19, 14] | 1.1090225563909775 | STABLE_OR_MIXED | True | 7.922628828805811 | 8.476293333244135 | WATCH | NO_TRADE | FALLING | FALLING | 32.0 | 13.324225985173877 | MEDIUM |
| LEN | 55.636 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.582510426823253 | [3.2, 8.58, 3.8] | [4.25, 23.79, 7.09] | 0.5362684983338827 | 1 | UNSTABLE | [3, 12, 9] | [12, 17, 2] | [3, 9, 12] | [11, 7, 14] | 0.7840909090909092 | DISSIPATING | False | 3.7997923709053305 | 7.529771510816499 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 31 | 12.792253413911897 | MEDIUM |
| LRN | 55.543 | CANDIDATE | NO_TRADE | INSUFFICIENT | 7.470754068119501 | [3.89, 8.72, 7.47] | [5.62, 2.91, 5.58] | 1.338140357606088 | 2 | WATCH_2_OF_3 | [10, 6, 5] | [9, 5, 4] | [2, 11, 5] | [16, 3, 6] | 1.0166666666666666 | STABLE_OR_MIXED | False | 7.470754068119501 | 7.831008335823822 | WATCH | NO_TRADE | INSUFFICIENT | FALLING | 28 | 14.829749900456019 | MEDIUM |
| WW | 55.147 | CANDIDATE | NO_TRADE | DOWNTREND | 42.53946511730844 | [5.85, 18.96, 42.54] | [14.29, 11.37, 12.57] | 1.5089634616759928 | 3 | STABLE_3_OF_3 | [5, 4, 14] | [5, 11, 6] | [7, 3, 9] | [5, 12, 5] | 1.1166666666666667 | STABLE_OR_MIXED | False | 42.53946511730844 | 16.159970719525717 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.0 | 33.60571986386714 | LOW |
| CRWV | 55.130 | CANDIDATE | BUY | STABLE_RANGE | 15.743501503733548 | [22.32, 28.31, 4.61] | [17.88, 7.16, 39.19] | 1.248802030915458 | 2 | UNSTABLE | [8, 7, 4] | [9, 4, 6] | [3, 8, 4] | [6, 3, 11] | 0.9166666666666667 | STABLE_OR_MIXED | False | 4.613326819923924 | 18.641607783076175 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | MIXED | 25 | 34.00256773530717 | LOW |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 2 of 69 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| ALKT | 60.883 | 11.270981787489042 | [14.68, 11.27, 5.34] | [9.97, 7.18, 16.75] | 1.1301276186000886 | 3 | [11, 13, 11] | [5, 19, 11] | [10, 15, 13] | [5, 14, 13] | 1.0 | 11.618537959239642 |
| HXL | 45.095 | 8.900172320530842 | [9.19, 7.13, 8.9] | [3.54, 3.25, 3.36] | 2.6485905165631625 | 3 | [12, 12, 20] | [15, 19, 14] | [17, 15, 13] | [21, 14, 5] | 0.9357142857142857 | 6.8506933047185194 |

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
    "observations": 546,
    "positive_net_pct": 35.714285714285715,
    "average_net_pct": -1.7151206414864584,
    "average_positive_pct": 4.5625713461924295,
    "average_nonpositive_pct": -5.202727301308063,
    "benchmark_pairs": 546,
    "average_excess_pct": -0.34730273951896845,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 3091,
    "positive_net_pct": 42.251698479456486,
    "average_net_pct": -1.0567283232779898,
    "average_positive_pct": 6.500599376310846,
    "average_nonpositive_pct": -6.586067245218071,
    "benchmark_pairs": 3091,
    "average_excess_pct": 0.3391400767369315,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 359,
    "positive_net_pct": 42.33983286908078,
    "average_net_pct": -1.8547951550456685,
    "average_positive_pct": 5.356048775024007,
    "average_nonpositive_pct": -7.14971436939635,
    "benchmark_pairs": 359,
    "average_excess_pct": -0.5447195462902619,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 477,
    "positive_net_pct": 43.39622641509434,
    "average_net_pct": -2.3412635655354164,
    "average_positive_pct": 5.466799480668476,
    "average_nonpositive_pct": -8.327445234291728,
    "benchmark_pairs": 477,
    "average_excess_pct": -0.2118958028494097,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 2722,
    "positive_net_pct": 40.55841293166789,
    "average_net_pct": -1.8074583885092828,
    "average_positive_pct": 9.141280722282941,
    "average_nonpositive_pct": -9.278044283635763,
    "benchmark_pairs": 2722,
    "average_excess_pct": 0.5890114820995995,
    "worst_adverse_excursion_pct": -90.10638271901553
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 320,
    "positive_net_pct": 48.75,
    "average_net_pct": -1.3776115498131625,
    "average_positive_pct": 7.3067616074799755,
    "average_nonpositive_pct": -9.638356748213958,
    "benchmark_pairs": 320,
    "average_excess_pct": 0.6075131310855875,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 334,
    "positive_net_pct": 43.41317365269461,
    "average_net_pct": -4.566253525055109,
    "average_positive_pct": 7.000845518912472,
    "average_nonpositive_pct": -13.440482950321234,
    "benchmark_pairs": 334,
    "average_excess_pct": 0.07651371384462222,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 2004,
    "positive_net_pct": 35.37924151696607,
    "average_net_pct": -4.394912710467182,
    "average_positive_pct": 13.36328304086313,
    "average_nonpositive_pct": -14.117353473164629,
    "benchmark_pairs": 2004,
    "average_excess_pct": 0.18468788166541325,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 231,
    "positive_net_pct": 39.39393939393939,
    "average_net_pct": -3.4790365303764164,
    "average_positive_pct": 11.997840320919115,
    "average_nonpositive_pct": -13.53900648371851,
    "benchmark_pairs": 231,
    "average_excess_pct": 1.0859525056475536,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 192,
    "positive_net_pct": 44.791666666666664,
    "average_net_pct": -7.503677890885423,
    "average_positive_pct": 6.586366583818139,
    "average_nonpositive_pct": -18.93522340809774,
    "benchmark_pairs": 192,
    "average_excess_pct": -1.2682829099522064,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1250,
    "positive_net_pct": 35.76,
    "average_net_pct": -5.435574782828712,
    "average_positive_pct": 15.52759728568823,
    "average_nonpositive_pct": -17.104986880745358,
    "benchmark_pairs": 1250,
    "average_excess_pct": 0.9809008989829997,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 144,
    "positive_net_pct": 41.666666666666664,
    "average_net_pct": -6.7490617679408995,
    "average_positive_pct": 11.195946945329151,
    "average_nonpositive_pct": -19.566925134562375,
    "benchmark_pairs": 144,
    "average_excess_pct": -0.35868625610160465,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
- NXTC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- PCRX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ARL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MS.PRE: ValueError: EMPTY_PROVIDER_RESPONSE
- OGN: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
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
- ALIS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- PSNL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- CRMT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PBK: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- FULC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- JACS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RPID: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- ARTC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BDL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- BIII: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- CCHH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GWH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- KWY: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MHLA: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- MPV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- NMI: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RDIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SAGU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SLE: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WENC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- WPAC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
