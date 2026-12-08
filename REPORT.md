# OFTS daily research

Market session: 2026-12-07
Selected: 186; refreshed: 122; refresh errors: 68
Qualified prediction cohorts saved: 41; current coverage: 122/186
Outcome counts: {'CORPORATE_ACTION_REVIEW': 95, 'INELIGIBLE_DATA': 6320, 'MATURE': 11544, 'MISSING_SESSIONS': 37, 'PENDING': 12609}
Cycle fingerprints saved: 136/228
Signal states: BUY=1, SELL=11, NO_TRADE=216
Cycle ledger: pending entries=1; open positions=49; closed trades=49; SPY pairs=49
Cycle-speed report card: READY; closed forward trades=49; groups=['MEDIUM_11_TO_25', 'SLOW_OVER_25']
Score scale: theoretical 0-100; observed 12.65111048609374-64.02628874659703; validated BUY threshold=NONE
Score distribution: {'BELOW_40': 19, '40_TO_49_999': 58, '50_TO_59_999': 48, '60_TO_69_999': 11, '70_TO_79_999': 0, '80_TO_89_999': 0, '90_TO_100': 0}
System actionability gate: RESEARCH_ONLY_NO_GO; OUT_OF_SAMPLE_PREDICTIVE_VALIDATION_NOT_VERIFIED
Production approval: NO. These are quality scores, not BUY signals.
Experimental recent viability v0.5: last three minor swings, last three UP legs, old-outlier dominance, peak/trough spacing 10-40 sessions, adjacent 3-vs-3 amplitude/cadence, and hypothetical capture after costs; NOT validated.
Experimental viable REVIEW=2; viability NO_TRADE=133
Experimental swing-health v0.1: last-four-leg stability and lower-high/lower-low deterioration (NOT validated for trading).
Experimental swing-health NO_TRADE=102; REVIEW=34; INSUFFICIENT=84
Forward returns use next-session open, exclude dividends, and assume 0.20% round-trip costs.
Overlapping observations are not independent trades. No portfolio win rate or drawdown claim.

