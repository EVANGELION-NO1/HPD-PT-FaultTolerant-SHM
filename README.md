# HPD-PT-FaultTolerant-SHM
Code Availability Statement

The complete source code and reproducible scripts for the HPD-PT (Hermitian Positive Definite Parallel Transport) fault-tolerant structural health monitoring pipeline and the 18-DOF statistical-dynamics surrogate will be made publicly available in this repository upon acceptance of the manuscript.

Overview

Heavy modular bolted box-frame structures operating under broadband non-stationary transport random vibration face two coupled field failures that defeat conventional SHM pipelines:

1.Concurrent Sensor Faults & Common-Mode Interference (CMI): High-coherence multi-channel CMI fools conventional correlation-drop sensor checks while collapsing weld localization accuracy.

2.Base-Reference Channel Degradation: Degraded excitation measurements silently poison input-normalized transfer estimates.

This work formulates a closed-form, training-free geometric SHM framework on the complex HPD Riemannian manifold using only sparse healthy baselines:

•Input-Conditioned Schur Complement & Observable Output-Only Fallback: Removes unknown broadband base excitations in the frequency domain and automatically switches to an output-only branch when reference coherence degrades.

•AIRM Inversion-Isometry Four-Branch Sensor Self-Check: Isolates open circuits, broadband noise, and high-coherence CMI online with 100% precision and recall (0% independent false alarms).

•Dynamic Intact-Channel Submanifold Marginalization: Preserves weld localization accuracy without recalibration (restoring CMI Top-1 accuracy from 8.3% to 75.0%).

•Affine-Invariant Parallel Transport (HPD-PT): Retains imaginary cross-spectral phase (45%–49% of weld-induced spectral energy) and guarantees strict invariance to cross-channel gain/unit mismatches (100.0% Top-1 across 
1.5
×
1.5×–
5.0
×
5.0× scale congruence).

•Dual-Scale Detection & Localization: Pairs coarse broadband detection with fine multiband ranking (0.9444 cross-baseline AUC, 97.22% cross-day Top-1 localization accuracy, ~97 ms per 16 s sliding window).

