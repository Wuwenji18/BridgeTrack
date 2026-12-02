<div align="center">

# BridgeTrack: Sonar-Guided Underwater Visual Tracking across Optical Blackouts

[![Project Page](https://img.shields.io/badge/Project-Page-0e7490?style=flat-square&logo=githubpages&logoColor=white)](https://wuwenji18.github.io/BridgeTrack/)
[![Venue](https://img.shields.io/badge/Target-Knowledge--Based%20Systems-1e40af?style=flat-square)](https://www.sciencedirect.com/journal/knowledge-based-systems)
[![Framework](https://img.shields.io/badge/PyTorch-Frozen%20ViT--B-ee4c2c?style=flat-square&logo=pytorch&logoColor=white)](#framework-overview)
[![License](https://img.shields.io/badge/License-MIT-16a34a?style=flat-square)](LICENSE)

**Zhuo Wang**<sup>1</sup>, **Wenji Wu**<sup>1</sup>, **Zhongben Zhu**<sup>1</sup>, **Xiaokai Mu**<sup>1,2,*</sup>

<sup>1</sup> College of Shipbuilding Engineering, Harbin Engineering University, Harbin 150000, China<br>
<sup>2</sup> Yangtze Delta Region Advanced Research Institute of Harbin Engineering University, Nantong 226000, China<br>
<sup>*</sup> Corresponding author: `muxiaokai@hrbeu.edu.cn`

</div>

---

## News & Release Status

- **[2026-12]** Synchronized the project page and benchmark tables with the complete 25-method unified evaluation on RGBS50 (53-event / 30-event cohorts), RTX 3090 efficiency benchmarks, and RGBT234 / NOT-156 cross-modal qualitative results.
- **[Release Plan]** Full training/evaluation code, frozen-backbone checkpoints, and event cohort indices will be released in this repository upon paper acceptance.

---

## Highlights

- **Causal Blackout Recovery via Unaligned Sonar:** Recovers underwater RGB tracking across 40-, 80-, and 160-frame optical blackouts without pixel-level camera--sonar registration.
- **No Continuous-Tracking Degradation:** Preserves the steady-state visual accuracy of frozen DropTrack (**47.84% AUC**, top **49.29% PR**), while reversing the **15.05--31.32 pp AUC negative transfer** suffered by pixel-aligned multimodal adapters.
- **Sweeps All Post-Blackout Recovery Horizons:** Reaches **79.25% R1** (**+28.31 pp** over DropTrack, **+15.10 pp** over runner-up KeepTrack), **81.51% SR₅**, **84.53% SR₁₀**, **86.97% SR₅₁**, and **89.27% SR₂₀₀** on RGBS50.
- **Real-Time & Parameter-Efficient:** Only **16.76M trainable parameters**; runs at **15.3 FPS** with RGB+sonar (exceeding the 10 FPS RGBS50 sensor rate) and accelerates to **31.3 FPS (2.04×)** during optical blackouts via RGB bypass.
- **Cross-Modal Generality:** Factorized state locking (OCFS) transfers cleanly to RGB--thermal interruption recovery (**RGBT234**) and zero-shot nocturnal tracking (**NOT-156**).

---

## Problem Motivation

Unlike co-registered RGB--thermal cameras, perspective optical cameras and polar-sector forward-looking sonars obey fundamentally different viewing geometries. Across an underwater optical blackout, three challenges couple tightly:

1. **Mismatched Sensor Projections & Acoustic Clutter:** Standard cross-modal attention forces every RGB token to attend to sonar tokens, pulling background echoes into unmatched optical regions.
2. **Asymmetric Observability During Blackouts:** Sonar tracks target motion across missing RGB frames but reveals zero optical appearance; updating a shared state with sonar erodes stored visual cues.
3. **Post-Return Appearance Shifts & Distractors:** Targets reappear under new poses or lighting amid underwater distractors, so purely visual retrieval misses earlier views and unverified writes contaminate memory.

<p align="center">
  <img src="docs/assets/hcpc_principle.png" alt="HCPC Partial Correspondence Principle" width="76%">
</p>

---

## Framework Overview

BridgeTrack augments frozen DropTrack ViT-B optical and sonar branches through a **zero-initialized residual pathway** ($X_t^{\mathrm{aug}} = X_t^r + \Pi_{\mathrm{up}}(H_t^C - H_t^{\mathrm{raw}})$) and executes a strictly causal **predict--localize--correct** loop coordinating three lightweight 256-D modules:

<p align="center">
  <img src="docs/assets/fig01_overview.png" alt="BridgeTrack Architecture Overview" width="100%">
</p>

1. **History-Conditioned Partial Correspondence (HCPC):** Combines 7-point radial--azimuthal polar sonar encoding, a history-adapted low-rank matching operator ($r=8$) conditioned on reliable past RGB--sonar pairs, and a learnable null option $k_{\varnothing}$ so unmatched optical regions reject acoustic clutter.
2. **Observation-Constrained Factorized State (OCFS):** Separates target state into 128-D identity, motion, RGB-private, and sonar-private components $(z_t^{\mathrm{id}}, d_t, z_t^r, z_t^s)$. Sonar refines motion and $32\times32$ spatial priors across blackouts while the RGB-private appearance state stays structurally locked ($(z_t^r)^- = (z_{t-1}^r)^+$).
3. **Relation-Conditioned Appearance Memory (RCAM):** Retrieves historical RGB views from the trusted bank ($\mathcal{M}_{<t}^{\mathrm{tr}}$) using joint identity and cross-modal relation keys, refines 3 prior-seeded object queries across a 2-layer decoder in one backbone pass, and enforces deferred tentative-to-trusted confirmation to prevent distractor drift.

<details>
<summary><b>Click to expand detailed architectures of HCPC, OCFS, and RCAM</b></summary>

#### ① HCPC — History-Conditioned Partial Correspondence
<p align="center">
  <img src="docs/assets/fig02_hcpc.png" alt="HCPC Architecture" width="96%">
</p>

#### ② OCFS — Observation-Constrained Factorized State
<p align="center">
  <img src="docs/assets/fig03_ocfs.png" alt="OCFS Architecture" width="76%">
</p>

#### ③ RCAM — Relation-Conditioned Appearance Memory
<p align="center">
  <img src="docs/assets/fig04_rcam.png" alt="RCAM Architecture" width="78%">
</p>

</details>

---

## Main Quantitative Results

### 1. Overall Continuous Tracking & Interruption Recovery on RGBS50 (Table 3)

All 25 methods are evaluated under strictly causal FP32 inference with frozen weights. Continuous tracking (AUC, PR, NPR) spans all 11 held-out test sequences; post-blackout recovery spans the unified **53-event cohort** for R1--SR₅₁ (53 / 265 / 530 / 2,563 valid frames) and **30 long-horizon events** for SR₂₀₀ (4,093 valid frames). `†` marks the seven native multimodal trackers adapted to sonar, evaluated on 10/11 continuous sequences (excluding *octahedron6*) and 28/30 SR₂₀₀ events (3,905/4,093 valid frames) due to a missing sonar frame in the original RGBS50 release. **Bold** and <u>underlined</u> denote the best and second-best scores per column.

| Method | AUC | PR | NPR | R1 | SR₅ | SR₁₀ | SR₅₁ | SR₂₀₀ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SDSTrack-Adapted† | 16.85 | 15.21 | 18.17 | 15.09 | 15.09 | 15.09 | 15.84 | 15.19† |
| TBSI-Adapted† | 20.38 | 17.78 | 24.05 | 32.08 | 31.70 | 31.51 | 32.70 | 28.27† |
| BAT-Adapted† | 22.02 | 18.75 | 30.59 | 28.30 | 26.04 | 25.09 | 29.89 | 28.35† |
| SMSTracker-Adapted† | 26.23 | 26.72 | 31.35 | 35.85 | 34.34 | 34.72 | 41.12 | 31.47† |
| ViPT-Adapted† | 30.03 | 26.99 | 35.56 | 33.96 | 34.72 | 37.17 | 44.60 | 53.98† |
| XTrack-Adapted† | 31.44 | 32.09 | 37.17 | 41.51 | 37.74 | 37.92 | 44.21 | 52.96† |
| UnTrack-Adapted† | 33.12 | 32.65 | 39.05 | 39.62 | 40.38 | 44.15 | 51.89 | 62.23† |
| DiMP50 | 31.28 | 22.41 | 32.02 | 24.53 | 27.92 | 29.25 | 30.59 | 37.82 |
| MambaLCT | 36.43 | 35.47 | 42.05 | 49.06 | 56.98 | 59.43 | 71.67 | 81.29 |
| LiteTrack | 37.75 | 35.86 | 44.41 | 43.40 | 50.19 | 55.47 | 64.53 | 64.28 |
| HiT | 42.08 | 41.82 | 50.57 | 43.40 | 59.62 | 68.11 | 75.07 | 80.38 |
| ToMP | 43.14 | 48.89 | <u>53.73</u> | 56.60 | 67.92 | 74.91 | 81.39 | <u>86.73</u> |
| SeqTrack | 43.37 | 44.69 | 49.64 | 43.40 | 52.45 | 59.06 | 73.55 | 76.84 |
| SUTrack | 43.38 | 44.76 | 49.89 | 49.06 | 66.04 | 69.81 | 73.39 | 84.12 |
| UETrack | 44.08 | 44.54 | 50.45 | 41.51 | 64.91 | 71.70 | 77.96 | 85.51 |
| KeepTrack | 44.61 | 42.27 | 53.67 | <u>64.15</u> | 69.06 | 73.21 | 78.31 | 83.80 |
| MCITrack | 44.65 | 43.89 | 48.62 | 50.94 | 66.04 | 71.51 | 77.33 | 80.97 |
| MixFormerV2 | 45.34 | 46.39 | 50.13 | 45.28 | 62.26 | 69.25 | 77.88 | 79.11 |
| OSTrack | 45.84 | 48.19 | 51.86 | 52.83 | 65.28 | 72.08 | 79.52 | 85.00 |
| ARTrackV2 | 46.41 | 47.27 | 50.95 | 52.83 | 68.30 | 72.45 | 80.45 | 83.95 |
| ROMTrack | 46.67 | 49.04 | 52.49 | 47.17 | 61.13 | 68.68 | 77.64 | 84.95 |
| AQATrack | 47.51 | 48.55 | 53.49 | 47.17 | 66.42 | 73.40 | 79.98 | 83.95 |
| HIPTrack | 47.62 | 48.64 | **53.79** | 58.49 | <u>72.45</u> | <u>78.30</u> | <u>86.66</u> | 86.66 |
| DropTrack | **48.17** | <u>49.14</u> | 53.16 | 50.94 | 69.81 | 75.09 | 81.23 | 85.00 |
| **BridgeTrack (Ours)** | <u>47.84</u> | **49.29** | 52.57 | **79.25** | **81.51** | **84.53** | **86.97** | **89.27** |

<p align="center">
  <img src="docs/assets/main_comparison_radar.png" alt="Multi-Metric Radar Profile on RGBS50" width="54%">
</p>

---

### 2. Recovery Speed & Blackout-Length Sensitivity (Tables 4–5)

<p align="center">
  <img src="docs/assets/recovery_curves_51.png" alt="51-Frame Recovery Curves" width="96%">
  <br>
  <img src="docs/assets/recovery_curves_200.png" alt="200-Frame Recovery Curves" width="96%">
</p>

<details>
<summary><b>Table 4: Fixed 53-event, 51-frame cohort stratified by Gap 40 / 80 / 160 (%)</b></summary>

<br>

| Method | G40 R1 | G40 SR₅₁ | G40 St@10 | G80 R1 | G80 SR₅₁ | G80 St@10 | G160 R1 | G160 SR₅₁ | G160 St@10 | All R1 | All SR₅₁ | All St@10 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| DiMP50 | 22.22 | 22.60 | 22.22 | 22.73 | 36.84 | 36.36 | 50.00 | 50.00 | 50.00 | 24.53 | 30.59 | 30.19 |
| ODTrack | 33.33 | 38.81 | 37.04 | 27.27 | 43.73 | 31.82 | <u>75.00</u> | 74.51 | <u>75.00</u> | 33.96 | 43.66 | 37.74 |
| SeqTrack | 48.15 | 71.61 | 74.07 | 31.82 | 72.73 | 50.00 | <u>75.00</u> | 90.20 | <u>75.00</u> | 43.40 | 73.55 | 64.15 |
| KeepTrack | <u>74.07</u> | 78.61 | <u>85.19</u> | 50.00 | 74.64 | 68.18 | <u>75.00</u> | 95.10 | <u>75.00</u> | <u>64.15</u> | 78.31 | 77.36 |
| OSTrack | 62.96 | 78.92 | 81.48 | 36.36 | 76.56 | 72.73 | <u>75.00</u> | 98.53 | **100.00** | 52.83 | 79.52 | 79.25 |
| AQATrack | 51.85 | 77.93 | 81.48 | 36.36 | 78.85 | <u>81.82</u> | <u>75.00</u> | <u>99.02</u> | **100.00** | 47.17 | 79.98 | 83.02 |
| DropTrack | 55.56 | 77.70 | 81.48 | 40.91 | 82.20 | <u>81.82</u> | <u>75.00</u> | <u>99.02</u> | **100.00** | 50.94 | 81.23 | 83.02 |
| ToMP | 55.56 | 79.60 | 81.48 | <u>54.55</u> | 81.91 | **86.36** | <u>75.00</u> | 90.20 | <u>75.00</u> | 56.60 | 81.39 | 83.02 |
| HIPTrack | 62.96 | <u>81.96</u> | <u>85.19</u> | 50.00 | **90.14** | **86.36** | <u>75.00</u> | <u>99.02</u> | **100.00** | 58.49 | <u>86.66</u> | <u>86.79</u> |
| **BridgeTrack (Ours)** | **77.78** | **83.41** | **92.59** | **77.27** | <u>89.00</u> | **86.36** | **100.00** | **99.51** | **100.00** | **79.25** | **86.97** | **90.57** |

</details>

<details>
<summary><b>Table 5: Fixed 30-event, 200-frame cohort stratified by Gap 40 / 80 / 160 (%)</b></summary>

<br>

| Method | G40 R1 | G40 SR₂₀₀ | G40 St@10 | G80 R1 | G80 SR₂₀₀ | G80 St@10 | G160 R1 | G160 SR₂₀₀ | G160 St@10 | All R1 | All SR₂₀₀ | All St@10 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| DiMP50 | 26.67 | 31.24 | 26.67 | 23.08 | 43.29 | 46.15 | <u>50.00</u> | 57.07 | <u>50.00</u> | 26.67 | 37.82 | 36.67 |
| ODTrack | 26.67 | 37.96 | 33.33 | 15.38 | 40.81 | 23.08 | <u>50.00</u> | 56.57 | <u>50.00</u> | 23.33 | 40.12 | 30.00 |
| SeqTrack | 53.33 | 78.98 | 66.67 | 15.38 | 73.27 | 46.15 | <u>50.00</u> | 86.87 | <u>50.00</u> | 36.67 | 76.84 | 56.67 |
| KeepTrack | 66.67 | 83.11 | <u>86.67</u> | <u>53.85</u> | 83.66 | 69.23 | <u>50.00</u> | 92.42 | <u>50.00</u> | <u>60.00</u> | 83.80 | 76.67 |
| AQATrack | 53.33 | 85.89 | 80.00 | 30.77 | 80.18 | 76.92 | <u>50.00</u> | **97.98** | **100.00** | 43.33 | 83.95 | 80.00 |
| OSTrack | 60.00 | 86.71 | 80.00 | 30.77 | 81.94 | 76.92 | <u>50.00</u> | 94.95 | **100.00** | 46.67 | 85.00 | 80.00 |
| DropTrack | 60.00 | 85.17 | 80.00 | 38.46 | 83.38 | <u>84.62</u> | <u>50.00</u> | **97.98** | **100.00** | 50.00 | 85.00 | <u>83.33</u> |
| HIPTrack | <u>73.33</u> | 87.14 | 80.00 | 46.15 | <u>84.93</u> | <u>84.62</u> | <u>50.00</u> | <u>97.47</u> | **100.00** | <u>60.00</u> | 86.66 | <u>83.33</u> |
| ToMP | 60.00 | **89.59** | 80.00 | <u>53.85</u> | 83.32 | **92.31** | <u>50.00</u> | 87.88 | <u>50.00</u> | 56.67 | <u>86.73</u> | <u>83.33</u> |
| **BridgeTrack (Ours)** | **93.33** | <u>87.33</u> | **100.00** | **69.23** | **90.56** | **92.31** | **100.00** | **97.98** | **100.00** | **83.33** | **89.27** | **96.67** |

</details>

<p align="center">
  <img src="docs/assets/recovery_curves_by_gap_200.png" alt="200-Frame Recovery Curves by Gap Length" width="96%">
</p>

---

### 3. Component Ablation, State Dynamics & Runtime Efficiency (Table 6)

All eight variants share the identical frozen backbones, two-stage training schedule, evaluation splits, and post-gap search policy (which alone lifts DropTrack R1 from 50.94% to 59.38%).

| Variant | HCPC (A) | OCFS (B) | RCAM (C) | R1 | SR₅ | SR₁₀ | SR₅₁ | SR₂₀₀ |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| Baseline |  |  |  | 59.38 | 75.83 | 79.25 | 81.35 | 82.97 |
| +A | ✓ |  |  | 69.71 | 78.44 | 81.47 | 83.32 | 84.86 |
| +B |  | ✓ |  | 66.33 | 78.22 | 81.63 | 83.60 | 85.36 |
| +C |  |  | ✓ | 64.35 | 77.53 | 81.05 | 83.88 | 85.99 |
| +A+B | ✓ | ✓ |  | <u>75.67</u> | <u>80.26</u> | <u>83.26</u> | 85.28 | 87.25 |
| +A+C | ✓ |  | ✓ | 74.88 | 80.03 | 83.05 | 85.62 | 87.70 |
| +B+C |  | ✓ | ✓ | 71.70 | 79.69 | 83.00 | <u>85.73</u> | <u>88.01</u> |
| Full model (BridgeTrack) | ✓ | ✓ | ✓ | **79.25** | **81.51** | **84.53** | **86.97** | **89.27** |

<table>
  <tr>
    <td align="center" width="46%">
      <img src="docs/assets/ocfs_state.png" alt="OCFS State Evolution" width="100%"><br>
      <sub><b>OCFS State Evolution (80-frame blackout in <i>octahedron6</i>):</b> Motion and sonar states evolve continuously while RGB-private appearance stays strictly locked at L₂ = 0.0.</sub>
    </td>
    <td align="center" width="54%">
      <img src="docs/assets/efficiency_scatter.png" alt="Efficiency and Trainable Parameters" width="100%"><br>
      <sub><b>Speed vs. First-Return Recovery (RTX 3090, FP32):</b> 15.3 FPS RGB+sonar (&gt; 10 FPS sensor rate), 31.3 FPS (2.04×) blackout bypass, 16.76M trainable params.</sub>
    </td>
  </tr>
</table>

---

### 4. Qualitative Results on RGBS50

<p align="center">
  <img src="docs/assets/tracking_comparison.jpg" alt="Qualitative Recovery Comparison on RGBS50" width="98%">
  <br>
  <sub><b>Qualitative post-return trajectories (T01–T08):</b> Visual distractors, turbid low-contrast scenes, large post-gap displacement, and boundary re-entry.</sub>
</p>

<p align="center">
  <img src="docs/assets/center_response.jpg" alt="CENTER Localization Response Maps" width="98%">
  <br>
  <sub><b>CENTER localization response maps:</b> BridgeTrack suppresses distractor activations and forms sharp unimodal target peaks directly in feature space.</sub>
</p>

---

### 5. Cross-Modal Generalization to RGB--Thermal Tracking (Table 8)

Attaching OCFS alone (`+OCFS`, without HCPC or RCAM) to a controlled dual-modal DropTrack baseline improves both RGBT234 interruption recovery (73 held-out events) and zero-shot nocturnal tracking on the official 50-sequence night split of common-aperture NOT-156:

| Model | RGBT234 Stable@5 | RGBT234 Stable@10 | NOT-156 AUC | NOT-156 PR |
| :--- | ---: | ---: | ---: | ---: |
| Dual-modal baseline | 50.68 | 54.79 | 53.44 | 67.11 |
| +OCFS | 50.68 | **56.16** | **54.12** | **67.99** |

<p align="center">
  <img src="docs/assets/rgbt_not156_qualitative.jpg" alt="RGBT234 and NOT-156 Qualitative Comparison" width="98%">
  <br>
  <sub><b>Cross-modal generalization:</b> (a) Held-out RGBT234 interruption recovery (R1–R4); (b) Zero-shot nocturnal tracking on NOT-156 (N1–N4) under headlight glare and severe underexposure.</sub>
</p>

---

## Benchmarks & Datasets

All experiments use publicly available benchmarks under sequence-disjoint splits:
- **RGBS50** (Underwater RGB--Sonar): [SCANet (IEEE TCSVT 2025)](https://doi.org/10.1109/TCSVT.2024.3497214)
- **RGBT234** (RGB--Thermal): [Li et al. (Pattern Recognition 2019)](https://doi.org/10.1016/j.patcog.2019.106977)
- **NOT-156** (Common-Aperture Night RGB--Thermal): [Sun et al. (IEEE TGRS 2025)](https://doi.org/10.1109/TGRS.2025.3553695)

---

## Citation

<<<<<<< HEAD
If you find BridgeTrack useful in your research, please consider citing:

```bibtex
@article{wang2026bridgetrack,
  title   = {BridgeTrack: Sonar-Guided Underwater Visual Tracking across Optical Blackouts},
  author  = {Wang, Zhuo and Wu, Wenji and Zhu, Zhongben and Mu, Xiaokai},
  journal = {Knowledge-Based Systems},
  year    = {2026},
  note    = {Preprint}
}
```
=======
<div align="center">
  <img src="assets/tracking_vis.png" width="96%" alt="Qualitative Tracking Comparisons">
  <br>
  <sub><b>Figure 8.</b> Qualitative recovery trajectories across eight challenging underwater segments (T01–T08) spanning visually similar distractors (T01), turbid low-contrast water (T03, T05), large cross-gap displacement (T02, T06), and partial boundary entry (T04, T07, T08).</sub>
  <br><br>
  <img src="assets/center_response.png" width="96%" alt="CENTER Localization Response Maps">
  <br>
  <sub><b>Figure 9.</b> Raw CENTER localization response maps comparing DropTrack and BridgeTrack (Ours) on four recovery frames, demonstrating sharpened unimodal target activation and distractor suppression directly at the feature representation level.</sub>
</div>
>>>>>>> 123ddd812cc51fb2cccbef9e8352ffe8f2ce2499

---

## Acknowledgments

This work was supported by the **National Natural Science Foundation of China under Grant U26A20773**.

## License

This project is released under the [MIT License](LICENSE).