| Symbol | Score | Classification | Legacy signal | Swing health | Last 3 swings | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Repeatability | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Comparison | Cycle timing | Latest UP % | Old avg | Viability | Experimental review | Highs | Lows | Cycle sessions | Median swing | Confidence |
|---|---:|---|---|---:|---|---:|---|---:|---:|---|---|---|---|---:|---:|---|
| TRNS | 62.296 | CANDIDATE | NO_TRADE | STABLE_RANGE | 15.14238472761752 | [25.28, 9.15, 20.02] | [5.38, 7.42, 9.97] | 2.6986292949909716 | 3 | STABLE_3_OF_3 | [4, 3, 15] | [9, 12, 6] | [6, 4, 11] | [9, 14, 4] | 0.5555555555555556 | STABLE_OR_MIXED | False | 20.017210246316928 | 9.762044994287523 | CYCLE_TIMING | NO_TRADE | MIXED | MIXED | 33.5 | 18.597523939979453 | MEDIUM |
| MWH | 61.805 | CANDIDATE | NO_TRADE | INSUFFICIENT | 9.842042335413549 | [17.93, 9.84, 23.19] | [11.38, 13.52, 15.21] | 1.3261596692912756 | 3 | STABLE_3_OF_3 | [9, 5, 7] | [11, 17, 3] | [4, 11, 2] | [12, 19, 5] | 0.48484848484848486 | STABLE_OR_MIXED | False | 23.187844108812538 | 11.661980477516737 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 47.5 | 35.23344052246027 | HIGH |
| GLXY | 61.605 | CANDIDATE | NO_TRADE | DOWNTREND | 9.783550612816239 | [23.04, 11.85, 9.78] | [7.7, 30.04, 15.35] | 0.7720866998804073 | 3 | STABLE_3_OF_3 | [6, 8, 5] | [21, 5, 4] | [3, 11, 2] | [23, 4, 6] | 0.85 | STABLE_OR_MIXED | False | 9.783550612816239 | 14.88755009706148 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 31.02357961284737 | MEDIUM |
| CCCC | 61.493 | CANDIDATE | NO_TRADE | INSUFFICIENT | 22.539683068300185 | [13.93, 6.78, 45.08] | [11.74, 12.06, 21.84] | 1.1550526372035155 | 3 | STABLE_3_OF_3 | [4, 8, 13] | [20, 7, 9] | [8, 8, 10] | [18, 8, 5] | 0.9444444444444444 | STABLE_OR_MIXED | False | 45.081962247396 | 16.240239800846684 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 30.5 | 32.0284695546256 | HIGH |
| SGML | 61.179 | CANDIDATE | SELL | DOWNTREND | 14.36313617215552 | [11.21, 14.36, 19.1] | [3.53, 12.97, 7.87] | 1.8251699476761865 | 3 | STABLE_3_OF_3 | [3, 10, 6] | [6, 8, 6] | [3, 11, 2] | [9, 6, 7] | 0.7142857142857143 | STABLE_OR_MIXED | False | 19.09547106538958 | 15.629431161048338 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 24.5 | 26.420078661121916 | MEDIUM |
| YARW | 61.133 | CANDIDATE | NO_TRADE | DOWNTREND | 9.478363817645574 | [44.34, 47.75, 9.48] | [7.53, 10.38, 4.41] | 5.890651628669596 | 3 | STABLE_3_OF_3 | [12, 10, 3] | [5, 3, 5] | [11, 6, 3] | [3, 5, 9] | 1.6 | DISSIPATING | False | 9.478363817645574 | 15.431931845200912 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 36.5 | 45.79439252336449 | MEDIUM |
| GFR | 60.554 | CANDIDATE | NO_TRADE | STABLE_RANGE | 4.94752503645266 | [21.29, 6.36, 4.95] | [4.37, 14.36, 2.62] | 1.4549538830900355 | 2 | UNSTABLE | [18, 6, 3] | [7, 16, 2] | [10, 5, 10] | [7, 12, 11] | 0.8831168831168831 | STABLE_OR_MIXED | False | 4.94752503645266 | 8.401666590836331 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | FALLING | 16.5 | 14.64788698341325 | MEDIUM |
| GAP | 60.479 | CANDIDATE | SELL | STABLE_RANGE | 15.474578036644093 | [8.0, 3.49, 26.02] | [5.69, 3.84, 5.48] | 1.459488873156669 | 2 | WATCH_2_OF_3 | [4, 3, 13] | [5, 9, 8] | [5, 3, 9] | [12, 8, 9] | 0.5277777777777778 | STABLE_OR_MIXED | False | 26.024476590671842 | 9.815250187853396 | WATCH | NO_TRADE | MIXED | MIXED | 37 | 19.970857219830606 | MEDIUM |
| ALKT | 60.338 | CANDIDATE | NO_TRADE | STABLE_RANGE | 12.025316498142846 | [16.75, 14.68, 11.27] | [3.34, 9.97, 7.18] | 2.0441371172551683 | 3 | STABLE_3_OF_3 | [11, 11, 13] | [15, 5, 19] | [13, 10, 15] | [28, 5, 14] | 0.8309523809523809 | STABLE_OR_MIXED | True | 11.270981787489042 | 11.693388868889302 | REVIEW | REVIEW | FALLING | MIXED | 28 | 19.143881255098826 | MEDIUM |
| TLN | 60.175 | CANDIDATE | NO_TRADE | IRREGULAR | 9.584876804487408 | [22.28, 9.58, 14.55] | [6.38, 6.39, 7.29] | 2.2785726816074017 | 3 | STABLE_3_OF_3 | [7, 7, 7] | [4, 12, 3] | [3, 11, 2] | [17, 11, 6] | 1.0113636363636362 | STABLE_OR_MIXED | False | 14.550735562476502 | 11.395577146324047 | CYCLE_TIMING | NO_TRADE | RISING | RISING | 22 | 20.671126796873516 | MEDIUM |
| SPGI | 59.683 | CANDIDATE | NO_TRADE | INSUFFICIENT | 14.272715050622754 | [7.88, 4.37, 24.7] | [6.24, 4.72, 4.3] | 1.6695164333270074 | 2 | WATCH_2_OF_3 | [11, 4, 43] | [8, 7, 13] | [12, 21, 35] | [9, 10, 7] | 1.8541666666666667 | DISSIPATING | False | 24.70293218258719 | 7.628868970437515 | WATCH | NO_TRADE | INSUFFICIENT | MIXED | 35.0 | 12.047373424014074 | MEDIUM |
| WRBY | 59.470 | CANDIDATE | NO_TRADE | INSUFFICIENT | 14.200592976461513 | [11.01, 41.9, 8.87] | [18.71, 12.65, 6.29] | 0.8703031911300206 | 3 | STABLE_3_OF_3 | [8, 11, 7] | [9, 3, 9] | [13, 9, 8] | [6, 8, 6] | 1.1944444444444444 | STABLE_OR_MIXED | False | 8.873453820565746 | 13.679564340468149 | CYCLE_TIMING | NO_TRADE | MIXED | INSUFFICIENT | 33.0 | 26.538326823170223 | HIGH |
| TMS | 59.361 | CANDIDATE | NO_TRADE | DECAYING | 22.012579144473744 | [12.53, 22.01, 18.31] | [7.52, 48.29, 8.21] | 2.2286832134687735 | 3 | STABLE_3_OF_3 | [2, 6, 2] | [4, 13, 6] | [3, 3, 5] | [3, 6, 13] | 0.41666666666666663 | STABLE_OR_MIXED | False | 18.306006070032655 | 19.78982470561231 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 28 | 42.6085126008458 | MEDIUM |
| NOA | 59.360 | CANDIDATE | NO_TRADE | INSUFFICIENT | 21.05911406708394 | [4.19, 13.14, 21.06] | [6.06, 16.25, 3.39] | 2.1692023773385642 | 2 | WATCH_2_OF_3 | [12, 35, 25] | [9, 14, 8] | [6, 38, 21] | [10, 7, 16] | 2.438888888888889 | DISSIPATING | False | 21.05911406708394 | 11.303971686678791 | WATCH | NO_TRADE | INSUFFICIENT | FALLING | 57.5 | 26.9105207466516 | MEDIUM |
| CD | 59.085 | CANDIDATE | BUY | IRREGULAR | 16.225750686325924 | [9.84, 54.74, 16.23] | [32.16, 17.83, 5.83] | 0.9099146299706931 | 3 | STABLE_3_OF_3 | [7, 4, 4] | [5, 6, 3] | [3, 3, 6] | [9, 3, 7] | 0.6142857142857143 | STABLE_OR_MIXED | False | 16.225750686325924 | 20.13877157576257 | CYCLE_TIMING | NO_TRADE | FALLING | MIXED | 15 | 35.042419048053254 | MEDIUM |
| ARCO | 59.061 | CANDIDATE | SELL | INSUFFICIENT | 10.263526269626876 | [5.35, 4.95, 15.3] | [17.51, 2.78, 4.9] | 1.0923595328186446 | 2 | WATCH_2_OF_3 | [11, 7, 10] | [22, 2, 8] | [14, 7, 8] | [22, 4, 3] | 1.625 | DISSIPATING | False | 15.301395364125625 | 7.506371362355537 | WATCH | NO_TRADE | FALLING | INSUFFICIENT | 33 | 13.794355431714262 | HIGH |
| AMRZ | 59.049 | CANDIDATE | NO_TRADE | INSUFFICIENT | 11.551533663773373 | [20.01, 5.19, 13.32] | [2.8, 3.89, 2.66] | 4.750589207959454 | 3 | STABLE_3_OF_3 | [26, 2, 16] | [17, 12, 3] | [16, 13, 7] | [12, 4, 12] | 1.2083333333333333 | STABLE_OR_MIXED | False | 13.316263417501872 | 6.802669632941435 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | MIXED | 29.0 | 12.542588382621943 | HIGH |
| JOE | 58.937 | CANDIDATE | NO_TRADE | IRREGULAR | 12.017291777646655 | [6.26, 12.02, 4.61] | [17.63, 3.15, 8.79] | 0.712388764372316 | 2 | UNSTABLE | [5, 7, 13] | [42, 13, 29] | [25, 7, 13] | [13, 44, 7] | 0.6206896551724138 | STABLE_OR_MIXED | False | 4.610765963239638 | 7.561670322301403 | TOO_SMALL_UPSIDE | NO_TRADE | RISING | RISING | 40 | 12.242983984174383 | MEDIUM |
| ESNT | 58.684 | CANDIDATE | NO_TRADE | INSUFFICIENT | 3.7309879593349304 | [8.31, 3.71, 3.73] | [3.06, 9.81, 6.74] | 0.5531912450411703 | 1 | UNSTABLE | [11, 3, 12] | [6, 24, 8] | [12, 9, 9] | [21, 8, 7] | 1.25 | DISSIPATING | False | 3.7309879593349304 | 7.038222037102357 | TOO_SMALL_UPSIDE | NO_TRADE | INSUFFICIENT | INSUFFICIENT | 54.0 | 12.918951281364032 | HIGH |
| LEGN | 58.116 | CANDIDATE | NO_TRADE | INSUFFICIENT | 26.393440121509993 | [21.92, 15.12, 26.39] | [10.11, 17.0, 11.24] | 1.9504875288501737 | 3 | STABLE_3_OF_3 | [9, 8, 18] | [10, 19, 11] | [4, 11, 14] | [11, 12, 18] | 0.8674242424242424 | STABLE_OR_MIXED | False | 26.393440121509993 | 15.635966312284342 | CYCLE_TIMING | NO_TRADE | INSUFFICIENT | FALLING | 43.5 | 24.501562578031542 | MEDIUM |
| ASAN | 57.620 | CANDIDATE | NO_TRADE | STABLE_RANGE | 13.151926162682571 | [21.91, 5.24, 13.15] | [22.3, 4.3, 26.61] | 0.5896922926312006 | 3 | STABLE_3_OF_3 | [6, 8, 16] | [12, 4, 16] | [13, 11, 14] | [16, 9, 5] | 1.0555555555555556 | DISSIPATING | False | 13.151926162682571 | 14.634706924243563 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 33.0 | 26.78421977268759 | MEDIUM |
| SMPL | 57.469 | CANDIDATE | NO_TRADE | STABLE_RANGE | 7.430826946479496 | [3.84, 36.31, 4.98] | [12.54, 3.66, 18.66] | 0.39717293579457325 | 1 | UNSTABLE | [4, 9, 6] | [11, 8, 22] | [4, 8, 12] | [12, 7, 19] | 0.606060606060606 | DISSIPATING | False | 4.979248284632765 | 9.976945269505935 | TOO_SMALL_UPSIDE | NO_TRADE | MIXED | RISING | 31.5 | 17.928629303548817 | LOW |
| AKAM | 57.148 | CANDIDATE | NO_TRADE | DOWNTREND | 17.818606627850574 | [6.0, 14.14, 17.82] | [5.28, 5.39, 13.36] | 2.6259972073716815 | 3 | STABLE_3_OF_3 | [12, 12, 17] | [10, 8, 10] | [7, 13, 11] | [7, 9, 16] | 1.2111111111111112 | STABLE_OR_MIXED | False | 17.818606627850574 | 12.91663067213964 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 32 | 19.64519470497008 | MEDIUM |
| WYFI | 57.105 | CANDIDATE | NO_TRADE | DOWNTREND | 16.220475988620485 | [13.25, 16.22, 72.15] | [24.68, 13.28, 22.69] | 0.7148008545355105 | 3 | STABLE_3_OF_3 | [2, 8, 7] | [24, 4, 4] | [3, 8, 3] | [23, 5, 3] | 1.175 | STABLE_OR_MIXED | False | 72.15383969820464 | 19.49558503760091 | CYCLE_TIMING | NO_TRADE | FALLING | FALLING | 16 | 34.65308544466677 | MEDIUM |
| NOVT | 56.949 | CANDIDATE | NO_TRADE | STABLE_RANGE | 6.2162997353462535 | [10.74, 6.22, 23.08] | [13.41, 6.76, 17.38] | 0.8009691539390753 | 3 | STABLE_3_OF_3 | [7, 10, 7] | [19, 6, 12] | [14, 11, 2] | [16, 16, 6] | 0.6354166666666667 | STABLE_OR_MIXED | False | 23.082842098841795 | 10.60462039974251 | CYCLE_TIMING | NO_TRADE | MIXED | FALLING | 61.0 | 25.274728345769148 | MEDIUM |

