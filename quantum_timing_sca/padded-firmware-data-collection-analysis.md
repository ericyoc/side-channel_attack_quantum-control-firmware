# Padded Firmware Data Collection and Analysis

Capture analyzed: 2026-06-14

This note documents the padded STM32 firmware capture in this folder, how the
data was collected, what parts are real hardware versus simulated workload, and
what the timing analysis shows. It is the matching constant-time countermeasure
analysis for `leaky-firmware-data-collection-analysis.md`.

## Summary Finding

The current padded dataset is a real STM32 hardware timing measurement of an
emulated quantum-control firmware workload.

The result is not a Python-only simulation. Python generated labels and UART
commands, but the timing pulse was produced by flashed firmware running on the
STM32 board. The pulse was measured externally with a logic analyzer on PA0.

Important scope:

- Real hardware: STM32 firmware execution time, GPIO PA0 pulse width, UART
  replies from the board, DWT cycle counts reported by the MCU, and logic
  analyzer edge timestamps.
- Simulated/emulated workload: the quantum-control sequence and the secret
  measurement result. The board is not connected to a real quantum device.
- Current capture mode: forced-label validation. Python sent `0` or `1` over
  UART so each trace has a known class label.
- Current dataset status: the padded hardware capture is complete and can be
  compared directly against the leaky hardware capture in
  `leaky-firmware-data-collection-analysis.md`.

The analysis shows that the padded firmware collapses the leaky timing split.
In both timing views, the `secret=0` and `secret=1` distributions overlap around
the same worst-case duration near 174 us. A simple threshold classifier performs
at chance level instead of recovering the secret.

## Files Used

Firmware:

- `simple-timing-attack-stm32-padded/Core/Src/main.c`

Capture and analysis scripts:

- `quantum_trace_capture.py`
- `analyze_timing_traces.py`

Data files:

- `quantum_timing_traces_padded.csv`
- `digital-padded.csv`
- `logic_pulse_widths_from_digital_padded.csv`

`quantum_timing_traces_padded.csv` contains the Python-side labels and the
firmware-reported DWT cycle timing. `digital-padded.csv` is the raw logic
analyzer digital edge export. `logic_pulse_widths_from_digital_padded.csv` is
the derived one-row-per-pulse width table extracted from `digital-padded.csv`.

## Padded Firmware Behavior

The padded firmware is fixed to padded mode:

```c
#define FIXED_TIMING_MODE MODE_PADDED
#define FIXED_MODE_CODE 'P'
#define FIXED_MODE_NAME "padded"
#define FEEDFORWARD_US 7U
#define TRIGGER_PIN GPIO_PIN_0
#define DRIVE_PIN GPIO_PIN_1
#define MEASURE_PIN GPIO_PIN_4
```

The GPIO signals are:

- `PA0`: shot envelope / trigger pulse measured by the logic analyzer.
- `PA1`: drive and feed-forward marker.
- `PA4`: measurement window marker.
- `PA5`: on-board LED toggled after each shot.

The experiment sequence is:

```text
X -> Y -> MEAS -> FEEDFORWARD -> Z -> WAIT -> X -> MEAS -> FEEDFORWARD
```

The nominal durations are:

```text
X:           20 us
Y:           20 us
MEAS:        40 us
FEEDFORWARD:  7 us
Z:           10 us
WAIT:        10 us
X:           20 us
MEAS:        40 us
FEEDFORWARD:  7 us
```

The shot envelope is produced in `Run_Shot()`. The firmware raises `PA0`,
records the start time using TIM2 and DWT, executes the operation schedule,
records elapsed cycles, then lowers `PA0`.

The branch that matters is shared with the leaky firmware:

```c
case OP_FEEDFORWARD:
  if(timing_mode == MODE_PADDED || branch_result != 0U)
  {
    GPIOA->BSRR = DRIVE_PIN;
    Advance_Schedule(start_us, &deadline_us, FEEDFORWARD_US);
    GPIOA->BSRR = ((uint32_t)DRIVE_PIN << 16U);
  }
  break;
```

Because this project is compiled as `MODE_PADDED`, the condition is always
true. The firmware executes both 7 us feed-forward windows for both labels:

