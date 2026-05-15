# wbqspiflash — RTL-to-GDSII Physical Design with OpenLane

End-to-end **RTL → GDSII** implementation of the `wbqspiflash` (Wishbone Quad SPI Flash) controller on the **SkyWater 130 nm** open-source PDK, using the **OpenLane** flow. The project explores the classic frequency-vs-area trade-off through controlled experiments at every stage — synthesis, floorplanning, power planning, placement, clock tree synthesis, and routing — and adds a small **polynomial-regression model** to predict timing outcomes (WNS / TNS) for new (frequency, utilisation) configurations.

<p align="left">
  <img src="https://img.shields.io/badge/Flow-OpenLane-1B5E9E">
  <img src="https://img.shields.io/badge/PDK-SkyWater_sky130A-FF6F00">
  <img src="https://img.shields.io/badge/Std_Cells-sky130__fd__sc__hd-555">
  <img src="https://img.shields.io/badge/Synth-Yosys-blueviolet">
  <img src="https://img.shields.io/badge/PnR-OpenROAD-2E7D32">
  <img src="https://img.shields.io/badge/Viewer-KLayout-D35400">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white">
</p>

---

## Table of Contents
- [Highlights](#highlights)
- [Headline Results](#headline-results)
- [Repository Structure](#repository-structure)
- [Flow Overview](#flow-overview)
  - [1. Synthesis](#1-synthesis)
  - [2. Floorplanning & Power Planning](#2-floorplanning--power-planning)
  - [3. Placement](#3-placement)
  - [4. Clock Tree Synthesis](#4-clock-tree-synthesis)
  - [5. Routing](#5-routing)
- [Iteration Log](#iteration-log)
- [Timing Prediction Model](#timing-prediction-model)
- [Validation](#validation)
- [Running the Flow](#running-the-flow)
- [Future Work](#future-work)
- [References](#references)
- [License](#license)

---

## Highlights

- **Full RTL2GDSII implementation** of `wbqspiflash` using OpenLane on the open `sky130A` PDK with `sky130_fd_sc_hd` standard cells.
- **Custom pin planning.** Wishbone inputs steered to **East/West**, outputs to **North/South**, with `i_wb_data[*]` constrained to West and `o_wb_data[*]` to North via a hand-written `pin_order.cfg`.
- **Multi-layer power distribution network.** Modified `pdn_cfg.tcl` to add power straps across **all five metal layers (met1 → met5)** and place orthogonal core rings on `met1` + `met4`.
- **Two-axis design exploration.** Side-by-side comparison of *Balanced* vs *Aggressive-Timing* configurations at both **placement** (resizer margins, displacement) and **CTS** (sink clustering size and diameter).
- **Routing-iteration sweep.** Identified the minimum `DRT_OPT_ITERS` value required for zero DRC violations.
- **Predictive timing model.** Degree-2 polynomial regression trained on iteration history to predict WNS/TNS surfaces over (frequency, utilisation) — used as a guide for the next iteration direction, not as a substitute for STA.

---

## Headline Results

| Metric | Achieved |
|---|---|
| **Max working frequency (timing-clean)** | **127 MHz** (7.9 ns period) |
| **Min die area (timing-clean)** | **48,128 µm²** (core = 24,064 µm², 50% utilisation) |
| **Die dimensions (final LEF)** | 271.925 µm × 280.965 µm |
| **Setup slack (final)** | 0.00 ns — MET |
| **Hold slack (final)** | 0.00 ns — MET |
| **Routing DRC violations** | 0 (at `DRT_OPT_ITERS = 64`) |
| **PDN layers** | met1 → met5, orthogonal rings on met1/met4 |
| **Target PDK / cells** | sky130A / sky130_fd_sc_hd |

> **Trade-off summary.** Pushing for higher frequency (e.g. 166.6 MHz at 40% utilisation) consistently produced setup violations even after aggressive resizing. The Pareto-optimal corner that satisfied both timing and DRC was **127 MHz @ 50% utilisation**.

---

## Repository Structure

```
.
├── designs/wbqspiflash/
│   ├── config.tcl                  # OpenLane top-level config
│   ├── pin_order.cfg               # Custom pin placement (E/W inputs, N/S outputs)
│   └── src/                        # RTL sources
├── scripts/openroad/
│   └── pdn_cfg.tcl                 # Modified PDN: straps on met1–met5, orthogonal rings
├── runs/                           # Per-iteration OpenLane runs (final_v*/)
│   └── final_v331/
│       ├── results/
│       │   ├── final/{gds,lef,def}
│       │   └── routing/wbqspiflash.def
│       └── reports/
│           ├── synthesis/
│           ├── placement/
│           ├── cts/
│           └── routing/
├── prediction/
│   ├── timing_predictor.py         # sklearn polynomial regression (deg=2)
│   └── iteration_data.csv
├── docs/
│   ├── report.pdf                  # Full project report
│   └── figures/                    # PDN screenshots, layout snapshots, etc.
└── README.md
```

---

## Flow Overview

### 1. Synthesis
Logic synthesis is performed by **Yosys** under OpenLane. The synthesis strategy is switched between `AREA3` and `DELAY3` depending on the iteration goal (small area vs. high frequency).

| Parameter | Value |
|---|---|
| `SYNTH_CLOCK_UNCERTAINITY` | 0.15 ns |
| `SYNTH_CLOCK_TRANSITION` | 0.5 ns |
| `SYNTH_TIMING_DERATE` | 0.1 |
| `SYNTH_BUFFERING` | 1 |
| `SYNTH_SIZING` | 1 |
| `SYNTH_MAX_FANOUT` | 14 *(raised to 20 to clear residual fanout warnings)* |
| `SYNTH_MAX_TRAN` | 3.0 ns |
| `SYNTH_MAX_CAP` | 0.15 pF |
| `SYNTH_STRATEGY` | `AREA 3` ↔ `DELAY 3` |

### 2. Floorplanning & Power Planning

**Pin placement.** A custom `pin_order.cfg` enforces the side assignment requested by the spec — inputs on East/West, outputs on North/South, with two dedicated bus side-locks:

| Direction | Pins |
|---|---|
| **North** (outputs) | `o_wb_data[*]`, `o_wb_ack`, `o_wb_stall`, `o_qspi_*`, `o_interrupt` |
| **South** | Additional outputs (`o_wb_data.*`) |
| **East** (inputs) | `i_clk`, `i_wb_addr.*`, `i_wb_cyc`, `i_wb_ctrl_stb`, `i_wb_we`, `i_wb_data_stb`, `i_qspi_dat.*` |
| **West** (inputs) | `i_wb_data[*]` only |

Pin thickness = 1× default width, length = 2 µm.

**Power distribution network.** `pdn_cfg.tcl` is edited so that straps appear on **all five metal layers** and the two core rings sit on orthogonal layers (`met1` horizontal + `met4` vertical):

| PDN parameter | Value |
|---|---|
| Rails layer | `met1` |
| MID1 / MID2 | `met2` / `met3` |
| LOWER / UPPER | `met4` / `met5` |
| VPITCH / HPITCH | 30.94 µm / 30.80 µm |
| VOFFSET / HOFFSET | 5.32 µm / 5.65 µm |
| VWIDTH / HWIDTH | 1.6 µm / 1.6 µm |
| VSPACING / HSPACING | 1.7 µm / 1.7 µm |

Connectivity vias are explicitly added between every consecutive metal pair (`met1↔met2`, `met2↔met3`, `met3↔met4`, `met4↔met5`).

### 3. Placement
Two placement configurations are compared:

| Variable | Config 1 — *Balanced* | Config 2 — *Aggressive Timing* |
|---|---:|---:|
| `PL_RESIZER_MAX_SLEW_MARGIN` | 10 | 15 |
| `PL_RESIZER_MAX_CAP_MARGIN` | 10 | 15 |
| `PL_RESIZER_SETUP_SLACK_MARGIN` | 0.1 | 0.2 |
| `PL_RESIZER_SETUP_MAX_BUFFER_PERCENT` | 30 | 40 |
| `PL_RESIZER_HOLD_MAX_BUFFER_PERCENT` | 30 | 40 |
| `PL_MAX_DISPLACEMENT_X` | 300 | 400 |
| `PL_MAX_DISPLACEMENT_Y` | 80 | 120 |
| Expected freq / area / robustness | High / Smaller / Good | Higher / Larger / Better |

Both configurations produced **positive post-placement slack (≈ 10.03 ns MET)** at the chosen target period; Config 2 was used for high-frequency targets and Config 1 for area-minimisation trials.

### 4. Clock Tree Synthesis
CTS is driven by OpenROAD's TritonCTS engine. Two sink-clustering strategies are compared:

| Variable | Config 1 — *Balanced CTS* | Config 2 — *Aggressive CTS* |
|---|---:|---:|
| `CTS_SINK_CLUSTERING_SIZE` | 30 | 15 |
| `CTS_SINK_CLUSTERING_MAX_DIAMETER` | 60 | 30 |
| Post-CTS setup slack (MET) | 4.71 ns | 4.60 ns |
| Post-CTS hold slack (MET) | 0.34 ns | 0.34 ns |
| Design area | 22,462 µm² (52% util.) | 23,262 µm² (54% util.) |

Smaller clusters (Config 2) buy a small skew/timing improvement at the cost of more clock buffers and ~3% extra area.

### 5. Routing
Routing uses TritonRoute's detailed router. A sweep on `DRT_OPT_ITERS` shows how violation count and runtime evolve:

| `DRT_OPT_ITERS` | Violations | Notes |
|---:|---:|---|
| 20 | 6 | Shortest runtime, fails sign-off |
| 30 | 12 | More iterations momentarily expose new violations |
| **64** *(OpenLane limit)* | **0** | Clean — used for final sign-off |

Post-routing artefacts are inspected in **KLayout**: the routed GDS (full physical detail) and the abstract LEF (used when the macro is dropped into another design) are compared side by side, and the auto-generated LEF dimensions are cross-checked against the floorplan area report.

---

## Iteration Log

| Trial | Target Freq | Core Util. | Outcome | Setup (W/T) | Hold (W/T) | DRC |
|:---:|---:|:---:|---|---:|---:|:---:|
| 1 | 166.6 MHz | 55% | Detailed routing violations | −1.19 / −145 | — | 12 |
| 2 | 166.6 MHz | 40% | Setup violation | −0.28 / −5.05 | 0 / 0 | 0 |
| 3 | 130 MHz | 50% | Setup violation | −2.11 / −122.32 | 0 / 0 | 0 |
| 4 | 127 MHz | 50% | Setup violation | −1.11 / −102.32 | 0 / 0 | 0 |
| **5** | **127 MHz** | **40%** | **Timing MET ✅** | **0.00 / 0.00** | **0 / 0** | **0** |
| 5b | 142.8 MHz | 45% | Setup violation | −3.32 / −246.05 | 0 / 0 | 0 |
| 6 | 83 MHz | 50% | Timing MET ✅ | 0.00 / 0.00 | 0 / 0 | 0 |

**Conclusions drawn from the sweep:**
- Above ~130 MHz, setup TNS grows quickly regardless of utilisation — the design is interconnect-bound at this PDK node.
- Lower utilisation (40%) consistently helps setup timing at high frequency because the placer has more room for buffer insertion.
- The Pareto-clean configuration is **Trial 5: 127 MHz @ 40% utilisation**.

---

## Timing Prediction Model

A lightweight predictor is fit on the iteration history to give early visibility into *where* the next trial should be aimed before committing the ~30-minute OpenLane runtime.

- **Model:** `sklearn.pipeline.Pipeline([PolynomialFeatures(degree=2), LinearRegression()])`
- **Features:** clock frequency (MHz), core utilisation (%)
- **Targets:** WNS (ns), TNS (ns)
- **Dataset:** 10 trials (7 from this project + 3 contributed by a peer running the same design)

The script produces a 4-panel figure: 3-D WNS / TNS surfaces and matching 2-D contour plots over (frequency, utilisation), with the actual trial points overlaid in red.

**Honest limitations.** With only 10 data points and a degree-2 polynomial, the model is **noisy and not predictive in absolute terms** — but the contour gradients still indicate a useful direction for the next iteration (which corner of the design space is likely to reduce TNS). The model is therefore used as a **search heuristic**, not as a substitute for full STA.

```python
# Minimal usage example
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression
from sklearn.pipeline import Pipeline

model = Pipeline([
    ('poly',   PolynomialFeatures(degree=2, include_bias=False)),
    ('linear', LinearRegression()),
])
model.fit(X, wns)                       # X: [[freq_MHz, util_pct], ...]
wns_pred = model.predict([[120, 45]])   # → expected WNS at 120 MHz, 45% util.
```

---

## Validation

**LEF / GDS dimensions** were cross-validated in KLayout against the OpenLane floorplan report (`3-initial_fp_die_area.rpt`):

| Source | Width (µm) | Height (µm) |
|---|---:|---:|
| Floorplan report | 271.925 | 280.965 |
| Generated LEF (KLayout ruler) | 271.925 | 280.965 |

**Pin layers** (per `config.tcl`):
- `FP_IO_HLAYER = met3`
- `FP_IO_VLAYER = met2`

Layer numbers were confirmed against the sky130 stream-mapping file at
`pdks/volare/sky130/.../sky130A.lyrc.tcl`.

---

## Running the Flow

> Requires a working OpenLane installation. Tested on the OpenLane Docker image with the `sky130A` PDK installed via `volare`.

```bash
# 1) Drop the design folder into your OpenLane install
cp -r designs/wbqspiflash $OPENLANE_ROOT/designs/

# 2) (Optional) replace OpenLane's stock PDN script with the custom one
cp scripts/openroad/pdn_cfg.tcl \
   $OPENLANE_ROOT/scripts/openroad/pdn_cfg.tcl

# 3) Run the full flow
cd $OPENLANE_ROOT
./flow.tcl -design wbqspiflash -tag final_run

# 4) Open the result in KLayout
klayout designs/wbqspiflash/runs/final_run/results/final/gds/wbqspiflash.gds
```

Key knobs to vary between iterations (in `designs/wbqspiflash/config.tcl`):

```tcl
set ::env(CLOCK_PERIOD)        "7.9"      ;# 127 MHz target
set ::env(FP_CORE_UTIL)        50
set ::env(SYNTH_STRATEGY)      "DELAY 3"  ;# or "AREA 3"
set ::env(FP_PIN_ORDER_CFG)    $::env(DESIGN_DIR)/pin_order.cfg
set ::env(DRT_OPT_ITERS)       64
```

---

## Future Work

- **Macro-aware floorplan**, if `wbqspiflash` is later integrated with hard macros (e.g. SRAMs), to validate the PDN under realistic blockage.
- **Hold-fix safety margin sweep** — current iterations show 0 ns hold slack, which is technically MET but leaves no PVT margin.
- **STA at slow / fast PVT corners** (`min` / `max`) in addition to the typical corner OpenLane reports by default.
- **Larger prediction dataset** (≥ 30 trials) to make the polynomial-regression model genuinely predictive, or to switch to Gaussian-process regression for principled uncertainty bounds.
- **Power and IR-drop analysis** with the chosen multi-layer PDN, comparing against an unmodified single-layer baseline.

---

## References

- **OpenLane** — open-source RTL2GDSII flow. <https://github.com/The-OpenROAD-Project/OpenLane>
- **OpenROAD** — placement, CTS, and routing engines. <https://theopenroadproject.org/>
- **SkyWater 130 nm PDK** — open-source process design kit. <https://github.com/google/skywater-pdk>
- **Yosys** — RTL synthesis. <https://yosyshq.net/yosys/>
- **KLayout** — layout viewer / editor. <https://www.klayout.de/>
- **wbqspiflash RTL** — Wishbone Quad SPI Flash controller (ZipCPU).

---

## License

The physical-design scripts and configuration in this repository are released under the **MIT License** — see `LICENSE`.

The `wbqspiflash` RTL is governed by its own upstream license; please consult the original repository before redistribution. The `sky130A` PDK is distributed by SkyWater / Google under the Apache 2.0 License.
