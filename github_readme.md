# Surviving Concurrent Sensor Faults: Training-Free Dual-Scale Weld Localization on Complex HPD Riemannian Manifolds

Official code repository for the manuscript:

> **Surviving Concurrent Sensor Faults: Training-Free Dual-Scale Weld Localization on Complex HPD Riemannian Manifolds**
>
> *Submitted to Mechanical Systems and Signal Processing (MSSP)*

## Code Availability Statement

The complete source code and reproducible scripts for the **HPD-PT** (Hermitian Positive Definite Parallel Transport) fault-tolerant structural health monitoring pipeline and the **18-DOF statistical-dynamics surrogate** will be made publicly available in this repository **upon acceptance of the manuscript**.

## Overview

Heavy modular bolted box-frame structures operating under broadband non-stationary transport random vibration face two coupled field failures that defeat conventional SHM pipelines:

1. **Concurrent Sensor Faults & Common-Mode Interference (CMI):** High-coherence multi-channel CMI fools conventional correlation-drop sensor checks while collapsing weld localization accuracy.

2. **Base-Reference Channel Degradation:** Degraded excitation measurements silently poison input-normalized transfer estimates.

This work formulates a **closed-form, training-free** geometric SHM framework on the complex HPD Riemannian manifold using only sparse healthy baselines:

* **Input-Conditioned Schur Complement & Observable Output-Only Fallback:** Removes unknown broadband base excitations in the frequency domain and automatically switches to an output-only branch when reference coherence degrades.

* **AIRM Inversion-Isometry Four-Branch Sensor Self-Check:** Isolates open circuits, broadband noise, and high-coherence CMI online with 100% precision and recall (0% independent false alarms).

* **Dynamic Intact-Channel Submanifold Marginalization:** Preserves weld localization accuracy without recalibration (restoring CMI Top-1 accuracy from 8.3% to 75.0%).

* **Affine-Invariant Parallel Transport (HPD-PT):** Retains imaginary cross-spectral phase (45%–49% of weld-induced spectral energy) and guarantees strict invariance to cross-channel gain/unit mismatches (100.0% Top-1 across $1.5\times$–$5.0\times$ scale congruence).

* **Dual-Scale Detection & Localization:** Pairs coarse broadband detection with fine multiband ranking (`0.9444` cross-baseline AUC, `97.22%` cross-day Top-1 localization accuracy, `~97 ms` per 16 s sliding window).

## Planned Repository Structure

```
HPD-PT-FaultTolerant-SHM/
├── hpd_pt/
│   ├── csd_estimation.py          # Welch complex CSD estimation & shrinkage regularization
│   ├── schur_reference_gate.py    # Reference-conditioned Schur complement & observable fallback gate
│   ├── sensor_self_check.py       # 4-branch AIRM precision-matrix self-check (open/noise/CMI)
│   ├── parallel_transport.py      # Complex HPD affine-invariant parallel transport & dual-scale scoring
│   └── wiener_virtual_sensing.py  # Fault-excluded complex Wiener auxiliary reconstruction
├── surrogate_18dof/
│   ├── model_18dof.py             # Coupling-calibrated 18-DOF box-frame statistical-dynamics surrogate
│   └── run_stress_tests.py        # Low-SNR, 50% sensor loss, reference degradation, & scale congruence
├── scripts/
│   ├── reproduce_benchmarks.py    # 11-method benchmark comparison under fixed parameters
│   └── reproduce_table9.py        # Cross-channel non-uniform scale congruence verification
└── README.md

```

## Citation

If you find this work helpful, please cite the manuscript (BibTeX will be updated with DOI and volume/page numbers upon publication):

```
@article{HPD_PT_MSSP_UnderReview,
  title   = {Surviving Concurrent Sensor Faults: Training-Free Dual-Scale Weld Localization on Complex HPD Riemannian Manifolds},
  author  = {Deng, Zihao and Shu, Xinhao and Hu, Niaoqing and Zhang, Shufeng and Zhong, Wenan and Zhang, Dongjiu and Yang, Yi},
  journal = {Mechanical Systems and Signal Processing},
  year    = {2026},
  note    = {Under Review}
}

```

## Contact

For inquiries prior to publication, please contact the corresponding author at Yi Yang (`turbineyy@163.com`).