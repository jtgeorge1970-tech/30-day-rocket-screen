# OFTS daily research

Market session: 2026-12-17
Selected: 215; refreshed: 126; refresh errors: 92
Qualified prediction cohorts saved: 45; current coverage: 126/215
Outcome counts: {'CORPORATE_ACTION_REVIEW': 136, 'INELIGIBLE_DATA': 7860, 'MATURE': 15298, 'MISSING_SESSIONS': 59, 'PENDING': 11237}
Cycle fingerprints saved: 98/215
Signal states: BUY=6, SELL=0, NO_TRADE=209
Cycle ledger: pending entries=0; open positions=32; closed trades=70; SPY pairs=70
Cycle-speed report card: READY; closed forward trades=70; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 11.306542618007484-65.08152402480748; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 11, '40_TO_49_999': 39, '50_TO_59_999': 41, '60_TO_69_999': 7, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=0; viability NO_TRADE=97
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=66; REVIEW=32; INSUFFICIENT=52
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| ASAN | 65.082 | CANDIDATE | NO_TRADE | IRREGULAR | 24.226808980432878 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [11, 14, 17] | [9, 5, 13] | 1.1111111111111112 | DISSIPATING | False | 13.151926162682571 | 15.020468510970044 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33 | 26.703260639556056 | MEDIUM |
| TLN | 62.108 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 5.436387020548905 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [2, 9, 2] | [6, 3, 11] | 0.6666666666666666 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.521733801481654 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 20.0 | 20.36604803041353 | MEDIUM |
| GAP | 62.005 | CANDIDATE | NO_TRADE | IRREGULAR | 15.474578036644093 | [8.0, 3.49, 26.02] | [5.69, 3.84, 5.48] | 1.459488873156669 | 2 | WATCH_2_OF_3 | [4, 3, 13] | [5, 9, 8] | [5, 3, 9] | [12, 8, 9] | 0.5277777777777778 | STABLE_OR_MIXED | False | 26.024476590671842 | 9.208323063450669 | WATCH | NO_TRADE | FALLING | MIXED | 31 | 18.55103163664811 | MEDIUM |
| TRNS | 61.405 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.14238472761752 | [25.28, 9.15, 20.02] | [5.38, 7.42, 9.97] | 2.6986292949909716 | 3 | STABLE_3_OF_3 | [4, 3, 15] | [9, 12, 6] | [4, 11, 16] | [14, 4, 6] | 1.1388888888888888 | STABLE_OR_MIXED | False | 20.017210246316928 | 9.492903278860632 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 33 | 18.635039410029545 | MEDIUM |
| GLXY | 60.452 | CANDIDATE | BUY | DOWNTREND | 18.53568125181465 | [11.85, 9.78, 8.99] | [30.04, 15.35, 23.04] | 0.4247172297411883 | 3 | STABLE_3_OF_3 | [8, 5, 6] | [5, 4, 6] | [2, 9, 5] | [6, 3, 11] | 1.0166666666666666 | DISSIPATING | False | 8.989902804207194 | 14.79154092331765 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 27.5 | 32.00628895502275 | MEDIUM |
| BETA | 59.986 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.929499313503875 | [18.59, 22.29, 3.73] | [6.33, 15.34, 26.68] | 1.2114754409543698 | 2 | UNSTABLE | [3, 17, 4] | [4, 8, 6] | [6, 13, 8] | [5, 3, 7] | 1.1333333333333333 | STABLE_OR_MIXED | False | 3.72706191872485 | 13.224253730328222 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | FALLING | 29 | 31.410984045587053 | MEDIUM |
| SGML | 59.586 | CANDIDATE | NO_TRADE | DOWNTREND | 16.963229577794937 | [14.36, 19.1, 8.08] | [12.97, 7.87, 11.21] | 1.2807131560848177 | 3 | STABLE_3_OF_3 | [10, 6, 5] | [8, 6, 3] | [2, 9, 5] | [7, 3, 11] | 0.8571428571428572 | STABLE_OR_MIXED | False | 8.076924346607782 | 15.354949772104675 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.5 | 26.420078661121916 | MEDIUM |
| WRBY | 58.697 | CANDIDATE | NO_TRADE | INSUFFICIENT | 7.787067722877428 | [8.87, 7.79, 6.56] | [6.29, 11.01, 41.9] | 0.7071991572847357 | 3 | STABLE_3_OF_3 | [7, 14, 2] | [9, 8, 11] | [9, 8, 8] | [8, 6, 13] | 0.8888888888888888 | STABLE_OR_MIXED | False | 6.556626960990131 | 12.512198491026675 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 33.0 | 26.538326823170223 | HIGH |
| CD | 58.420 | CANDIDATE | NO_TRADE | STABLE_RANGE | 29.94791361076441 | [16.23, 29.95, 48.31] | [5.83, 9.84, 54.74] | 3.0447055090577675 | 3 | STABLE_3_OF_3 | [4, 4, 7] | [3, 7, 4] | [3, 6, 4] | [3, 7, 3] | 1.1666666666666665 | STABLE_OR_MIXED | False | 48.31461501895093 | 20.337615698125386 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 14.5 | 35.00000127724241 | MEDIUM |
| RMBS | 58.356 | CANDIDATE | NO_TRADE | IRREGULAR | 5.5655752924003155 | [14.06, 22.27, 5.57] | [6.28, 4.96, 22.5] | 2.2386496567033323 | 3 | STABLE_3_OF_3 | [8, 7, 4] | [5, 4, 6] | [2, 7, 4] | [6, 3, 11] | 1.0333333333333332 | STABLE_OR_MIXED | False | 5.5655752924003155 | 14.07540407097375 | FADING | NO_TRADE | MIXED | FALLING | 27 | 24.009523490473924 | MEDIUM |
| BOLT | 57.789 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.859160334822214 | [5.29, 13.85, 9.86] | [6.53, 7.75, 59.18] | 1.2721499554383642 | 3 | STABLE_3_OF_3 | [6, 20, 9] | [2, 3, 4] | [14, 13, 4] | [2, 3, 8] | 3.6666666666666665 | DISSIPATING | False | 9.859160334822214 | 10.970506711406792 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | RISING | 31 | 24.03589597271901 | HIGH |
| YARW | 57.763 | CANDIDATE | NO_TRADE | DOWNTREND | 9.393064858397281 | [3.83, 6.19, 9.39] | [44.34, 47.75, 9.48] | 0.13958424050055102 | 2 | WATCH_2_OF_3 | [3, 2, 4] | [12, 10, 3] | [2, 3, 3] | [11, 6, 3] | 0.4 | DISSIPATING | False | 9.393064858397281 | 13.766950776897218 | WATCH | NO_TRADE | FALLING | FALLING | 36.5 | 45.79439252336449 | MEDIUM |
| WYFI | 57.293 | CANDIDATE | BUY | STABLE_RANGE | 25.469164742343864 | [13.25, 16.22, 72.15] | [24.68, 13.28, 22.69] | 0.7148008545355105 | 3 | STABLE_3_OF_3 | [2, 8, 7] | [24, 4, 4] | [8, 3, 10] | [5, 3, 3] | 2.208333333333333 | DISSIPATING | False | 72.15383969820464 | 19.66597990501837 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 16 | 34.65308544466677 | MEDIUM |
| RITM | 57.284 | CANDIDATE | NO_TRADE | INSUFFICIENT | 7.168457739978695 | [12.56, 11.8, 2.95] | [4.43, 3.1, 4.31] | 2.7372346952507405 | 2 | UNSTABLE | [14, 16, 11] | [11, 23, 17] | [24, 11, 6] | [30, 18, 3] | 0.7173202614379085 | STABLE_OR_MIXED | False | 2.9520266634666337 | 7.438129095921073 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | INSUFFICIENT | 80.0 | 15.590207612148067 | MEDIUM |
| SMP | 56.725 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.734633698810419 | [2.73, 3.62, 3.73] | [12.21, 2.91, 26.84] | 0.2963402181324908 | 0 | UNSTABLE | [10, 6, 5] | [20, 15, 27] | [24, 3, 7] | [16, 14, 18] | 0.36875 | DISSIPATING | False | 3.734633698810419 | 7.345008171837033 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 35 | 10.683870495550712 | HIGH |
| SGMT | 56.298 | CANDIDATE | NO_TRADE | STABLE_RANGE | 19.05286905778447 | [12.34, 25.11, 19.05] | [9.11, 5.89, 32.41] | 2.0912246569868818 | 3 | STABLE_3_OF_3 | [5, 10, 14] | [7, 2, 15] | [8, 11, 11] | [3, 11, 8] | 1.4017857142857144 | STABLE_OR_MIXED | False | 19.05286905778447 | 12.952826126597536 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 15.0 | 22.388055585333166 | MEDIUM |
| CING | 56.056 | CANDIDATE | NO_TRADE | DOWNTREND | 7.129458159104374 | [40.27, 18.18, 5.35] | [4.38, 26.83, 9.43] | 1.927271348664924 | 3 | STABLE_3_OF_3 | [6, 8, 3] | [17, 27, 11] | [7, 4, 9] | [20, 25, 14] | 0.3514705882352941 | STABLE_OR_MIXED | False | 5.353542495632846 | 15.578157690479602 | FADING | NO_TRADE | FALLING | FALLING | 30.5 | 25.724016720331832 | MEDIUM |
| RES | 55.997 | CANDIDATE | NO_TRADE | DOWNTREND | 4.850741521795499 | [10.54, 15.77, 4.85] | [8.35, 6.76, 11.79] | 1.26212710667608 | 2 | UNSTABLE | [12, 12, 5] | [7, 12, 5] | [8, 10, 6] | [11, 5, 13] | 1.2207792207792207 | STABLE_OR_MIXED | False | 4.850741521795499 | 9.76089193736286 | TOO_SMALL_UPSIDE | NO_TRADE | FALLING | FALLING | 29.0 | 16.59750384660168 | MEDIUM |
| LEN | 55.537 | CANDIDATE | NO_TRADE | STABLE_RANGE | 8.582510426823253 | [3.2, 8.58, 3.8] | [4.25, 23.79, 7.09] | 0.5362684983338827 | 1 | UNSTABLE | [3, 12, 9] | [12, 17, 2] | [3, 9, 12] | [11, 7, 14] | 0.7840909090909092 | DISSIPATING | False | 3.7997923709053305 | 7.8465948929458635 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 31 | 12.792253413911897 | MEDIUM |
| POWL | 55.258 | CANDIDATE | BUY | STABLE_RANGE | 12.75312444685638 | [9.31, 19.01, 5.21] | [11.79, 6.06, 26.94] | 0.7898498560706134 | 3 | STABLE_3_OF_3 | [2, 7, 4] | [17, 3, 12] | [2, 9, 5] | [7, 3, 11] | 0.5238095238095238 | STABLE_OR_MIXED | False | 5.209910004595275 | 12.827156121322348 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 41 | 24.283328008968667 | HIGH |
| GLSI | 54.985 | CANDIDATE | NO_TRADE | STABLE_RANGE | 25.46973437880462 | [12.76, 49.56, 25.47] | [17.37, 13.88, 22.74] | 1.4662044504184901 | 3 | STABLE_3_OF_3 | [7, 7, 9] | [10, 7, 6] | [7, 7, 13] | [6, 4, 10] | 1.0833333333333335 | STABLE_OR_MIXED | False | 25.46973437880462 | 18.382290414432138 | CYCLE_TIMING | NO_TRADE | RISING | FALLING | 21 | 28.03240100746764 | LOW |
| DNA | 54.959 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.89914020337779 | [3.89, 13.39, 5.57] | [37.18, 18.27, 24.2] | 0.23025482697169786 | 2 | WATCH_2_OF_3 | [10, 7, 3] | [13, 5, 3] | [3, 7, 6] | [7, 3, 11] | 1.1285714285714286 | DISSIPATING | False | 5.571426664079948 | 16.040163533836726 | WATCH | NO_TRADE | FALLING | RISING | 20.0 | 27.309778744323232 | MEDIUM |
| ALKT | 54.623 | CANDIDATE | NO_TRADE | STABLE_RANGE | 6.0796676718966935 | [14.68, 11.27, 5.34] | [9.97, 7.18, 16.75] | 1.1301276186000886 | 3 | STABLE_3_OF_3 | [11, 13, 11] | [20, 19, 11] | [15, 13, 4] | [14, 13, 10] | 0.7894736842105263 | STABLE_OR_MIXED | False | 5.344527493117024 | 11.849780219950203 | FADING | NO_TRADE | FALLING | MIXED | 29 | 19.928268003073924 | MEDIUM |
| CUE | 54.616 | CANDIDATE | NO_TRADE | IRREGULAR | 23.30507960890731 | [128.92, 18.01, 23.31] | [7.42, 11.83, 68.2] | 1.9705382838717571 | 3 | STABLE_3_OF_3 | [6, 2, 6] | [3, 4, 7] | [5, 6, 6] | [3, 8, 3] | 1.75 | DISSIPATING | False | 23.30507960890731 | 26.997359422456586 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 17.5 | 32.024350195031495 | MEDIUM |
| INTR | 54.550 | CANDIDATE | NO_TRADE | IRREGULAR | 19.53782059784157 | [6.68, 9.79, 32.22] | [4.11, 53.57, 7.88] | 1.2429369444599776 | 3 | STABLE_3_OF_3 | [3, 15, 10] | [7, 15, 6] | [10, 11, 17] | [6, 14, 4] | 1.630952380952381 | DISSIPATING | False | 32.22223208274397 | 10.427587666337066 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 31.0 | 16.139770883324534 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 0 of 77 scored CANDIDATE names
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
    "observations": 561,
    "positive_net_pct": 36.007130124777184,
    "average_net_pct": -1.6661511354937455,
    "average_positive_pct": 4.532560903646947,
    "average_nonpositive_pct": -5.154005820469846,
    "benchmark_pairs": 561,
    "average_excess_pct": -0.3915679482997159,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 3162,
    "positive_net_pct": 42.15686274509804,
    "average_net_pct": -1.014503422896192,
    "average_positive_pct": 6.534120088340711,
    "average_nonpositive_pct": -6.516042592102762,
    "benchmark_pairs": 3162,
    "average_excess_pct": 0.30413217721956953,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 368,
    "positive_net_pct": 42.66304347826087,
    "average_net_pct": -1.8248951383862566,
    "average_positive_pct": 5.273264590981835,
    "average_nonpositive_pct": -7.106464226115123,
    "benchmark_pairs": 368,
    "average_excess_pct": -0.5986867153749749,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 490,
    "positive_net_pct": 43.06122448979592,
    "average_net_pct": -2.348608453103724,
    "average_positive_pct": 5.433640584191436,
    "average_nonpositive_pct": -8.234108621093963,
    "benchmark_pairs": 490,
    "average_excess_pct": -0.21632677434459255,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 2795,
    "positive_net_pct": 40.10733452593918,
    "average_net_pct": -1.8626312704609425,
    "average_positive_pct": 9.13723716223515,
    "average_nonpositive_pct": -9.22873193536677,
    "benchmark_pairs": 2795,
    "average_excess_pct": 0.529731014555999,
    "worst_adverse_excursion_pct": -90.10638271901553
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 326,
    "positive_net_pct": 47.852760736196316,
    "average_net_pct": -1.473889458261816,
    "average_positive_pct": 7.3067616074799755,
    "average_nonpositive_pct": -9.531428083295468,
    "benchmark_pairs": 326,
    "average_excess_pct": 0.515911455207578,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 348,
    "positive_net_pct": 43.96551724137931,
    "average_net_pct": -4.405398155325645,
    "average_positive_pct": 6.852724942778871,
    "average_nonpositive_pct": -13.238694739992255,
    "benchmark_pairs": 348,
    "average_excess_pct": 0.15857628755622583,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 2072,
    "positive_net_pct": 35.52123552123552,
    "average_net_pct": -4.313823403917845,
    "average_positive_pct": 13.245699296949839,
    "average_nonpositive_pct": -13.987332915773091,
    "benchmark_pairs": 2072,
    "average_excess_pct": 0.20357303497273832,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 241,
    "positive_net_pct": 39.83402489626556,
    "average_net_pct": -3.452332603735949,
    "average_positive_pct": 11.927787057509882,
    "average_nonpositive_pct": -13.635032517388359,
    "benchmark_pairs": 241,
    "average_excess_pct": 1.0346155366924223,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 205,
    "positive_net_pct": 43.41463414634146,
    "average_net_pct": -7.42595184019864,
    "average_positive_pct": 6.503043956553125,
    "average_nonpositive_pct": -18.11285378770646,
    "benchmark_pairs": 205,
    "average_excess_pct": -1.1894730945162368,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1322,
    "positive_net_pct": 35.47655068078669,
    "average_net_pct": -5.497062338834662,
    "average_positive_pct": 15.511256127905455,
    "average_nonpositive_pct": -17.04794318397078,
    "benchmark_pairs": 1322,
    "average_excess_pct": 0.910481935533537,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 150,
    "positive_net_pct": 40.666666666666664,
    "average_net_pct": -6.720903897814791,
    "average_positive_pct": 11.579027263662049,
    "average_nonpositive_pct": -19.26355334556859,
    "benchmark_pairs": 150,
    "average_excess_pct": -0.3360440017545582,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
- NXTC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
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
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- RDIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