## Experimental recent-swing review shortlist (NOT BUY signals)
Count: 2 of 115 scored CANDIDATE names
| Symbol | Quality score | Last 3 swings % | Last 3 UP % | Prior 3 UP % | UP ratio | >=5% count | Peak gaps | Prior peak gaps | Trough gaps | Prior trough gaps | Cadence ratio | Historical avg % |
|---|---:|---:|---|---|---:|---:|---|---|---|---|---:|---:|
| ALKT | 60.338 | 12.025316498142846 | [16.75, 14.68, 11.27] | [3.34, 9.97, 7.18] | 2.0441371172551683 | 3 | [11, 11, 13] | [15, 5, 19] | [13, 10, 15] | [28, 5, 14] | 0.8309523809523809 | 11.693388868889302 |
| HLF | 43.849 | 11.438356388082727 | [7.78, 20.36, 24.9] | [7.3, 12.15, 14.92] | 1.6755630486165405 | 3 | [13, 14, 21] | [3, 12, 10] | [9, 21, 16] | [2, 15, 12] | 1.3666666666666667 | 10.214528083467348 |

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
    "observations": 452,
    "positive_net_pct": 38.05309734513274,
    "average_net_pct": -1.2645262599201277,
    "average_positive_pct": 4.6502575115655755,
    "average_nonpositive_pct": -4.897893433832776,
    "benchmark_pairs": 452,
    "average_excess_pct": -0.2921100622825042,
    "worst_adverse_excursion_pct": -81.83229896445631
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "40-60",
    "observations": 2577,
    "positive_net_pct": 46.41055490880869,
    "average_net_pct": -0.4549239876853176,
    "average_positive_pct": 6.636088608115689,
    "average_nonpositive_pct": -6.596018169132095,
    "benchmark_pairs": 2577,
    "average_excess_pct": 0.5918376315171693,
    "worst_adverse_excursion_pct": -86.84210490198016
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 5,
    "score_band": "60-80",
    "observations": 307,
    "positive_net_pct": 47.88273615635179,
    "average_net_pct": -1.1695075770512848,
    "average_positive_pct": 5.419480323093845,
    "average_nonpositive_pct": -7.22314021030963,
    "benchmark_pairs": 307,
    "average_excess_pct": -0.19620458684534606,
    "worst_adverse_excursion_pct": -40.22770195885972
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "0-40",
    "observations": 380,
    "positive_net_pct": 42.63157894736842,
    "average_net_pct": -2.294998138332575,
    "average_positive_pct": 5.972569889951291,
    "average_nonpositive_pct": -8.438787223571044,
    "benchmark_pairs": 380,
    "average_excess_pct": -0.22510559834678923,
    "worst_adverse_excursion_pct": -95.51242232978043
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "40-60",
    "observations": 2209,
    "positive_net_pct": 42.8700769578995,
    "average_net_pct": -1.4307510567040334,
    "average_positive_pct": 9.387713730347116,
    "average_nonpositive_pct": -9.548885885022127,
    "benchmark_pairs": 2209,
    "average_excess_pct": 0.78851041414365,
    "worst_adverse_excursion_pct": -88.15789411768027
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 10,
    "score_band": "60-80",
    "observations": 259,
    "positive_net_pct": 49.42084942084942,
    "average_net_pct": -0.7494766195580596,
    "average_positive_pct": 7.787433097539988,
    "average_nonpositive_pct": -9.09088458740959,
    "benchmark_pairs": 259,
    "average_excess_pct": 1.1545158349630127,
    "worst_adverse_excursion_pct": -54.17457361302592
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "0-40",
    "observations": 230,
    "positive_net_pct": 47.391304347826086,
    "average_net_pct": -4.632959289892563,
    "average_positive_pct": 6.8024781702411925,
    "average_nonpositive_pct": -14.934303778773376,
    "benchmark_pairs": 230,
    "average_excess_pct": -0.5662885279656781,
    "worst_adverse_excursion_pct": -98.15217388688697
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "40-60",
    "observations": 1487,
    "positive_net_pct": 39.004707464694015,
    "average_net_pct": -3.438591220590886,
    "average_positive_pct": 14.079731240920069,
    "average_nonpositive_pct": -14.641046598403825,
    "benchmark_pairs": 1487,
    "average_excess_pct": 0.6884634122248755,
    "worst_adverse_excursion_pct": -93.04037981042042
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 20,
    "score_band": "60-80",
    "observations": 166,
    "positive_net_pct": 42.7710843373494,
    "average_net_pct": -2.9177081332892603,
    "average_positive_pct": 11.510822437214694,
    "average_nonpositive_pct": -13.701136243876427,
    "benchmark_pairs": 166,
    "average_excess_pct": 1.068451167055193,
    "worst_adverse_excursion_pct": -47.09677302750536
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "0-40",
    "observations": 122,
    "positive_net_pct": 46.721311475409834,
    "average_net_pct": -8.008785415594652,
    "average_positive_pct": 5.788748140346768,
    "average_nonpositive_pct": -20.108160995420207,
    "benchmark_pairs": 122,
    "average_excess_pct": -2.6143969642679643,
    "worst_adverse_excursion_pct": -99.17613638287857
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "40-60",
    "observations": 724,
    "positive_net_pct": 39.64088397790055,
    "average_net_pct": -2.7609505302484485,
    "average_positive_pct": 17.161901438815885,
    "average_nonpositive_pct": -15.845294958443992,
    "benchmark_pairs": 724,
    "average_excess_pct": 2.6523780033834474,
    "worst_adverse_excursion_pct": -94.60807610366281
  },
  {
    "model_hash": "a6ecf528ef92f072a3b6060380e01465574677be19e3fa4c75e4bcc7ae79519b",
    "horizon": 30,
    "score_band": "60-80",
    "observations": 94,
    "positive_net_pct": 44.680851063829785,
    "average_net_pct": -7.296855549650468,
    "average_positive_pct": 11.962542353493806,
    "average_nonpositive_pct": -22.85252308680547,
    "benchmark_pairs": 94,
    "average_excess_pct": -1.6573458044176146,
    "worst_adverse_excursion_pct": -59.81042943637307
  }
]
```

## Identity-boundary exclusions (current processing; prior snapshots immutable)

## Refresh failures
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
- BNT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- TECH: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- INM: ValueError: EMPTY_PROVIDER_RESPONSE
- AES: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_SESSION_INCOMPLETE
- DSGR: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- GCDT: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
- PSNL: ValueError: LATEST_SESSION_MISSING | 15m: ValueError: INTRADAY_EMPTY
