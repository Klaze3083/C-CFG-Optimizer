# C-CFG-Optimizer

A static analysis and compiler optimization pipeline for C programs, built in Python.

Parses C source code into a **Control Flow Graph (CFG)**, runs **dataflow analyses**, and applies **compiler optimizations** — producing a visual before/after comparison of the CFG.

---

## Pipeline Overview

```
C Source File
     │
     ▼
 Phase 1: CFG Construction      (pycparser → BasicBlocks → NetworkX DiGraph)
     │
     ▼
 Phase 2: Static Analysis       (Reaching Definitions + Live Variable Analysis)
     │
     ▼
 Phase 3: Optimizations         (Constant Folding/Propagation, DCE, Unreachable Code Removal)
     │
     ▼
 CFG Visualization              (Graphviz → cfg_original.png + cfg_optimized.png)
```

---

## Features

### Phase 1 — CFG Construction
- Parses C files using `pycparser` (no custom parser needed)
- Handles `if`, `while`, `for`, `do-while`, and nested compound statements
- Each node is a typed **Basic Block** (start, end, control, stmt)
- Partial CFG generation on parse error, with the error block highlighted in red

### Phase 2 — Static Analysis
| Analysis | Direction | Purpose |
|---|---|---|
| Reaching Definitions | Forward | Detects uninitialized variable uses |
| Live Variable Analysis | Backward | Identifies dead assignments |

Both use iterative fixed-point dataflow with gen/kill sets.

### Phase 3 — Optimizations
| Optimization | Requirement |
|---|---|
| Constant Folding | AST/CFG traversal |
| Constant Propagation | Reaching Definitions |
| Dead Code Elimination | Live Variable Analysis |
| If Simplification | Constant condition detection |
| Unreachable Code Removal | Graph reachability (BFS/DFS) |

> Constant Propagation includes loop-node safety guards to prevent incorrect substitution of induction variables.

---

## Getting Started

### Prerequisites
- Python 3.8+
- Graphviz installed on your system: https://graphviz.org/download/

### Installation

```bash
git clone https://github.com/Klaze3083/C-CFG-Optimizer.git
cd C-CFG-Optimizer
pip install -r requirements.txt
```

### Usage

```bash
python src/main.py path/to/your_file.c
```

**Output files generated:**
- `cfg_original.png` — CFG before any optimization
- `cfg_optimized.png` — CFG after all passes
- `analysis_report.txt` — Full dataflow analysis with warnings

### Example

```bash
python src/main.py datasets/test.c
```

Sample `test.c` is included in `datasets/`. It contains deliberate dead assignments, a constant-foldable expression, and an always-false `if(0)` branch — designed to exercise all optimization passes.

---

## Example Output

| Before Optimization | After Optimization |
|---|---|
| ![CFG Original](output/cfg_original.png) | ![CFG Optimized](output/cfg_optimized.png) |

---

## Tech Stack

- **Language**: Python 3
- **Parsing**: [pycparser](https://github.com/eliben/pycparser)
- **Graph**: [NetworkX](https://networkx.org/)
- **Visualization**: [Graphviz](https://graphviz.org/)

---

## Project Context

Built as part of **CS3xx: Programming Paradigms and Pragmatics** under **Dr. Jagpreet Singh** at IIT Ropar.

Datasets targeted: [SV-COMP](https://sv-comp.sosy-lab.org/) and [IBM CodeNet](https://github.com/IBM/Project_CodeNet).

---

## License

MIT License — see [LICENSE](LICENSE) for details.
