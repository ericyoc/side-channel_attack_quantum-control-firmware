# Leaky Firmware Data Collection and Analysis

Capture analyzed: 2026-06-14

This note documents the leaky STM32 firmware capture in this folder, how the
data was collected, what parts are real hardware versus simulated workload, and
what the timing analysis shows.

## Summary Finding

The current leaky dataset is a real STM32 hardware timing-leakage measurement
of an emulated quantum-control firmware workload.

The leakage is not only simulated in Python. Python generated labels and UART
commands, but the timing pulse was produced by flashed firmware running on the
STM32 board and was measured externally with a logic analyzer on PA0.

Important scope:

- Real hardware: STM32 firmware execution time, GPIO PA0 pulse width, UART
  replies from the board, DWT cycle counts reported by the MCU, and logic
  analyzer edge timestamps.
- Simulated/emulated workload: the quantum-control sequence and the secret
  measurement result. The board is not connected to a real quantum device.
- Current capture mode: forced-label validation. Python sent `0` or `1` over
  UART so each trace has a known class label.
- Current dataset status: leaky hardware result is complete; padded hardware
  capture is still required before claiming a full leaky-versus-constant-time
  hardware countermeasure result.

## Files Used

Firmware:

- `simple-timing-attack-stm32-leaky/Core/Src/main.c`

Capture and analysis scripts:

- `quantum_trace_capture.py`
- `analyze_timing_traces.py`

Data files:

- `quantum_timing_traces_leaky.csv`
- `digital.csv`
- `logic_pulse_widths_from_digital.csv`

`quantum_timing_traces_leaky.csv` contains the Python-side labels and the
firmware-reported DWT cycle timing. `digital.csv` is the raw logic analyzer
digital edge export. `logic_pulse_widths_from_digital.csv` is the derived
one-row-per-pulse width table extracted from `digital.csv`.

## Leaky Firmware Behavior

The leaky firmware is fixed to leaky mode:

```c
#define FIXED_TIMING_MODE MODE_LEAKY
#define FIXED_MODE_CODE 'L'
#define FIXED_MODE_NAME "leaky"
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

The leak is introduced in `Run_Shot()`. The firmware raises `PA0`, records the
start time using TIM2 and DWT, executes the operation schedule, records elapsed
cycles, then lowers `PA0`.

The critical branch is:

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

Because this firmware is compiled as `MODE_LEAKY`, the two 7 us feed-forward
windows execute only when `branch_result != 0`. Therefore:

- `secret=0`: the two feed-forward windows are skipped.
- `secret=1`: both 7 us feed-forward windows execute.

This creates a nominal `14 us` timing difference in the PA0 shot envelope.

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

## How the Leak Was Measured

Two independent timing views were collected for the same run.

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
labeling the shot and recording the timing value reported by the STM32
firmware.

Capture command used:

```bash
python3 quantum_trace_capture.py \
  --port /dev/ttyACM0 \
  --samples-per-class 600 \
  --modes leaky \
  --out quantum_timing_traces_leaky.csv
```

### 2. Logic Analyzer PA0 Timing

The logic analyzer measured the physical PA0 signal. The analyzer export in
`digital.csv` contains digital edge/state rows:

```csv
Time [s],Channel 0
-1.997705224,0
0.000000000,1
0.000160808,0
0.005200076,1
0.005360380,0
```

This is not directly a pulse-width table. It was converted into
`logic_pulse_widths_from_digital.csv` by pairing each rising edge on channel 0
with the next falling edge and computing:

```text
width_s = falling_edge_time_s - rising_edge_time_s
```

Conversion command used:

```bash
python3 -c "import csv
inp='digital.csv'; out='logic_pulse_widths_from_digital.csv'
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
wrote 1200 pulse widths to logic_pulse_widths_from_digital.csv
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
- standard deviation per class
- mean timing delta
- Cohen's d
- threshold-classifier accuracy
- mutual information estimate

The same analyzer was used twice:

