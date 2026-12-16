# ACA-Project

Advanced Computer Architecture course project: **Exploring Performance–Energy Trade-offs Using
Energy Roofline Models**. It reproduces Choi et al., "A roofline model of energy" (IPDPS 2013) and
"Algorithmic time, energy, and power on candidate HPC compute building blocks" (IPDPS 2014) on a
hybrid Intel laptop CPU (Core i5-13420H), with turbo on and turbo off.

Authors: Sai Abhinav and Nikhil

## Main result

The model fits the CPU closely (median energy error 1.7%), and race-to-halt holds at a fixed clock
(B_τ > B̂_ε with turbo on and off). But turning turbo off makes every kernel 2–3× more energy-efficient,
which the model cannot predict, because its constants belong to one frequency and voltage.

## Repository layout

| Path | Contents |
|---|---|
| `energy-roofline/report/report.md` | **the report** |
| `energy-roofline/report/slides/presentation.pdf` | **final presentation** (Beamer source: `presentation.tex`) |
| `energy-roofline/report/figures/` | all figures and fitted summaries, for each dataset and the comparisons |
| `energy-roofline/` | benchmarks (`bench.c`, `kernels.c`, `rapl.h`, `run.sh`) and analysis (`analyze.py`, `compare.py`); see its [README](energy-roofline/README.md) to reproduce everything |
| `energy-roofline/data/` | raw measurements: turbo on (two runs) and turbo off |
| `References/` | the two papers |

## Building the slides

```bash
cd energy-roofline/report/slides
latexmk -pdf presentation.tex
```
