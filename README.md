# Markerless Gait Analysis for Cerebral Palsy — HMR Benchmarking & Biomechanical Validation

Master's Thesis · ETH Zürich · SCAI Lab
**ScAIt — Scalable AI for Gait**
Leonardo Palestra

---

## Overview

This repository contains the evaluation and validation pipeline developed for WP1.2 of the ScAIt project: benchmarking state-of-the-art **Human Mesh Recovery (HMR)** models on RGB gait data from patients with **Cerebral Palsy (CP)**, and validating the resulting meshes against clinical **Inverse Kinematics (IK)** ground truth.

Seven models were evaluated against SMPL-X ground truth captured at ETH's Volumetric Capture Lab:

| Model | Type |
|---|---|
| CameraHMR | Single-frame |
| TokenHMR | Single-frame |
| WHAM | Video-based |
| TRAM | Video-based |
| GENMO | Video-based |
| NLF-L | Single-frame |
| SAM 3D Body | Video-based |

Based on benchmarking results, **TRAM** and **SAM 3D Body** were selected as finalist models for fine-tuning on the AIT-CP-GAIT dataset.

---

## Metrics

### Mesh-level metrics
- **PA-MPJPE** — Procrustes Aligned Mean Per Joint Position Error (mm)
- **PVE** — Per Vertex Error (mm)
- **PA-MPVPE** — Procrustes Aligned Mean Per Vertex Position Error (mm)

Statistical validation via Wilcoxon signed-rank tests (Holm-Bonferroni corrected), effect size r = z/√n, unit of analysis = per-take mean error.

### Clinical / biomechanical metrics
- **Joint angle error** — degrees, derived from OpenSim Inverse Kinematics, comparing predicted-model IK output against IK computed from the **GT SMPL-X mesh** (Volumetric Capture Lab), both run through the *same* virtual-marker/OpenSim pipeline. Note: the ground truth here is **not** physical marker-based MoCap — AIT-CP-GAIT's ground truth is SMPL-X mesh parameters, not raw MoCap marker trajectories.

> Proxy mesh metrics (PA-MPJPE/PVE/PA-MPVPE) were found to be only weakly correlated with clinical joint angle accuracy (Spearman ρ = 0.37, non-significant). OpenSim IK-based angle validation is therefore treated as the primary downstream clinical metric.

---

## Dataset

**AIT-CP-GAIT** — 15 CP subjects, ~174k frames, multi-camera RGB setup (cameras 16/28/64/76), two conditions (c1/c2), five activities (a1–a5), SMPL-X ground truth from ETH's Volumetric Capture Lab.

> ⚠️ The dataset is not included in this repository (medical data, ETH agreements).

---

## Biomechanical Validation Pipeline (Inverse Kinematics)

End-to-end pipeline converting predicted SMPL meshes into clinically interpretable joint angles, validated against MoCap-derived IK ground truth:

```
SMPL mesh → virtual anatomical markers (.trc) → OpenSim model scaling → Inverse Kinematics → joint angles
```

### Pipeline stages

1. **Virtual marker extraction (SMPL → .trc)**
   Uses [SMPL2AddBiomechanics](https://github.com/) (Marilyn Keller, forked/modified by Shreyasvi Natraj) with `bsm_markers.yaml`, mapping **77 anatomical landmarks** (OG3.2 marker set) to SMPL vertex indices.

2. **Source-agnostic architecture**
   A shared core (`SmplMarker.from_smpl_data()`) requires only `vertices` and `gender` as input, decoupled from the source model. Three thin, source-specific wrappers feed it:

   | Wrapper | Source | Notes |
   |---|---|---|
   | `gt_to_trc_wrapper.py` | GT SMPL-X mesh (Volumetric Capture Lab) | Reads cached `verts` from `.npz` (keys: `joints`/`verts`/`pelvis`); gender from `GAIT_GENDER` dict |
   | `sam3d_to_trc_wrapper.py` | SAM 3D Body | Groups per-frame `.npz` files by take (regex), stacks `vertices_smpl` |
   | `tram_to_trc_wrapper.py` | TRAM | Runs real SMPL forward pass from `pred_rotmat` / `pred_shape` / `pred_trans` |

   Gender lookup logic (`GAIT_GENDER`) is kept exclusively in the GT wrapper — the shared core remains fully source-agnostic.

3. **OpenSim scaling**
   Subject-specific musculoskeletal model scaling from virtual markers, run in an isolated conda environment (`opensim_scaling`, OpenSim 4.5.2) to work around shared-partition disk constraints, invoked from the main pipeline via subprocess.

4. **Inverse Kinematics**
   OpenSim IK solves joint angles from scaled model + marker trajectories.

5. **Validation**
   Estimated joint angles (from predicted meshes) are compared against joint angles obtained by running the same pipeline on the GT SMPL-X mesh (per-joint error, degrees) — the clinically relevant validation metric requested for this thesis.

### Coordinate space handling

All HMR model outputs are in **camera space** and require `camera_to_world` transformation (via ETH extrinsics, `rgb_cameras.npz`) before mesh-level or marker-level comparison:

| Model | Space | Transform needed |
|---|---|---|
| SAM 3D Body | `vertices_smpl` (camera space) | `camera_to_world` |
| GENMO | `body_params_incam` (use this, not `body_params_global`) | `camera_to_world` |
| TRAM | `pred_trans` (camera space) | `camera_to_world` |

---

## SAM 3D Body Fine-Tuning (in progress)

- **LoRA** applied to Q/K/V projections in both `self_attn` and `cross_attn` of each `TransformerDecoderLayer` (via `peft`)
- `MHRHead.proj` and learnable keypoint tokens fully fine-tuned
- Encoder frozen
- No official training code released by Meta — training loop, loss function, and dataloader written from scratch
- Licensing: SAM 3D Body is the only commercially licensed model among the seven (SAM License + proprietary MHR body format), a key constraint for future clinical/hospital deployment. MHR→SMPL conversion quality for OpenSim input is being carefully evaluated to avoid reintroducing SMPL's non-commercial license restriction.

---

## Status

- [x] Evaluation pipeline — all 7 models (PA-MPJPE / PVE / PA-MPVPE)
- [x] Statistical benchmarking (Wilcoxon signed-rank, Holm-Bonferroni)
- [x] Biomechanical validation pipeline — SMPL → .trc → OpenSim scaling → IK
- [ ] IK joint angle validation against GT SMPL-X mesh (same pipeline) (in progress)
- [ ] SAM 3D Body fine-tuning (LoRA)
- [ ] Deployment (FastAPI / ONNX)

---

## Affiliation

ETH Zürich · [SCAI Lab](https://scai.ethz.ch/)