- `secret=0`: both feed-forward windows execute.
- `secret=1`: both feed-forward windows execute.

This is the constant-time countermeasure. The padded path pays the worst-case
cost even when the feed-forward result would otherwise be skipped.

In the forced-label validation path, the UART command `0` or `1` sets
`forced_mid_result` directly:

```c
if(Str_Equal_CI(command, "0") || Str_Equal_CI(command, "1"))
{
  uint8_t secret = (uint8_t)(command[0] - '0');
  elapsed_cycles = Run_Shot(&active_config, (int8_t)secret, &mid_result, &final_result);
  Send_Trace(secret, elapsed_cycles);
  return;
}
```

So this dataset validates the timing behavior with known labels. It does not
claim that a real qubit produced the measurement result.

## Real Hardware Versus Simulation

This capture should be described as a real hardware leakage test of an emulated
quantum-control workload.

The hardware parts are real:

- The STM32 executed the flashed padded firmware.
- `PA0` physically changed state around each shot.
- The logic analyzer captured physical PA0 edges.
- The board's DWT cycle counter reported elapsed firmware cycles.
- UART carried the board's real `TRACE,...` replies back to Python.

The quantum experiment is simulated:

- The workload is a firmware model of a quantum-control sequence.
- The measurement result is supplied by Python in this forced-label run.
- No external qubit, resonator, detector, or readout hardware was used.

The distinction matters for the paper claim. This dataset supports a claim
about STM32 firmware timing leakage and its constant-time mitigation. It does
not support a claim about timing leakage from a real quantum processor.

## How the Padded Timing Was Measured

Two independent timing views were collected for the same padded run.

### 1. Python/UART and Firmware DWT Timing

`quantum_trace_capture.py` opened the STM32 UART at `115200 8N1`, generated a
balanced randomized trace plan with 600 samples for `secret=0` and 600 samples
for `secret=1`, sent one command per trace, and wrote the firmware reply to
CSV.

The capture script writes these columns:

```text
trace_index,mode,mode_code,secret,cycles,hclk_hz,duration_us,raw
```

The `duration_us` value is computed from the board-reported DWT cycle count:

```text
duration_us = cycles / (hclk_hz / 1,000,000)
```

The important point is that Python is not simulating the timing result. It is
choosing the class label, sending the command, and recording the timing value
reported by the STM32 firmware.

Capture command used:

```bash
python3 quantum_trace_capture.py \
  --port /dev/ttyACM0 \
  --samples-per-class 600 \
  --modes padded \
  --out quantum_timing_traces_padded.csv
```

The actual CSV in this folder reports `mode=padded`, `mode_code=P`, and
`hclk_hz=84000000`.

### 2. Logic Analyzer PA0 Timing

The logic analyzer measured the physical PA0 signal. The analyzer export in
`digital-padded.csv` contains digital edge/state rows:

```csv
Time [s],Channel 0
-2.877081458,0
0.000000000,1
0.000173350,0
0.008190702,1
0.008364450,0
```

This is not directly a pulse-width table. It was converted into
`logic_pulse_widths_from_digital_padded.csv` by pairing each rising edge on
channel 0 with the next falling edge and computing:

```text
width_s = falling_edge_time_s - rising_edge_time_s
```

Conversion command used:

```bash
python3 -c "import csv
inp='digital-padded.csv'; out='logic_pulse_widths_from_digital_padded.csv'
with open(inp, newline='') as f:
    rows=list(csv.DictReader(f))
widths=[]; high_start=None; prev=None
for row in rows:
    t=float(row['Time [s]']); v=int(row['Channel 0'])
    if prev is None:
        prev=v
        if v==1: high_start=t
        continue
    if prev==0 and v==1:
        high_start=t
    elif prev==1 and v==0 and high_start is not None:
        widths.append(t-high_start)
        high_start=None
    prev=v
with open(out, 'w', newline='') as f:
    w=csv.writer(f); w.writerow(['pulse_index','width_s'])
    w.writerows((i, f'{width:.9f}') for i, width in enumerate(widths))
print(f'wrote {len(widths)} pulse widths to {out}')"
```

