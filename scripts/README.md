# Python Pipeline & Vivado Automation Runbook (`scripts/`)

This directory contains the zero-hardcode SPECTRA Python pipeline and Vivado TCL scripts. For RTL specifications see [`../src/README.md`](../src/README.md); for output artifact schemas see [`../reports/README.md`](../reports/README.md).

## 1. Python Pipeline Contract

| Script | Purpose | Primary Inputs | Generated Outputs | Approx. Runtime |
| :--- | :--- | :--- | :--- | :--- |
| [`spectra_signal_core.py`](spectra_signal_core.py) | Shared CSV loader, Eq. (3) grid, Butterworth trace synthesizer, AHBE/single-bin extractors, zero-leak classifier | Imported by Scripts `01`, `05`, `06` | In-memory NumPy arrays & classification dicts | Module only |
| [`01_sfa_feature_extract.py`](01_sfa_feature_extract.py) | Synthesizes 72 die traces (`48` train / `24` val, `6%` PVT) from Vivado CSVs and extracts 129-D AHBE eigenvectors | `reports/power_trace_*.csv` | `reports/spectral_eigenvectors.json`, `screenshots/time_domain_traces.png`, `screenshots/sfa_spectrum_comparison.png` | `~5-10 s` |
| [`02_fcc_sea_clustering.py`](02_fcc_sea_clustering.py) | Unsupervised FCM (`c=2, m=2.0, tol=1e-6`) + SEA cluster polarity assignment | `reports/spectral_eigenvectors.json` | `reports/clustering_results.json` | `< 1 s` |
| [`03_pca_dimension_reduc.py`](03_pca_dimension_reduc.py) | Unsupervised SVD 10-D PCA projection (`coeff`) and per-cluster `24x10` covariances | `spectral_eigenvectors.json`, `clustering_results.json` | `reports/pca_subspace.json`, `screenshots/pca_3d_clusters.png` | `< 1 s` |
| [`04_fusion_classifier.py`](04_fusion_classifier.py) | Scale-normalized inverse-variance ED+MD fusion and blind 24-die validation | `spectral_eigenvectors.json`, `clustering_results.json`, `pca_subspace.json` | `reports/detection_report.json`, `screenshots/fusion_distance_classification.png`, `screenshots/confusion_matrix.png` | `< 1 s` |
| [`05_noise_robustness_sweep.py`](05_noise_robustness_sweep.py) | Compares Baseline He et al. vs. SPECTRA across `30-5 dB` SNR and `0.0%-3.0%` clock drift (`48` train / `24` val per step) | `reports/power_trace_*.csv` | `reports/noise_robustness_results.json`, `screenshots/noise_robustness_sweep.png` | `~45-90 s` |
| [`06_benchmark_generalization.py`](06_benchmark_generalization.py) | Evaluates `AES-T100`, `AES-T400`, and `AES-T800` at `6%` PVT, `25 dB` SNR, `0.2%` drift | `reports/power_trace_*.csv` | `reports/multi_benchmark_report.json`, `screenshots/benchmark_comparison.png` | `~15-25 s` |
| [`07_synth_utilization_table.py`](07_synth_utilization_table.py) | Audits RTL registers and parses real Vivado `.txt` reports (`Zero hardcoding`) | `src/aes_128*.v`, `reports/vivado_*.txt` | `reports/fpga_hardware_utilization.json` + stdout audit | `< 1 s` |
| [`../run_complete_co_simulation.py`](../run_complete_co_simulation.py) | Master orchestrator running Vivado (if in `PATH`), Base `01-04`, and SPECTRA `01-07` | All above + `references/implementation/` | Full regenerated base + novelty reports & plots | `~1-3 min` |

### Core Algorithmic Guarantees

- **Strict CSV Hardware Grounding:** `load_vivado_csv_traces()` raises `FileNotFoundError` if Vivado CSV traces are missing (no synthetic fallback).
- **AHBE Extraction:** Computes positive-spectrum `rfft` and uses `np.partition` (`O(W_k)`) to select top-5 bins inside `W_k = max(200, floor(0.032 * bin_k))` (`+/- 500 kHz` floor, `+/- 3.2%` scaling) around the canonical 129 Eq. (3) frequencies before L2 normalization.
- **Zero Label Leakage:** Scripts `02`-`06` derive FCM centroids, SEA polarity, PCA eigenvectors, class covariances, normalization means (`scale_ED`, `scale_MD`), and entropy-audited fusion weights strictly from the `48` unlabeled training dies before scoring the `24` blind validation dies.
- **Scale-Normalized Fusion Weights:** Divides raw `ED` and `MD` by their training mean scales (`ED_tilde`, `MD_tilde`), applies inverse-variance weighting clipped to `[0.20, 0.80]`, and audits balance with Shannon entropy `H(p)`.
- **Zero-Hardcode Hardware Audit:** `07_synth_utilization_table.py` fails immediately if Vivado `.txt` reports are absent and asserts `trojan_luts > golden_luts` and `trojan_ffs > golden_ffs`.

## 2. Reproduction Commands

Install Python dependencies once:

```powershell
pip install numpy scipy matplotlib
```

Run the SPECTRA novelty pipeline sequentially from repository root:

```powershell
python scripts/01_sfa_feature_extract.py
python scripts/02_fcc_sea_clustering.py
python scripts/03_pca_dimension_reduc.py
python scripts/04_fusion_classifier.py
python scripts/05_noise_robustness_sweep.py
python scripts/06_benchmark_generalization.py
python scripts/07_synth_utilization_table.py
```

Or execute the combined Vivado + Base Paper + SPECTRA verification suite:

```powershell
python run_complete_co_simulation.py
```

## 3. Vivado TCL Automation Reference

### Batch Mode (Headless Artifact Regeneration)

```powershell
vivado -mode batch -source run_vivado_all.tcl -nojournal -nolog
```

[`../run_vivado_all.tcl`](../run_vivado_all.tcl) dispatches [`run_vivado_full_flow.tcl`](run_vivado_full_flow.tcl), which builds an out-of-tree Artix-7 (`xc7a35tcsg324-1`) project, runs `tb_sidechannel` for `1,000` cycles, copies `power_trace_*.csv` to `reports/` and `references/implementation/reports/`, and runs OOC synthesis on `aes_128` and `aes_128_trojan` to export utilization, power, and timing `.txt` reports.

### GUI Mode (Interactive Schematic & Simulation Inspection)

Run inside Vivado Tcl Console (`Tools -> Run Tcl Script...`) after opening the project `.xpr`:

- `source Run_Spectra.tcl` ([`../Run_Spectra.tcl`](../Run_Spectra.tcl)): Sets `tb_sidechannel`, calls `update_compile_order -fileset sim_1`, sets `xsim.simulate.runtime` to `all`, launches simulation once (no duplicate `run all`), copies CSVs, runs Golden & Trojan OOC synthesis with `update_compile_order -fileset sources_1`, and leaves the synthesized Trojan schematic open in the GUI.
- `source Run_Base.tcl` ([`../Run_Base.tcl`](../Run_Base.tcl)): Identical GUI workflow targeting `tb_sidechannel_base`, `aes_128_base`, and `aes_128_trojan_base` under `references/implementation/`.

### Deprecated / Unused Legacy Scripts

- [`recreate_project.tcl`](recreate_project.tcl) and [`export_screenshots.tcl`](export_screenshots.tcl) are **deprecated** early-draft helpers targeting legacy part `xc7a200tfbg676-2` / missing filesets. They are retained only for historical Git continuity and must **not** be executed.