1. Firmware DWT timing from `quantum_timing_traces_leaky.csv`.
2. External logic-analyzer timing by merging `logic_pulse_widths_from_digital.csv`
   into the labeled CSV by row order.

Firmware-reported timing command:

```bash
python3 analyze_timing_traces.py \
  --input quantum_timing_traces_leaky.csv
```

Logic-analyzer timing command:

```bash
python3 analyze_timing_traces.py \
  --input quantum_timing_traces_leaky.csv \
  --logic-csv logic_pulse_widths_from_digital.csv \
  --logic-duration-column width_s \
  --logic-unit s
```

The original analyzer export used seconds, so `--logic-unit s` is required.
Using `--logic-unit us` would scale the measurement incorrectly.

## Data Integrity Checks

The current files contain a complete leaky run:

```text
quantum_timing_traces_leaky.csv:        1200 data rows
logic_pulse_widths_from_digital.csv:    1200 data rows
digital.csv:                            2402 edge/state data rows
```

Label balance:

```text
secret=0: 600 traces
secret=1: 600 traces
```

The logic pulse count equals the labeled trace count, so no PA0 pulse is missing
from the analyzer-derived width table.

## Results

### Firmware DWT Timing

Source:

```text
quantum_timing_traces_leaky.csv
```

Analyzer output:

```text
mode=leaky
n0=600 n1=600
mean0_us=161.361329 mean1_us=174.188611
std0_us=0.287810 std1_us=0.295959
delta_us=12.827282
cohens_d=43.942215
threshold_accuracy=1.000000
mutual_information_bits=1.000000
```

Interpretation:

- The firmware-reported timing separates the two classes cleanly.
- `secret=1` is about `12.83 us` slower than `secret=0`.
- A simple threshold classifier recovers the secret with `100%` accuracy on this
  dataset.

### Logic Analyzer PA0 Timing

Source:

```text
digital.csv -> logic_pulse_widths_from_digital.csv
```

Analyzer output:

```text
mode=leaky
n0=600 n1=600
mean0_us=160.752260 mean1_us=173.491367
std0_us=0.292119 std1_us=0.303388
delta_us=12.739107
cohens_d=42.776373
threshold_accuracy=1.000000
mutual_information_bits=1.000000
```

Additional validation:

```text
label=0 n=600 mean_logic_us=160.752260 std_logic_us=0.292119 min=160.158000 max=161.492000
label=1 n=600 mean_logic_us=173.491367 std_logic_us=0.303388 min=172.854000 max=174.112000
logic_minus_firmware_us mean=-0.653157 min=-0.891333 max=-0.447143
```

Interpretation:

- The external PA0 measurement confirms the leak observed in the firmware DWT
  timing.
- The two timing distributions are non-overlapping in this capture.
- The logic analyzer sees `secret=1` as about `12.74 us` slower than `secret=0`.
- The approximately `0.65 us` offset between logic and firmware timing is
  expected because the DWT measurement and the externally visible GPIO edge do
  not capture exactly the same electrical/software boundary.

## What This Means for the Paper

This dataset supports the following claim:

> A flashed STM32 leaky quantum-control firmware emulator produced a
> secret-dependent PA0 timing envelope that was externally measurable with a
> logic analyzer. In this 1200-trace forced-label validation run, the timing
> leakage recovered the secret class with 100% threshold-classifier accuracy.

This dataset does not support the following claims by itself:

- It is not a real quantum-hardware measurement.
- It is not yet a full leaky-versus-padded hardware comparison.
- It does not yet prove the padded firmware removes the leak on hardware.

For the next paper, this is ready as the leaky hardware-validation result. The
next required dataset is the matching padded hardware capture using the same
measurement method.

## Recommended Next Step

Flash `simple-timing-attack-stm32-padded`, repeat the same Python and logic
analyzer capture workflow, and analyze the padded PA0 pulse widths. The expected
paper result is:

```text
leaky:  secret=1 measurably slower than secret=0
padded: secret=0 and secret=1 overlap near the same worst-case duration
```

