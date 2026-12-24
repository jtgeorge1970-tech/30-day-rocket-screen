# OFTS daily research

Market session: 2026-12-23
Selected: 1932; refreshed: 1830; refresh errors: 118
Qualified prediction cohorts saved: 45; current coverage: 1830/1932
Outcome counts: {'CORPORATE_ACTION_REVIEW': 154, 'INELIGIBLE_DATA': 7860, 'MATURE': 16826, 'MISSING_SESSIONS': 70, 'PENDING': 9680}
Cycle fingerprints saved: 994/1932
Signal states: BUY=17, SELL=8, NO_TRADE=1907
Cycle ledger: pending entries=0; open positions=32; closed trades=70; SPY pairs=70
Cycle-speed report card: READY; closed forward trades=70; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 7.628335782478723-68.98797005101044; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 287, '40_TO_49_999': 453, '50_TO_59_999': 233, '60_TO_69_999': 21, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=4; viability NO_TRADE=981
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=793; REVIEW=201; INSUFFICIENT=690
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| PPHC | 68.988 | CANDIDATE | NO_TRADE | INSUFFICIENT | 10.288458981457449 | [15.17, 7.55, 11.79] | [9.01, 31.32, 3.82] | 1.3084257301411626 | 3 | STABLE_3_OF_3 | [6, 2, 6] | [15, 18, 13] | [6, 5, 5] | [15, 21, 3] | 0.3666666666666667 | STABLE_OR_MIXED | False | 11.789929158250034 | 11.94686223389497 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 34 | 29.984515960199175 | HIGH |
| EIKN | 63.729 | CANDIDATE | NO_TRADE | DOWNTREND | 15.495867280065756 | [6.48, 17.78, 15.5] | [14.21, 31.22, 4.12] | 1.0903117541986047 | 3 | STABLE_3_OF_3 | [2, 4, 2] | [5, 15, 4] | [2, 4, 2] | [4, 11, 11] | 0.2909090909090909 | STABLE_OR_MIXED | False | 15.495867280065756 | 14.557614420374165 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 30 | 33.6680387489235 | MEDIUM |
| PROF | 63.166 | CANDIDATE | NO_TRADE | STABLE_RANGE | 17.41424417031969 | [14.1, 18.81, 13.58] | [8.57, 27.64, 29.01] | 0.510072391841975 | 3 | STABLE_3_OF_3 | [5, 11, 14] | [11, 4, 17] | [8, 11, 13] | [7, 9, 13] | 1.1111111111111112 | DISSIPATING | False | 13.578272740485108 | 12.231550614835456 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 31.0 | 27.976875215954877 | MEDIUM |
| NBR | 62.790 | CANDIDATE | NO_TRADE | DOWNTREND | 17.249313041698255 | [16.68, 18.57, 17.25] | [2.68, 7.61, 6.06] | 2.8459520397219427 | 3 | STABLE_3_OF_3 | [7, 10, 11] | [8, 14, 12] | [10, 11, 16] | [11, 12, 5] | 0.9166666666666667 | STABLE_OR_MIXED | False | 17.249313041698255 | 10.532911506613319 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 16 | 17.095123029099092 | MEDIUM |
| VIRT | 62.374 | CANDIDATE | NO_TRADE | IRREGULAR | 9.90936156644604 | [11.06, 9.75, 9.91] | [20.99, 3.48, 12.41] | 0.7986220144987646 | 3 | STABLE_3_OF_3 | [12, 6, 7] | [30, 8, 20] | [12, 7, 9] | [33, 12, 15] | 0.475 | STABLE_OR_MIXED | False | 9.90936156644604 | 11.614628804155393 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 41 | 18.879303952149773 | MEDIUM |
| AGBK | 62.165 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.610591157293705 | [3.91, 8.84, 13.61] | [4.26, 9.94, 31.39] | 0.8897295459445116 | 2 | WATCH_2_OF_3 | [3, 4, 4] | [3, 6, 8] | [4, 2, 14] | [2, 8, 7] | 0.6190476190476191 | STABLE_OR_MIXED | False | 13.610591157293705 | 11.12371721957828 | WATCH | NO_TRADE | FALLING | MIXED | 21.0 | 17.531831098581428 | MEDIUM |
| TRNS | 62.130 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.14238472761752 | [25.28, 9.15, 20.02] | [5.38, 7.42, 9.97] | 2.6986292949909716 | 3 | STABLE_3_OF_3 | [4, 3, 15] | [9, 12, 6] | [4, 11, 16] | [14, 4, 6] | 1.1388888888888888 | STABLE_OR_MIXED | False | 20.017210246316928 | 8.977738758163207 | CYCLE_TIMING | NO_TRADE | RISING | MIXED | 33 | 18.635039410029545 | MEDIUM |
| FRD | 61.782 | CANDIDATE | NO_TRADE | DOWNTREND | 14.827055090554431 | [6.25, 10.76, 15.02] | [3.26, 12.54, 4.99] | 2.1563735999921967 | 3 | STABLE_3_OF_3 | [7, 8, 13] | [8, 14, 9] | [10, 11, 13] | [10, 12, 4] | 0.9944444444444445 | STABLE_OR_MIXED | False | 15.019404381012723 | 10.43964816286556 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 26.5 | 14.003201817679889 | MEDIUM |
| BMHL | 61.432 | CANDIDATE | NO_TRADE | STABLE_RANGE | 4.675320332398858 | [5.84, 12.79, 12.9] | [9.7, 10.75, 4.65] | 1.3185830862323094 | 3 | STABLE_3_OF_3 | [5, 16, 3] | [8, 10, 4] | [5, 14, 3] | [9, 6, 5] | 0.7291666666666667 | STABLE_OR_MIXED | False | 12.90322016794596 | 8.930378651557746 | TOO_SMALL | NO_TRADE | FALLING | MIXED | 13 | 14.908922927050138 | MEDIUM |
| CTS | 61.193 | CANDIDATE | NO_TRADE | STABLE_RANGE | 5.451253798991096 | [10.58, 2.58, 5.86] | [2.71, 9.11, 6.89] | 0.8499141586650243 | 2 | WATCH_2_OF_3 | [7, 4, 2] | [3, 6, 8] | [8, 3, 3] | [4, 11, 2] | 0.7083333333333333 | STABLE_OR_MIXED | False | 5.857741587515242 | 8.569814973054982 | WATCH | NO_TRADE | MIXED | MIXED | 35 | 13.880901218530127 | MEDIUM |
| AXTI | 61.174 | CANDIDATE | NO_TRADE | IRREGULAR | 16.108683146553226 | [7.51, 3.78, 30.11] | [19.49, 24.37, 26.76] | 0.3081781260486452 | 2 | WATCH_2_OF_3 | [2, 4, 7] | [2, 8, 5] | [4, 5, 5] | [8, 2, 5] | 0.9 | DISSIPATING | False | 30.113638963471633 | 20.968400256419397 | WATCH | NO_TRADE | MIXED | RISING | 16.0 | 34.57794670183938 | MEDIUM |
| GLXY | 60.427 | CANDIDATE | NO_TRADE | DOWNTREND | 18.53568125181465 | [9.78, 8.99, 23.78] | [15.35, 23.04, 11.85] | 0.6372411585675571 | 3 | STABLE_3_OF_3 | [5, 6, 7] | [4, 6, 8] | [2, 9, 5] | [6, 3, 11] | 0.9166666666666667 | DISSIPATING | False | 23.777021179273095 | 14.985783261642029 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 27.5 | 32.00628895502275 | MEDIUM |
| ASAN | 60.294 | CANDIDATE | NO_TRADE | IRREGULAR | 13.151926162682571 | [5.24, 13.15, 5.23] | [4.3, 26.61, 21.91] | 0.23938436435494395 | 3 | STABLE_3_OF_3 | [8, 16, 14] | [4, 16, 6] | [11, 14, 17] | [9, 5, 13] | 1.9444444444444446 | DISSIPATING | True | 5.234154622916409 | 14.72460290914723 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 33 | 24.467612574741906 | HIGH |
| ATGL | 60.168 | CANDIDATE | NO_TRADE | IRREGULAR | 5.714287076677593 | [8.5, 16.67, 12.12] | [6.08, 18.17, 3.61] | 1.9944902128345618 | 3 | STABLE_3_OF_3 | [11, 8, 4] | [4, 4, 4] | [9, 4, 3] | [4, 4, 9] | 1.5 | STABLE_OR_MIXED | False | 12.12121518628113 | 19.065849470325308 | FADING | NO_TRADE | MIXED | MIXED | 22 | 31.890384715763037 | MEDIUM |
| ALKT | 60.095 | CANDIDATE | NO_TRADE | STABLE_RANGE | 6.0796676718966935 | [14.68, 11.27, 5.34] | [9.97, 7.18, 16.75] | 1.1301276186000886 | 3 | STABLE_3_OF_3 | [11, 13, 11] | [5, 19, 11] | [15, 13, 4] | [14, 13, 10] | 1.0 | STABLE_OR_MIXED | False | 5.344527493117024 | 11.443840205803022 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 28 | 19.143881255098826 | MEDIUM |
| SLNG | 60.045 | CANDIDATE | BUY | STABLE_RANGE | 14.646462578759412 | [9.22, 5.04, 18.05] | [12.63, 3.99, 4.38] | 2.10555770828417 | 3 | STABLE_3_OF_3 | [11, 3, 13] | [15, 2, 10] | [4, 8, 11] | [7, 8, 11] | 1.05 | STABLE_OR_MIXED | False | 18.047333563381397 | 13.75921406140215 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 20 | 19.022967531096484 | MEDIUM |
| BUDA | 59.857 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.440002441406259 | [4.69, 10.82, 9.44] | [9.39, 11.6, 31.35] | 0.8135794469063685 | 2 | WATCH_2_OF_3 | [3, 3, 3] | [12, 6, 17] | [10, 2, 3] | [14, 9, 12] | 0.25 | STABLE_OR_MIXED | False | 9.440002441406259 | 11.448663125877518 | WATCH | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 38 | 29.480295524185408 | HIGH |
| TLN | 59.754 | CANDIDATE | NO_TRADE | STABLE_UPTREND | 5.436387020548905 | [9.58, 14.55, 3.57] | [6.39, 7.29, 22.28] | 1.3139839072601758 | 2 | UNSTABLE | [7, 7, 4] | [12, 3, 7] | [2, 9, 2] | [6, 3, 11] | 0.6666666666666666 | STABLE_OR_MIXED | False | 3.5675226901022095 | 11.398870009019252 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 20 | 20.35840112770681 | MEDIUM |
| KRNT | 59.722 | CANDIDATE | NO_TRADE | STABLE_RANGE | 20.595137560607224 | [7.31, 8.9, 20.6] | [3.5, 23.39, 20.7] | 0.42983382954354576 | 3 | STABLE_3_OF_3 | [11, 9, 16] | [12, 14, 40] | [14, 9, 18] | [4, 39, 17] | 0.8046218487394958 | DISSIPATING | True | 20.595137560607224 | 11.712628386084162 | DISSIPATING | NO_TRADE | MIXED | MIXED | 40.0 | 20.0232856399965 | HIGH |
| EPSN | 59.651 | CANDIDATE | NO_TRADE | STABLE_RANGE | 4.570384087551139 | [5.03, 14.92, 4.21] | [3.05, 5.75, 10.24] | 0.8747416234578972 | 2 | UNSTABLE | [9, 8, 10] | [5, 14, 16] | [11, 8, 7] | [12, 6, 19] | 0.6547619047619048 | STABLE_OR_MIXED | False | 4.214564671864318 | 9.189969226431177 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | MIXED | 36.5 | 15.339804800463085 | MEDIUM |
| BHVN | 59.504 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.056140591561699 | [25.83, 6.24, 7.06] | [18.8, 9.57, 5.81] | 0.7374462944155815 | 3 | STABLE_3_OF_3 | [7, 4, 8] | [5, 7, 8] | [2, 9, 6] | [5, 9, 9] | 0.8333333333333333 | STABLE_OR_MIXED | False | 7.056140591561699 | 12.27679423470559 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 25.5 | 23.588336128346153 | MEDIUM |
| MTUS | 59.405 | CANDIDATE | NO_TRADE | DOWNTREND | 11.284726188966365 | [6.51, 11.48, 11.27] | [3.47, 12.88, 5.91] | 1.907877010796455 | 3 | STABLE_3_OF_3 | [8, 9, 15] | [8, 12, 10] | [10, 11, 17] | [5, 13, 10] | 1.0 | STABLE_OR_MIXED | False | 11.268518890949819 | 8.496777481844692 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 23.5 | 13.147413285138798 | MEDIUM |
| WYFI | 59.380 | CANDIDATE | NO_TRADE | STABLE_RANGE | 29.97601863621373 | [16.22, 72.15, 29.98] | [13.28, 22.69, 13.25] | 2.2567320547748015 | 3 | STABLE_3_OF_3 | [8, 7, 11] | [4, 4, 2] | [8, 3, 10] | [5, 3, 3] | 2.333333333333333 | DISSIPATING | False | 29.97601863621373 | 19.63033626966638 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 15.5 | 34.28811907383199 | MEDIUM |
| RFAI | 59.256 | CANDIDATE | NO_TRADE | STABLE_RANGE | 14.2312566943515 | [3.73, 15.35, 14.23] | [18.75, 25.64, 10.76] | 0.75900035703208 | 2 | WATCH_2_OF_3 | [5, 8, 2] | [3, 8, 4] | [5, 4, 8] | [3, 6, 5] | 1.125 | STABLE_OR_MIXED | False | 14.2312566943515 | 33.640670090388866 | WATCH | NO_TRADE | MIXED | MIXED | 10.5 | 27.0967791157384 | MEDIUM |
| NYAX | 59.252 | CANDIDATE | BUY | STABLE_UPTREND | 4.4580781945826375 | [4.98, 15.12, 4.46] | [3.19, 14.84, 4.03] | 1.2363299019558154 | 1 | UNSTABLE | [4, 6, 7] | [6, 5, 5] | [3, 10, 7] | [4, 8, 3] | 1.475 | STABLE_OR_MIXED | False | 4.4580781945826375 | 8.917186137743201 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 22 | 16.312324542859397 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 4 of 619 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| AIRT | 55.319 | 8.345806884515106 | [17.56, 24.69, 7.59] | [5.1, 11.53, 9.94] | 1.7674395239623473 | 3 | [22, 12, 9] | [5, 6, 16] | [19, 9, 11] | [2, 12, 18] | 1.4583333333333333 | 10.560895655730997 |
| LAKE | 53.470 | 26.296746866190524 | [7.17, 26.3, 16.54] | [8.92, 19.13, 5.5] | 1.854042629764408 | 3 | [13, 15, 11] | [15, 6, 14] | [10, 12, 19] | [14, 14, 12] | 0.8928571428571428 | 12.587832270661586 |
| NGL | 50.898 | 15.214065617168004 | [6.85, 15.21, 21.55] | [16.17, 10.52, 13.5] | 1.1272242190142705 | 3 | [8, 15, 12] | [10, 23, 19] | [18, 9, 17] | [19, 26, 8] | 0.763157894736842 | 11.581461364493164 |
| AUDC | 48.190 | 10.341261552329307 | [29.57, 18.95, 13.23] | [3.6, 12.11, 6.79] | 2.7906465373204883 | 3 | [42, 12, 12] | [10, 14, 9] | [40, 11, 16] | [6, 15, 14] | 1.1714285714285713 | 10.76765768513919 |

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
    "observations": 545,
    "positive_net_pct": 43.30275229357798,
    "average_net_pct": -2.2634038355211503,
    "average_positive_pct": 5.508480497617104,
    "average_nonpositive_pct": -8.199211934617022,
    "benchmark_pairs": 545,
    "average_excess_pct": -0.4365121247404819,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 3082,
    "positive_net_pct": 39.227774172615185,
    "average_net_pct": -1.9760766682059265,
    "average_positive_pct": 9.045903558632642,
    "average_nonpositive_pct": -9.090638384301956,
    "benchmark_pairs": 3082,
    "average_excess_pct": 0.10173310009702305,
    "worst_adverse_excursion_pct": -90.10638271901553
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 359,
    "positive_net_pct": 46.239554317548745,
    "average_net_pct": -1.5701946068694155,
    "average_positive_pct": 7.270106313698531,
    "average_nonpositive_pct": -9.173769491917504,
    "benchmark_pairs": 359,
    "average_excess_pct": 0.14126694808216395,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 412,
    "positive_net_pct": 45.87378640776699,
    "average_net_pct": -3.383859908933217,
    "average_positive_pct": 7.343433462366718,
    "average_nonpositive_pct": -12.475601824519243,
    "benchmark_pairs": 412,
    "average_excess_pct": 0.11744995313228342,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 2338,
    "positive_net_pct": 36.954662104362704,
    "average_net_pct": -3.7540527641927803,
    "average_positive_pct": 12.88145841811692,
    "average_nonpositive_pct": -13.505125804569706,
    "benchmark_pairs": 2338,
    "average_excess_pct": 0.009969507074674203,
    "worst_adverse_excursion_pct": -96.258503494454
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 281,
    "positive_net_pct": 43.06049822064057,
    "average_net_pct": -2.693391847084266,
    "average_positive_pct": 11.486643087204586,
    "average_nonpositive_pct": -13.417043266140212,
    "benchmark_pairs": 281,
    "average_excess_pct": 0.8483137348295566,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 257,
    "positive_net_pct": 41.63424124513619,
    "average_net_pct": -7.426988339820953,
    "average_positive_pct": 7.073928464356668,
    "average_nonpositive_pct": -17.77097566013433,
    "benchmark_pairs": 257,
    "average_excess_pct": -1.9781443890772734,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 1632,
    "positive_net_pct": 34.31372549019608,
    "average_net_pct": -5.7177720893948285,
    "average_positive_pct": 15.03324735067974,
    "average_nonpositive_pct": -16.55785687152333,
    "benchmark_pairs": 1632,
    "average_excess_pct": -0.11778015051740039,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 182,
    "positive_net_pct": 39.56043956043956,
    "average_net_pct": -4.743931900489097,
    "average_positive_pct": 14.54179318280621,
    "average_nonpositive_pct": -17.367315591373313,
    "benchmark_pairs": 182,
    "average_excess_pct": 0.9027982750357068,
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
- ACH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- AYTU: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- BH.A: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- CIG.C: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GCDT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- INV: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- MKTX: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RDIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- RYET: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- SITC: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- SOS: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- TGHL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- TRIB: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- UHAL.B: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- WLY: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- XPON: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