The conversion produced:

```text
wrote 1200 pulse widths to logic_pulse_widths_from_digital_padded.csv
```

The pulse-width rows match the Python rows by order:

```text
trace_index 0 <-> pulse_index 0
trace_index 1 <-> pulse_index 1
trace_index 2 <-> pulse_index 2
...
```

This order-based merge is valid because each Python UART command produces one
PA0 pulse and one `TRACE,...` reply.

## Analysis Method

`analyze_timing_traces.py` computes per-class timing statistics and leakage
metrics:

- class counts
- mean timing per class
- sample standard deviation per class
- mean timing delta, computed as `mean(secret=1) - mean(secret=0)`
- Cohen's d, computed from the class means and pooled sample standard deviation
- threshold-classifier accuracy using the midpoint of the two class means
- mutual information estimate using the script's default 32 histogram bins

For the padded write-up, an additional confidence-interval check was computed
from the same CSV values using the standard error of the two class means. This
is not part of `analyze_timing_traces.py`; it is an extra sanity check used to
show whether the measured class delta is distinguishable from zero.

The same analyzer was used twice:

1. Firmware DWT timing from `quantum_timing_traces_padded.csv`.
2. External logic-analyzer timing by merging
   `logic_pulse_widths_from_digital_padded.csv` into the labeled CSV by row
   order.

Firmware-reported timing command:

```bash
python3 analyze_timing_traces.py \
  --input quantum_timing_traces_padded.csv
```

Logic-analyzer timing command:

```bash
python3 analyze_timing_traces.py \
  --input quantum_timing_traces_padded.csv \
  --logic-csv logic_pulse_widths_from_digital_padded.csv \
  --logic-duration-column width_s \
  --logic-unit s
```

The analyzer export used seconds, so `--logic-unit s` is required. Using
`--logic-unit us` would scale the measurement incorrectly.

The threshold-classifier accuracy is used here as a leakage diagnostic. It is
not a train/test machine-learning evaluation. For the leaky dataset, the same
metric reached 100% because the two distributions were separated. For this
padded dataset, it is approximately chance.

## Data Integrity Checks

The current files contain a complete padded run:

```text
quantum_timing_traces_padded.csv:             1200 data rows
logic_pulse_widths_from_digital_padded.csv:   1200 data rows
digital-padded.csv:                           2402 edge/state data rows
```

Label balance:

```text
secret=0: 600 traces
secret=1: 600 traces
```

Digital edge count:

```text
rising_edges=1200
falling_edges=1200
```

The logic pulse count equals the labeled trace count, so no PA0 pulse is missing
from the analyzer-derived width table.

## Results

### Firmware DWT Timing

Source:

```text
quantum_timing_traces_padded.csv
```

Analyzer output:

```text
mode=padded
n0=600 n1=600
mean0_us=174.183730 mean1_us=174.180913
std0_us=0.290551 std1_us=0.292273
delta_us=-0.002817
cohens_d=-0.009668
threshold_accuracy=0.486667
mutual_information_bits=0.014672
```

Interpretation:

- The firmware-reported timing does not separate the two labels.
- `secret=1` is only `0.002817 us` faster than `secret=0`, which is about
  `2.8 ns` and far below the leaky timing gap.
- A 95% confidence interval for the class delta is
  `[-0.035794, 0.030159] us`, which includes zero.
- Cohen's d is nearly zero.
- The threshold classifier is below 50% on this dataset, which is chance-level
  behavior rather than an exploitable timing split.

Additional distribution check:

```text
all traces are in the 172-176 us band
zero traces are in the old leaky 158-164 us band
```

### Logic Analyzer PA0 Timing

Source:

```text
digital-padded.csv -> logic_pulse_widths_from_digital_padded.csv
```

Analyzer output:

```text
mode=padded
n0=600 n1=600
mean0_us=173.556150 mean1_us=173.536417
std0_us=0.295353 std1_us=0.299003
delta_us=-0.019733
cohens_d=-0.066401
threshold_accuracy=0.510833
mutual_information_bits=0.018698
```

Interpretation:

