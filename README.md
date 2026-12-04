# SPECTRA

**A Side-Channel Hardware Trojan Detection Framework Based on Spectral Feature Analysis, Enhanced Clustering, and Adaptive Fusion Distance**

Status: Completed and Verified | Course: `23ECE341` Hardware Security and Trust | Institution: Amrita School of Engineering, Bengaluru

## Overview

SPECTRA provides an end-to-end, golden-chip-free side-channel Hardware Trojan (HT) detection framework extending Chunhua He et al. (*IEEE Internet of Things Journal*, Vol. 11, No. 8, pp. 13927-13937, Apr. 2024) across four verified contributions:

1. **Adaptive Harmonic Band Energy (AHBE):** Replaces fixed integer FFT bin rounding with symmetric `+/- 500 kHz` (`+/- 3.2%`) top-5 RMS band integration to eliminate clock-drift and thermal spectral leakage.
2. **Scale-Normalized Entropy Fusion:** Normalizes 129-D Euclidean distance (`ED`) and 10-D Mahalanobis distance (`MD`) by unsupervised training scale before applying bounded `[0.20, 0.80]` inverse-variance weights audited by Shannon entropy.
3. **Multi-Threat Trust-HUB Generalization:** Validates unsupervised clustering and detection margins across synchronous counter (`AES-T100`), combinational comparator (`AES-T400`), and sequential time-bomb (`AES-T800`) payloads under `6%` PVT variation.
4. **Open FIPS-197 Vivado OOC Co-Simulation:** Grounds time-domain switching telemetry in synthesizable IEEE 1364-2001 AES-128 RTL compiled with Vivado 2020.1 Out-of-Context (OOC) synthesis and `(* DONT_TOUCH = "true" *)` retention guards.

## Verified Results Summary

Metrics below are taken directly from [`reports/`](reports/README.md) after full Vivado 2020.1 and Python pipeline execution:

| Evaluation Domain | Verified Configuration / Dataset | Measured Outcome |
| :--- | :--- | :--- |
| Artix-7 OOC Synthesis (`xc7a35tcsg324-1`) | Golden vs. Trojan (`aes_128` / `aes_128_trojan`) | `1,173 -> 1,178` LUTs (`+5` / `+0.43%`), `394 -> 398` FFs (`+4` / `+1.02%`), `0` Bonded IOBs |
| Power & Timing Closure | `100.0 ns` constraint (`10 MHz` nominal) | `5.0 mW` dyn / `68.0 mW` stat / `73.0 mW` total, `95.267 ns` WNS (`4.733 ns` delay, `211.28 MHz` Fmax) |
| Nominal Blind Validation | `24` unseen dies (`12` G / `12` T, `6%` PVT) | `100.0%` Acc, `0.0%` FPR, `a1 = 0.4566`, `a2 = 0.5434`, `H(p) = 0.9946 bits`, margin `4.18 x 10^3` (`70x` over base `59.3x`) |
| Clock Drift & AWGN Sweep | `0.0%-3.0%` drift; `30-5 dB` SNR (`+0.5%` drift) | SPECTRA holds `100.0%` Acc / `0.0%` FPR throughout; Base He et al. drops from `100.0%` (`0.0%` drift) to `0.0%-58.33%` |
| Trust-HUB Generalization | `48` train / `24` val per class (`6%` PVT) | `100.0%` Acc / `0.0%` FPR (`sea_verified: true`), margins `4.51e3` (`AES-T100`), `8.51e3` (`AES-T400`), `1.12e4` (`AES-T800`) |

## Repository Map

| Directory / File | Scope & Documentation |
| :--- | :--- |
| [`src/`](src/README.md) | IEEE 1364-2001 Verilog AES RTL, `DONT_TOUCH` Trojan core, and `tb_sidechannel.v` co-simulation spec |
| [`scripts/`](scripts/README.md) | Python DSP/ML pipeline (`01`-`07`), shared signal core, and Vivado TCL runbook (active vs. deprecated) |
| [`reports/`](reports/README.md) | JSON model outputs, CSV switching telemetry, Vivado `.txt` reports, and exact field schemas |
| [`references/implementation/`](references/implementation/README.md) | Isolated replication of He et al. (*IEEE IoT-J*, Apr. 2024) with `proof/` visual parity artifacts |
| [`screenshots/`](screenshots/) | High-resolution verification figures (`time_domain_traces.png` through `benchmark_comparison.png`) |
| [`documentation/`](documentation/) | LaTeX source (`spectra_manual.tex`) and compiled manual (`spectra_manual.pdf`) |

## Quick Start

Prerequisites: Python `3.10+` with `numpy`, `scipy`, and `matplotlib` (plus Xilinx Vivado `2020.1+` in `PATH` to regenerate `.csv` and `.txt` hardware telemetry; pre-generated hardware reports in `reports/` allow standalone Python reproduction).

```powershell
# 1. Regenerate hardware CSV traces and Artix-7 OOC synthesis reports (requires Vivado)
vivado -mode batch -source run_vivado_all.tcl

# 2. Run both Base Paper (01-04) and SPECTRA Novelty (01-07) verification pipelines
python run_complete_co_simulation.py
```

For individual script contracts, GUI flow (`Run_Spectra.tcl` / `Run_Base.tcl`), and sequential step commands, see [`scripts/README.md`](scripts/README.md).

## Contributors & Reference

- **Student Developers:** Chandan Sai Pavan Padala, M Madhumitha, M V Sri Harsha
- **Faculty Guide:** Dr. Paramasivam C.
- **Collaborator:** Dr. Ganapathi Hegde
- **Primary Reference:** Chunhua He, Ke Chen, and Peng Liu, "A Side-Channel Hardware Trojan Detection Method Based on Fuzzy C-Means Clustering and Fusion Distance Algorithms," *IEEE Internet of Things Journal*, Vol. 11, No. 8, pp. 13927-13937, Apr. 2024.
- **License:** See [`LICENSE`](LICENSE).
