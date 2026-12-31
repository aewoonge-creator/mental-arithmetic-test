# Mental Arithmetic Test GUI

**[암산 테스트 GUI 바로 실행 / Open GUI](https://aewoonge-creator.github.io/mental-arithmetic-test/)**

EEG/ECG research tool inspired by the modified Montreal Imaging Stress Task (MIST).

## Protocol

Default: EO → AC1 → AC2 → AC3 → AC4 (5 min each, 25 min total). Optional Recovery adds 5 min to reproduce the original block sequence. A single stage can also be run. Choose a common duration for all active stages or independently set the measurement duration of EO, AC1, AC2, AC3, AC4 and optional Recovery (1–3600 seconds each). The GUI displays the total planned session time excluding training.

| Stage | Task | Example |
| --- | --- | --- |
| EO | Eyes-open fixation | black dot |
| AC1 | Three single-digit operands, + and − | 7 − 4 + 1 |
| AC2 | Three single-/double-digit operands, +/− and × | 6 × 8 − 44 |
| AC3 | Four single-/double-digit operands, +, −, × | 35 + 10 − 5 × 8 |
| AC4 | Four single-/double-digit operands, +/−, ×, ÷ | 96 ÷ 4 × 2 − 43 |
| Recovery (optional) | Eyes-open fixation | black dot |

Division is exact and follows standard operator precedence. Enter the integer answer (including negative or multi-digit answers) directly with the keyboard.

The existing legacy sequence (EO → Lv1 → Lv2 → Lv3) remains available. The new controlled addition protocol (EO → Add2 → Add3 → Add4) uses randomly generated two-digit operands (10–99), addition only, and 2, 3 or 4 operands respectively. Each can also be selected independently. This isolates operation type and digit count, but does not guarantee a linear increase in workload, stress or theta power.

## Conditions

- Control: no per-question time limit; each block still ends automatically.
- Stress / Fixed: configurable per-question limits for every selected arithmetic stage; defaults are illustrative, not published timings.
- Stress / Adaptive (manual initial limit): enter the starting limit for each stage; no training.
- Stress / MIST adaptive (calibrated): untimed practice for each selected arithmetic stage for at least 120 seconds and at least three correct answers. The practice continues until both criteria are met. Initial time limit = 90% of mean correct response time. Training is separate from measurement and the Ready screen displays calibration results. Both adaptive modes set the next limit to 90% of the mean RT of three consecutive correct answers or to 110% of the existing limit after three consecutive errors/timeouts. Limits are bounded to 0.5–120 seconds. Actual accuracy is not guaranteed to fall within a specific target range.
- Real correctness, timeout, and running accuracy feedback only in timed stress mode; no fabricated peer comparison or negative social evaluation. In Control, only correctness feedback is shown.
- Training is excluded from recorded trials. An individual preparation screen separates training from measurement start.

## CSV and synchronization

CSV records stage markers and individual trials, UTC and session-relative millisecond timestamps, planned and actual stage duration, initial/actual per-question limit, responses, RT/exposure, timeout, accuracy, optional stage-specific stress ratings (0–7), and comments. Stage-end incomplete trials are recorded separately as BlockEnd and excluded from scored accuracy. Files contain stage/sequence, condition, timing mode and session start/end timestamps (Asia/Seoul time). MIST calibration mean correct RT, correct/total trial counts and duration are exported along with the per-stage initial and actual per-question time limits.

Start the EEG/ECG system separately and then start the task. The GUI does **not** send hardware triggers or acquire physiological data. Keep the browser visible; background scheduling can delay task transitions. Actual timestamps are recorded. Do not infer clinical stress levels from task labels alone.

## Scientific references

- Hemakom et al. (2024), *Biomedical Signal Processing and Control*: [original study](https://doi.org/10.1016/j.bspc.2024.106379); [protocol and feature data](https://data.mendeley.com/datasets/cyhchpxwps/2).
- Dedovic et al. (2005): [original MIST protocol](https://pmc.ncbi.nlm.nih.gov/articles/PMC1197276/).
- Salam et al. (2026): [secondary analysis in Scientific Reports](https://www.nature.com/articles/s41598-026-38356-3).

The AC1–AC4 structure follows the documented modified MIST, while response-time calibration, default limits, problem-generation constraints and the interface are implementation choices. The exact timing algorithm and full social-evaluation manipulation of Hemakom et al. are not reproduced.
