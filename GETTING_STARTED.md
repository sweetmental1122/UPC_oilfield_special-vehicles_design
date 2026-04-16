# Getting Started

This project contains Python scripts for analyzing axle load distribution and dynamic performance of a 4-axle oilfield special vehicle (8×8 chassis), developed as part of a vehicle engineering capstone at UPC.

## Prerequisites

Make sure you have Python 3.7+ installed, then install the required dependencies:

```bash
pip install numpy matplotlib
```

> On some systems, Chinese fonts (SimHei / Microsoft YaHei) may not be available. If you see garbled text in plots, install a compatible font or change `plt.rcParams['font.sans-serif']` in each script to a font available on your system.

---

## Scripts Overview

| File | Description |
|------|-------------|
| `calculate.py` | Simplified axle load model — treats front pair (axle 1+2) as equal, rear pair (axle 3+4) as equal |
| `calculate_new.py` | Upgraded model — load inversely proportional to distance from CG, based on suspension stiffness assumptions |
| `dynamic_simulation.py` | Vehicle dynamics simulation — traction/resistance balance, power balance, acceleration curves |

---

## How to Run

### 1. Simplified Axle Load Calculation

```bash
python calculate.py
```

Outputs axle load distribution as CG position varies from axle 2 to axle 3, and shows 4 plots.

---

### 2. Upgraded Axle Load Calculation (Recommended)

```bash
python calculate_new.py
```

Uses the suspension-stiffness-based model. Also compares new vs old model results and saves a comparison to `output.txt`.

---

### 3. Dynamic Performance Simulation

```bash
python dynamic_simulation.py
```

Calculates max speed, max grade, and generates 3 charts saved as PNG files:
- `驱动力-行驶阻力平衡图.png`
- `功率平衡图.png`
- `加速度曲线图.png`

---

## Vehicle Parameters (Default)

| Parameter | Value |
|-----------|-------|
| Total mass | 24,700 kg |
| Axle 1-2 spacing | 1,800 mm |
| Axle 2-3 spacing | 4,800 mm |
| Axle 3-4 spacing | 1,400 mm |
| Engine torque (peak) | 2,300 N·m |
| Final drive ratio | 6.727 |

To change these, edit the `__init__` method of the relevant class in each script.
