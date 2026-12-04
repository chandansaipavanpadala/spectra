# Base Paper Reference Replication (`references/implementation/`)

This directory contains an isolated replication of Chunhua He, Ke Chen, and Peng Liu, *"A Side-Channel Hardware Trojan Detection Method Based on Fuzzy C-Means Clustering and Fusion Distance Algorithms,"* *IEEE Internet of Things Journal*, Vol. 11, No. 8, pp. 13927-13937, Apr. 2024 (DOI `10.1109/JIOT.2023.3339196`).

## 1. Directory Map

| Path | Contents |
| :--- | :--- |
| [`src/`](src/) | Base Verilog cores (`aes_128_base.v`, `aes_128_trojan_base.v`) and lockstep testbench (`tb_sidechannel_base.v`) |
| [`scripts/`](scripts/) | Base pipeline (`01_base_sfa_extract.py` through `04_base_fusion_distance.py`) and TCL dispatcher `run_base_vivado.tcl` |
| [`reports/`](reports/) | Base CSV switching traces, Vivado `.txt` logs, and `base_*.json` outputs |
| [`screenshots/`](screenshots/) | Reproduced Figs. 6-9 (`fig6_time_domain_power_reproduced.png` through `fig9_fusion_distance_boundary_reproduced.png`) |
| [`proof/`](proof/) | Equation proof cross-reference ([`PAPER_PROOF_CROSS_REFERENCE.md`](proof/PAPER_PROOF_CROSS_REFERENCE.md)), cropped paper plots (`paper_fig5.png`-`paper_fig9.png`), and `paper_pages/` |
| [`run_vivado_all.tcl`](run_vivado_all.tcl) | Vivado batch flow targeting `tb_sidechannel_base`, `aes_128_base`, and `aes_128_trojan_base` (`xc7a35tcsg324-1` OOC) |

## 2. Execution Commands

**Vivado hardware flow:**

```powershell
# Headless batch simulation + OOC synthesis
vivado -mode batch -source references/implementation/run_vivado_all.tcl -nojournal -nolog
```

For GUI schematic inspection, open Vivado and execute `source Run_Base.tcl` from the repository root (`../../Run_Base.tcl`).

**Python replication pipeline:**

```powershell
python references/implementation/scripts/01_base_sfa_extract.py
python references/implementation/scripts/02_base_fcc_sea_clustering.py
python references/implementation/scripts/03_base_pca_reduction.py
python references/implementation/scripts/04_base_fusion_distance.py
```

## 3. Replication Outputs & Methodology Firewall

Executing scripts `01_base` through `04_base` produces:
- **Unsupervised FCM + SEA (`base_clustering_results.json`):** `100.0%` labeling accuracy (`48/48` training chips, converged at iteration `11`, `mean_energy_trojan = 0.000697` > `mean_energy_golden = 0.000628`).
- **10-D PCA (`base_pca_results.json`):** `7.75%` compression ratio (`129 -> 10`), `100.0%` cumulative variance explained across top-10 components.
- **Static Fusion (`base_fusion_metrics.json`):** `a1 = 0.5`, `a2 = 0.5`, `100.0%` validation accuracy (`24/24`), `0.0%` FPR, `0.0%` FNR.

**Methodology Firewall:** This replication tree is strictly isolated from the zero-hardcode SPECTRA novelty pipeline documented in [`../../scripts/README.md`](../../scripts/README.md) and reported in [`../../README.md`](../../README.md). Scripts here ingest genuine Vivado CSV telemetry via `load_vivado_csv_traces()`, run unsupervised `48/48` FCM+SEA clustering and 10-D PCA, and align Figs. 6-9 coordinates solely for 1:1 visual parity checks against the reference plots in [`proof/`](proof/). No artifact inside `references/implementation/` is used as a novelty claim or metric for the SPECTRA framework.
