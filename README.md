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

Every generated answer is an integer 0–9. Division is exact and follows standard operator precedence. Select the answer using the mouse.

## Conditions

- Control: no per-question time limit; each block still ends automatically.
- Stress / Fixed: configurable per-question limits for AC1–AC4 (defaults 3, 5, 8, 12 seconds are illustrative, not published timings).
- Stress / Adaptive: six unrecorded training trials per selected arithmetic level; initial limit is 90% of the mean correct response time. After three successive correct answers, the limit is 90% of their mean RT; after three successive errors/timeouts, it increases by 10%. Limits are bounded to 0.5–120 seconds. When no training answer is correct, the initial limit uses 90% of the default fixed value and a warning appears before starting. Actual accuracy is not guaranteed to fall within a specific target range.
- Real correctness, timeout, and running accuracy feedback only in timed stress mode; no fabricated peer comparison or negative social evaluation. In Control, only correctness feedback is shown.
- Training is excluded from recorded trials. An individual preparation screen separates training from measurement start.

## CSV and synchronization

CSV records stage markers and individual trials, UTC and session-relative millisecond timestamps, planned and actual stage duration, initial/actual per-question limit, responses, RT/exposure, timeout, accuracy, optional stage-specific stress ratings (0–7), and comments. Stage-end incomplete trials are recorded separately as BlockEnd and excluded from scored accuracy. Files contain session start/end timestamps in the filename (Asia/Seoul time).

Start the EEG/ECG system separately and then start the task. The GUI does **not** send hardware triggers or acquire physiological data. Keep the browser visible; background scheduling can delay task transitions. Actual timestamps are recorded. Do not infer clinical stress levels from task labels alone.

## Scientific references

- Hemakom et al. (2024), *Biomedical Signal Processing and Control*: [original study](https://doi.org/10.1016/j.bspc.2024.106379); [protocol and feature data](https://data.mendeley.com/datasets/cyhchpxwps/2).
- Dedovic et al. (2005): [original MIST protocol](https://pmc.ncbi.nlm.nih.gov/articles/PMC1197276/).
- Salam et al. (2026): [secondary analysis in Scientific Reports](https://www.nature.com/articles/s41598-026-38356-3).

The AC1–AC4 structure follows the documented modified MIST, while response-time calibration, default limits, problem-generation constraints and the interface are implementation choices. The exact timing algorithm and full social-evaluation manipulation of Hemakom et al. are not reproduced.
