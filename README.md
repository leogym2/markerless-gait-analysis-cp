# Markerless 3D Gait Analysis for Cerebral Palsy

**From a single smartphone video to clinical joint angles, with a foundation model fine-tuned on pathological gait.**

MSc thesis in Data Science · research carried out at the [SCAI Lab](https://scai.ethz.ch/), ETH Zürich · Leonardo Palestra

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-LoRA%20%2F%20PEFT-EE4C2C?logo=pytorch&logoColor=white)
![OpenSim](https://img.shields.io/badge/OpenSim-4.5-1F4E79)
![SLURM](https://img.shields.io/badge/HPC-SLURM%20%C2%B7%20RTX%205090-555555)

<p align="center">
  <a href="assets/pipeline_demo.mp4">
    <img src="assets/pipeline_demo.gif" alt="Pipeline demo: input video, 3D reconstruction, OpenSim model and joint kinematics" width="100%">
  </a>
  <br>
  <sub>Demo on an adult volunteer (face pixelated). Click for the full 40 s video: reconstruction, gait cycles and clinical interpretation.</sub>
</p>

---

## The problem

Clinical gait analysis for children with cerebral palsy (CP) relies on marker-based motion capture: an expensive lab, trained staff and hours per session. Video-based **Human Mesh Recovery (HMR)** models could replace it with a single camera, but they are trained on healthy adults. This project asks:

1. Do state-of-the-art HMR models hold up on **pathological gait in children**, and where do they fail?
2. Can **fine-tuning** a foundation model on CP gait close the gap?
3. Are the resulting **joint angles** accurate enough to detect a clinical effect, such as the effect of an orthosis?

## Highlights

- **Benchmarked 7 state-of-the-art HMR models** (CameraHMR, TokenHMR, NLF-L, WHAM, TRAM, GENMO, SAM 3D Body) on a clinical multi-camera dataset of 20 children with CP, with paired Wilcoxon tests and Holm-Bonferroni correction.
- **Fine-tuned SAM 3D Body** (≈1.3B parameters, DINOv3 backbone) with **LoRA** into **SAM3D-CP**. Meta released no training code, so the training loop, losses, data pipeline and checkpoint selection were written from scratch.
- **Built an end-to-end biomechanics pipeline:** predicted mesh → virtual anatomical markers → subject-specific OpenSim scaling → inverse kinematics → joint angles.
- **Result:** SAM3D-CP reduces joint-angle error by **≈18 %** over the off-the-shelf model and is the most accurate of the 8 mesh models evaluated (table below).
- **Clinical application:** gait-cycle segmentation, statistical parametric mapping and a with/without-orthosis classifier built on the predicted kinematics.

## Pipeline

```mermaid
flowchart LR
    A[RGB video<br/>single camera] --> B[SAM3D-CP<br/>3D body mesh]
    B --> C[Virtual markers<br/>.trc]
    C --> D[OpenSim<br/>scaling]
    D --> E[Inverse<br/>kinematics]
    E --> F[Joint angles]
    F --> G[Gait cycles<br/>heel strike / toe-off]
    G --> H[Clinical analysis<br/>SPM · features · classifier]
```

| Stage | What happens |
|---|---|
| **3D reconstruction** | SAM3D-CP predicts a full-body mesh per frame. Outputs are moved from camera to world space with the camera extrinsics before any marker-level comparison. |
| **Virtual markers** | Anatomical landmarks are read from fixed mesh vertices and exported as marker trajectories. One source-agnostic core (vertices + sex in, markers out) with thin per-model adapters, so every model goes through identical code. |
| **OpenSim** | Full-body musculoskeletal model scaled per subject, then inverse kinematics on the marker trajectories. |
| **Evaluation** | The ground-truth mesh goes through the *same* marker/OpenSim pipeline, so the comparison isolates the error of the vision model. |
| **Clinical analysis** | Heel-strike and toe-off detection, cycle normalisation, paired SPM between conditions, feature screening (Wilcoxon + FDR) and a classifier on the angle time series. |

## Results

### Joint-angle accuracy (OpenSim, 20 subjects)

RMSE in degrees against the ground-truth kinematics, mean ± SD across participants, on OpenSim coordinates shared by all models. Lower is better.

| Model | Full body | Lower limb | Pelvis | Upper limb |
|---|---|---|---|---|
| WHAM | 12.58 ± 6.53 | 8.42 ± 1.43 | 21.90 ± 20.22 | 14.76 ± 10.49 |
| TRAM | 10.17 ± 1.96 | 9.59 ± 1.72 | 8.98 ± 4.69 | 11.21 ± 3.44 |
| CameraHMR | 13.06 ± 3.14 | 8.61 ± 1.31 | 15.11 ± 8.63 | 17.78 ± 7.95 |
| GENMO | 16.09 ± 4.75 | 8.31 ± 1.69 | 43.10 ± 24.11 | 17.32 ± 6.58 |
| NLF-L | 10.67 ± 2.83 | 9.84 ± 3.19 | 8.62 ± 4.58 | 12.27 ± 3.81 |
| TokenHMR | 11.08 ± 2.25 | 9.15 ± 1.24 | 11.59 ± 5.35 | 13.24 ± 4.64 |
| SAM 3D Body (off-the-shelf) | 9.61 ± 2.30 | 8.28 ± 1.84 | 7.87 ± 4.48 | 11.74 ± 4.01 |
| **SAM3D-CP (ours)** | **7.89 ± 1.84** | **6.77 ± 1.23** | **7.25 ± 4.76** | **9.42 ± 3.07** |

Fine-tuned predictions are always evaluated on subjects held out from training (subject-level 5-fold cross-validation).

### Key findings

- **Mesh metrics are not clinical metrics.** Model rankings on PA-MPJPE / PVE / PA-MPVPE do not match rankings on joint angles: Procrustes alignment hides exactly the global orientation errors that inverse kinematics is sensitive to. Joint angles are therefore the primary evaluation.
- **Fine-tuning pays off where it matters for gait:** the largest gains are on the lower limb, and the pelvis, the weak point of several video models, improves as well.
- **An open limitation:** ankle dorsiflexion gets slightly worse after fine-tuning. The degradation is not specific to the orthosis condition, so the shoe or orthosis alone does not explain it; the foot geometry of the ground-truth fits is the main suspect.

<p align="center">
  <img src="assets/gait_cycles.jpg" alt="Hip, knee and ankle angles with detected gait cycles, off-the-shelf vs fine-tuned" width="100%">
  <br>
  <sub>Right-leg hip, knee and ankle angles from the demo video, with heel strikes and toe-offs detected automatically. Dashed: off-the-shelf model. Solid: SAM3D-CP.</sub>
</p>

<p align="center">
  <img src="assets/clinical_interpretation.jpg" alt="From kinematics to clinical interpretation: condition comparison, feature analysis and body map" width="100%">
  <br>
  <sub>From kinematics to clinical interpretation. Panels 8 and 9 show cohort-level results on the clinical dataset. The "with orthosis" curve in panel 7 is a synthetic illustration, labelled as such in the figure.</sub>
</p>

## Method details

<details>
<summary><b>Dataset</b></summary>

- Clinical dataset of **20 children with CP**, 4 synchronised RGB cameras, 5 activities (slow and fast walking, turning, standing, picking up an object), recorded with and without orthosis.
- Ground truth: SMPL-X body fits from a volumetric capture studio, not marker-based motion capture.
- The data are medical and covered by a data-use agreement, so they are **not** part of this repository.
</details>

<details>
<summary><b>Benchmark (7 models)</b></summary>

- Metrics: PA-MPJPE, PVE and PA-MPVPE, full body and lower body, computed per frame and aggregated per recording.
- Every model has its own output convention (camera vs world space, SMPL vs SMPL-X vs MHR, 0- vs 1-based frame indices, units). Each one got a dedicated, verified adapter into a common world frame before evaluation.
- Statistics: paired Wilcoxon signed-rank tests with Holm-Bonferroni correction, effect size r = z/√n, unit of analysis = recording.
</details>

<details>
<summary><b>Fine-tuning SAM 3D Body → SAM3D-CP</b></summary>

- **Why SAM 3D Body:** strongest full-body accuracy in the benchmark, full-body output (needed for OpenSim scaling) and a commercially permissive licence, which matters for a future clinical deployment.
- **Adaptation:** LoRA adapters on the transformer decoder and the last DINOv3 backbone blocks, plus the pose-regression head, implemented with `peft`. Well under 1 % of the parameters are trained.
- **Loss:** L1 on 3D keypoints and vertices, L2 on pose parameters, all in the model's native MHR body space. Shape supervision disabled to avoid memorising subject anthropometry.
- **Model selection:** strategies (full LoRA, decoder-only, head-only, learning rates) screened with stratified cross-validation; the checkpoint is chosen with an equal-weight aggregate of PA-MPJPE, PVE and PA-MPVPE, each normalised by the off-the-shelf baseline.
- **Generalisation estimate:** subject-level 5-fold cross-validation over all 20 subjects; production weights then trained on all subjects.
</details>

<details>
<summary><b>Engineering and data-integrity work</b></summary>

- Found and fixed a frame-index misalignment that silently contaminated one baseline's results.
- Found a camera-to-world bug in two models' outputs and regenerated the full downstream cascade (markers → scaling → IK).
- Detected that the male and female SMPL template files on the cluster were swapped (verified against official checksums) and quantified the impact on every result.
- Rebuilt the children's ground-truth meshes with the kid-aware body model (11 shape coefficients instead of 10), validated against recorded heights.
- All long jobs on a SLURM GPU cluster with checkpoint-based, append-only resumability.
</details>

## Tech stack

PyTorch · PEFT/LoRA · DINOv3 · SMPL / SMPL-X / MHR body models · OpenSim 4.5 · NumPy / SciPy / pandas · statistical parametric mapping · scikit-learn · OpenCV / Matplotlib · SLURM

## About this repository

This repository documents the project and its results. The training and evaluation code runs on the lab's cluster against restricted clinical data and is not published here.

## Acknowledgements

Thanks to the SCAI Lab team, in particular Shreyasvi Natraj for day-to-day supervision, and Yasmine Kroknes-Gomez for the keypoint-based route (PAFUSE-CP) shown alongside SAM3D-CP in the demo video.

**Contact:** Leonardo Palestra · [GitHub](https://github.com/leogym2)