- The external PA0 measurement also does not separate the two labels.
- `secret=1` is only `0.019733 us` faster than `secret=0`, about `19.7 ns`.
- A 95% confidence interval for the class delta is
  `[-0.053363, 0.013896] us`, which includes zero.
- Cohen's d is very small.
- The threshold classifier is `51.08%`, which is chance-level for a balanced
  binary dataset.
- The old leaky `160 us` class is absent. All 1200 logic pulses are in the
  `172-176 us` band.

Additional validation:

```text
logic_width_us mean=173.546283 std=0.297223
logic_width_us min=172.896000 p05=173.063800 median=173.548000 p95=174.004000 max=174.608000
```

The logic analyzer widths are about `0.636 us` lower than the firmware DWT
durations on average. That offset is expected because the DWT measurement and
the externally visible GPIO edge do not capture exactly the same
electrical/software boundary. The important result is the class delta, and that
delta is near zero in both measurement views.

## Comparison Against the Leaky Analysis

The padded analysis intentionally mirrors
`leaky-firmware-data-collection-analysis.md`:

- Same capture script: `quantum_trace_capture.py`.
- Same analysis script: `analyze_timing_traces.py`.
- Same sample count: 600 traces per class, 1200 traces total.
- Same two timing views: firmware DWT timing and external PA0 logic timing.
- Same row-order merge between labeled Python traces and logic pulse widths.
- Same leakage metrics: means, standard deviations, delta, Cohen's d,
  threshold accuracy, and mutual information.
- Different conclusion: the leaky report established the positive hardware
  leakage case; this padded report completes the countermeasure check that the
  leaky report listed as the next required dataset.

The differences are the firmware mode, file names, and result:

```text
leaky firmware:
  FIXED_TIMING_MODE = MODE_LEAKY
  mode_code = L
  files = quantum_timing_traces_leaky.csv, digital.csv, logic_pulse_widths_from_digital.csv
  behavior = feed-forward windows execute only when branch_result != 0
  result = secret=1 is about 12.7-12.8 us slower than secret=0
  threshold accuracy = 100%

padded firmware:
  FIXED_TIMING_MODE = MODE_PADDED
  mode_code = P
  files = quantum_timing_traces_padded.csv, digital-padded.csv, logic_pulse_widths_from_digital_padded.csv
  behavior = feed-forward windows execute for both secret values
  result = class delta is near zero, roughly -0.003 us by DWT and -0.020 us by PA0 logic width
  threshold accuracy = chance-level, 48.67% by DWT and 51.08% by PA0 logic width
```

The firmware source diff between the two projects is intentionally small. The
core branch is the same; the fixed mode selects whether the branch is leaky or
constant-time:

```diff
-#define FIXED_TIMING_MODE MODE_LEAKY
-#define FIXED_MODE_CODE 'L'
-#define FIXED_MODE_NAME "leaky"
+#define FIXED_TIMING_MODE MODE_PADDED
+#define FIXED_MODE_CODE 'P'
+#define FIXED_MODE_NAME "padded"
```

That makes this a clean countermeasure comparison. The leaky project skips the
two 7 us feed-forward windows for `secret=0`; the padded project always pays
that 14 us worst-case cost.

## What This Means for the Paper

This dataset supports the following claim:

> A flashed STM32 padded quantum-control firmware emulator removed the
> secret-dependent PA0 timing envelope observed in the leaky firmware. In this
> 1200-trace forced-label validation run, both the board-reported DWT timing
> and the external logic-analyzer PA0 timing produced chance-level
> threshold-classifier accuracy.

This dataset does not support the following claims:

- It is not a real quantum-hardware measurement.
- It does not prove the absence of all possible side channels.
- It does not prove leakage resistance under every compiler, clock, board, or
  optimizer configuration.

Together with `leaky-firmware-data-collection-analysis.md`, this gives the
hardware-validation result needed for the leaky-versus-padded comparison:

```text
leaky:  secret=1 measurably slower than secret=0
padded: secret=0 and secret=1 overlap near the same worst-case duration
```

## Bottom Line

The padded firmware is behaving as intended. The same measurement workflow that
found a strong hardware-visible timing leak in the leaky firmware finds no
meaningful secret-dependent timing split in the padded firmware.
