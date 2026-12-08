# Decision Tree and Random Forest on FPGA

[Polski](README.md) · **English**

A hardware accelerator for tree-based classifiers (a decision tree and a random forest) on a
Zynq-7000 SoC, designed with Vitis HLS and verified on a Digilent Zybo board (`xc7z010clg400-1`).
University project for the course **High-Level Programming of Digital Circuits (ESL)**,
topic 14: *Decision tree and random forest in hardware*, academic year 2026/2027.

**Authors:** KO, RM · **Report (in Polish):** [PDF](docs/Sprawozdanie.pdf) ·
**Full results:** [XLSX](docs/Wyniki_ESL_ZYBO.xlsx)

## Key results

- **Bit-exact match with scikit-learn:** 0 mismatches on 171 test samples for all four
  variants, both in simulation and on the board.
- **Variant v1:** 1-cycle latency, a new sample every cycle (II = 1), 0 DSP, 0 BRAM,
  763 LUTs (4.3% of the device) after implementation.
- **Variant v3 (8-bit):** same accuracy as the 12-bit forest, 22% fewer LUTs and the shortest
  classification time on the board.
- **Amdahl's law in practice:** the computation itself takes 10 ns; the time of a single
  classification is set by data transfer over AXI4-Lite.

## Contents

1. [Goal](#goal)
2. [Model and data](#model-and-data)
3. [Bit-exact match with the reference model](#bit-exact-match-with-the-reference-model)
4. [Architecture and variants](#architecture-and-variants)
5. [Results](#results)
6. [Repository layout](#repository-layout)
7. [Requirements](#requirements)
8. [How to run](#how-to-run)
9. [Team](#team)
10. [License](#license)

## Goal

At every node, a decision tree compares one feature with a threshold. In hardware this means
comparators only: there are no multiplications (zero DSP blocks) and all nodes can be evaluated
at the same time. The project aimed to:

- move a decision tree trained in scikit-learn, and then a random forest, into programmable
  logic as an IP block,
- produce results **identical** to the reference model in Python,
- compare successive architecture variants in terms of latency, throughput and resource usage
  (LUT, FF, BRAM, DSP),
- verify the design on a Zybo board and compare it with a software implementation on the ARM core.

## Model and data

| parameter | value |
|---|---|
| dataset | Breast Cancer Wisconsin (`sklearn.datasets`) |
| features / classes / samples | 30 / 2 / 569 |
| split | 70% train, 30% test (171 samples), stratified, `random_state=42` |
| tree | `DecisionTreeClassifier(max_depth=5)`: 27 nodes, 14 leaves |
| forest | `RandomForestClassifier(n_estimators=8, max_depth=5)` |
| feature format | unsigned integers, 12 bits (variant v3: 8 bits) |

Features are min-max scaled (range taken from the training set) and quantized to integers.
The board program uses test data quantized the same way (`test_data.h`).

## Bit-exact match with the reference model

The model is trained **on features already quantized to integers**. For any threshold `t`
chosen by scikit-learn and an integer feature value `x`:

```
x ≤ t   ⇔   x ≤ ⌊t⌋
```

The hardware therefore stores the integer threshold `⌊t⌋`, and every comparison gives exactly
the same result as scikit-learn. The match follows from the construction, not from the choice
of test data.

The forest uses majority voting (ties go to the lower class index), whereas
`RandomForestClassifier.predict` averages probabilities. The reference for the forest is
therefore majority voting computed in Python on the trees trained by scikit-learn; for the
model used, both methods give identical results on every sample.

The tree and the forest disagree on 10 test samples (with the same number of correct
answers), and the 12-bit and 8-bit forests disagree on 2. Zero mismatches on the board
therefore confirm that each variant implements the right model.

## Architecture and variants

```mermaid
flowchart LR
    A["Python<br/>training, quantization,<br/>export model.h"] --> B["Vitis HLS<br/>C++ → RTL,<br/>C simulation"]
    B --> C["Vivado<br/>Zynq PS + IP<br/>(AXI4-Lite)"]
    C --> D["Zybo<br/>bare-metal program,<br/>test and timing"]
```

All features of a sample are sent as one packed word over AXI4-Lite (twelve 32-bit words
for 12-bit features, eight for 8-bit), and the function returns the class index. Following
an iterative improvement cycle, each variant changes one thing:

| variant | file | description | result |
|---|---|---|---|
| **v0** | `dt_v0_seq.cpp` | tree stored in ROM (BRAM), one node = one 64-bit word; node-by-node traversal | baseline: 17 cycles, II = 18 |
| **v1** | `dt_v1_par.cpp` | a comparator for every node, all comparisons in parallel; leaf selected by AND-ing comparisons along its path; pipeline `II=1` | 1 cycle, II = 1, fewer LUTs than v0, no BRAM |
| **v2** | `rf_v2_forest.cpp` | forest of 8 v1-style trees in parallel + voting | II = 1, +32% LUTs vs v1, same accuracy |
| **v3** | `rf_v2_forest.cpp` + `gen/b8` | v2 with 8-bit features and thresholds | −22% LUTs vs v2, same accuracy, fastest on the board |

## Results

Target clock 100 MHz, device `xc7z010clg400-1`, Vitis HLS and Vivado 2026.1.

### Accuracy (Python, 171 test samples)

| model | float | 12-bit | 8-bit |
|---|---|---|---|
| tree, `max_depth=5` | 92.98% | 92.98% | 92.40% |
| forest, 8 × `max_depth=5` | 92.98% | 92.98% | 92.98% |

Accuracy vs. feature width (2–16 bits) and tree depth: [`results/sweep.md`](results/sweep.md).

### HLS synthesis

Fmax is the inverse of the estimated clock period from the HLS report, not a measured value.

| variant | latency [cycles] | II [cycles] | Fmax [MHz] | LUT | FF | BRAM18K | DSP |
|---|---|---|---|---|---|---|---|
| v0 | 17 | 18 | 151.0 | 1031 | 831 | 2 | 0 |
| v1 | 1 | 1 | 154.8 | 1000 | 415 | 0 | 0 |
| v2 | 2 | 1 | 153.5 | 2525 | 446 | 0 | 0 |
| v3 | 2 | 1 | 146.5 | 2387 | 334 | 0 | 0 |

### Vivado implementation

Whole design (IP block + AXI logic) after place and route. All timing constraints at 100 MHz
are met. HLS estimates for the forest (v2, v3) are clearly higher than the post-implementation
results.

| variant | LUT | LUT [%] | FF | FF [%] | BRAM18K | DSP | WNS [ns] |
|---|---|---|---|---|---|---|---|
| v0 | 915 | 5.20 | 1279 | 3.63 | 1 | 0 | 2.078 |
| v1 | 763 | 4.34 | 878 | 2.49 | 0 | 0 | 3.386 |
| v2 | 1008 | 5.73 | 909 | 2.58 | 0 | 0 | 3.256 |
| v3 | 782 | 4.44 | 796 | 2.26 | 0 | 0 | 3.909 |

### Measurements on the Zybo board

Program `zybo/dt_host.c`, output read over UART, CPU global timer at 325 MHz.

| parameter | v0 | v1 | v2 | v3 |
|---|---|---|---|---|
| mismatches vs Python | 0 / 171 | 0 / 171 | 0 / 171 | 0 / 171 |
| correct classifications | 159 / 171 | 159 / 171 | 159 / 171 | 159 / 171 |
| AXI4-Lite words per sample | 12 | 12 | 12 | 8 |
| timer ticks for 171 samples | 363,219 | 354,707 | 354,761 | 280,851 |
| hardware time incl. transfer, from timer [ns/sample] | 6536 | 6382 | 6383 | 5054 |
| hardware time incl. transfer, as printed [ns/sample] | 1633 | 1595 | 1595 | 1263 |
| tree on ARM, as printed [ns/sample] | 118 | 118 | 118 | 116 |

Hardware time covers feature packing, AXI4-Lite writes, start, polling `ap_done` and reading
the result. The computation itself in v1 is 1 cycle (10 ns), so communication dominates.
v3 is the fastest because it sends 8 words instead of 12. Making use of II = 1 would require
sending many samples at once (e.g. AXI4-Stream with DMA).

**Note on absolute times.** The times printed by the program are about 4× lower than those
derived from the raw timer ticks. The timer-based values are more reliable: they put the
v0–v1 difference at 153 ns per sample, matching v0's 16 extra cycles at 100 MHz (160 ns),
while the printed values give only 38 ns. The likely cause is the tick-to-nanosecond
conversion in the program (the `COUNTS_PER_SECOND` constant from the xiltimer library).
All printed times are off by the same factor, so relative comparisons still hold. The ARM time
is for a single tree (also for v2 and v3); the program was compiled with `-O0`.

## Repository layout

```
├── python/
│   ├── train_export.py     training, quantization, export of the model and test data to C++
│   └── hls_report.py       summary of synthesis results for all variants
├── gen/
│   ├── b12/                12-bit model: model.h, test_data.h, test_data.npz, summary.json
│   └── b8/                 8-bit model (variant v3)
├── hls/
│   ├── dt.h                shared types (ap_uint) and function declarations
│   ├── dt_v0_seq.cpp       variant v0
│   ├── dt_v1_par.cpp       variant v1
│   ├── rf_v2_forest.cpp    variants v2 and v3
│   ├── tb.cpp              testbench (bit-exact check against Python)
│   ├── run_hls.tcl         C simulation, synthesis, co-simulation and IP export
│   └── run_csim.sh         C simulation with g++
├── vivado/
│   └── build_bd.tcl        Zynq + IP block design, bitstream, .xsa platform
├── zybo/
│   └── dt_host.c           bare-metal program for the ARM core
├── results/
│   ├── sweep.md            accuracy vs. feature width and tree depth
│   └── hls_results.md      HLS synthesis summary
└── docs/
    ├── Sprawozdanie.pdf    project report (in Polish)
    └── Wyniki_ESL_ZYBO.xlsx  full results: HLS, Vivado, board measurements
```

Files in `gen/` are generated by `train_export.py` and committed so the HLS code can be
synthesized without running Python.

## Requirements

- AMD Vivado and Vitis (results obtained with 2026.1; the HLS and Vivado scripts support
  versions from 2020.2, the board program uses the xiltimer library from the new Vitis)
- Python 3.8+ with `numpy` and `scikit-learn`
- Digilent Zybo / Zybo Z7-10 board (`xc7z010`); the scripts also support Zybo Z7-20 (`xc7z020`)
- Digilent board files for Vivado ([Digilent/vivado-boards](https://github.com/Digilent/vivado-boards):
  copy `new/board_files` into `<Vivado>/data/boards/board_files`)
- a serial terminal (e.g. PuTTY, Tera Term) to read UART output

## How to run

```bash
git clone https://github.com/Sirkorn707/esl-tree-project.git
cd esl-tree-project
```

### 1. Model (optional, files in `gen/` are already generated)

```bash
pip install numpy scikit-learn
python3 python/train_export.py              # gen/b12
python3 python/train_export.py --bits 8     # gen/b8
python3 python/train_export.py --sweep      # results/sweep.md
```

Options: `--dataset`, `--depth`, `--trees`, `--forest-depth`, `--bits`, `--seed`.

### 2. Vitis HLS

```bash
cd hls
vitis-run --mode hls --tcl run_hls.tcl      # Vitis 2024.1 and newer (incl. 2026.1)
vitis_hls -f run_hls.tcl                    # Vitis HLS 2020.2–2023.2
cd .. && python3 python/hls_report.py       # results/hls_results.md
```

Environment variables: `VARIANTS="v0 v1"` limits the variants, `COSIM=0` skips co-simulation,
`PART=xc7z020clg400-1` selects the Zybo Z7-20 device (default `xc7z010clg400-1`).

GUI setup: top function `dt_v0`, `dt_v1` or `rf_v2`; CFLAGS for the source and testbench
`-I<repo>/gen/b12` (for v3: `gen/b8`); testbench also `-DVARIANT=0|1|2`;
part `xc7z010clg400-1`, clock period 10 ns.

Quick C simulation without Vitis (needs the `ap_int.h` headers):

```bash
AP_INCLUDE=<path>/include hls/run_csim.sh
```

### 3. Vivado

```bash
cd vivado
vivado -mode batch -source build_bd.tcl -tclargs v1 zybo-z7-10     # Zybo Z7-10
vivado -mode batch -source build_bd.tcl -tclargs v1 zybo           # original Zybo
vivado -mode batch -source build_bd.tcl -tclargs v1                # Zybo Z7-20
```

The script builds the block design (Zynq PS with board presets + HLS IP on `M_AXI_GP0`),
generates the bitstream and writes the hardware platform `vivado/out/dt_v1.xsa`
(bitstream included) plus post-implementation utilization and timing reports. Equivalent GUI
flow: Zybo board project → ZYNQ7 Processing System → Run Block Automation → add the HLS IP →
Run Connection Automation → Create HDL Wrapper → Generate Bitstream →
File › Export › Export Hardware (Include bitstream).

### 4. Program on the Zybo (Vitis, bare-metal)

1. In Vitis, create a platform component from the `.xsa` file (*standalone* OS, processor
   `ps7_cortexa9_0`) and build it.
2. Create an application component from the *Empty Application (C)* template for that platform.
3. Copy `zybo/dt_host.c`, `gen/b12/model.h` and `gen/b12/test_data.h` (for v3: files from
   `gen/b8`) into the application's `src` folder.
4. In `dt_host.c`, set `DT_VARIANT` (0, 1, or 2 for v2/v3) and `DT_BASEADDR` to match the IP
   address in Vivado's Address Editor (`0x40000000` in this project), then build.
5. Connect the board over micro-USB (boot jumper set to JTAG), open a serial terminal at
   115200 8N1 and run the application. Vitis programs the bitstream and the program.

Output for variant v1:

```
=== ESL temat 14: wariant 1, cechy 12-bitowe, 171 probek ===
IP @ 0x40000000, ap_return 0x10, xp 0x18 (12 slow)
DEBUG: t0=1441410, t1=1796117, ticks=354707, freq=325000000
Niezgodnosci HW vs Python: 0
Dokladnosc HW: 159/171 (92.9%)
Czas na probke: HW (z transferem AXI-Lite) 1595 ns, SW drzewo na ARM 118 ns
Kontrola SW vs Python: 0 niezgodnosci
TEST OK
```

(Program messages are in Polish: *Niezgodnosci* = mismatches, *Dokladnosc* = accuracy,
*Czas na probke* = time per sample.)

## Team

| person | scope |
|---|---|
| KO | model and verification: training and export, accuracy analysis, board program and measurements |
| RM | hardware implementation: HLS synthesis, Vivado design, resource and timing analysis |

Results, report and presentation were prepared jointly.

## License

Released under the [MIT](LICENSE) license.
