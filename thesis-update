# Project Progress — Markerless Gait Analysis for CP (ScAIt, WP1.2)

> Living doc. Edit sections in place — no timeline, no changelog.

**Deadline:** Sep 15 — full pipeline + presentation. **Supervisors:** Diego, Shreyasvi (Shrey). Senior: Riener.

**Central question:** do general-purpose HMR models, trained on normal gait, hold up on pathological (CP) gait — and where specifically do they fail?

---

## Dataset

- 20 CP subjects, ~174k frames (per-camera), ~57k GT frames (camera-independent mesh)
- Cameras 16/28/64/76. Conditions c1/c2 (orthosis mapping **unconfirmed**). Activities a1-a5.
- GT = SMPL-X mesh from Volumetric Capture Lab - **not marker-based**. IK validation GT = same mesh run through the identical virtual-marker/OpenSim pipeline as predictions.
- No frame trimming (coverage >90% at 0% trim, confirmed).

## WP1 - Benchmarking (7 HMR models)

- Result: SAM3D-Body wins full-body, WHAM wins lower-body -> motivates WP2 (lower-body is what matters for gait).
- SAM3D-Body chosen for fine-tuning: best overall + permissive license (MHR body model, no SMPL restrictions).
- TokenHMR had a silent GT-misalignment bug (excluded frames not accounted for in indexing) - fixed, contaminated checkpoints purged, re-run in progress (~20h).
- 5 new subjects: all models complete. TRAM had a separate bug (`seg_box` unassigned in `tools.py`) causing 164 lost frames on gait_950/cam076, unresolved but accepted as a known gap. 754 empty-detection frames across models confirmed deterministic/legitimate (subject not yet in frame).

**Status: functionally complete.**

## WP2 - Fine-tuning SAM3D-Body (LoRA)

**Current config:** LoRA r=32 on decoder attn/MLP + last 6 DINOv3 blocks + `pose_dirs_predictor[2]`, full fine-tune of `head_pose.proj` (~11M params). 13 train subjects, camera 16, 20% sampling. VAL: gait_753/809/967/766. TEST: gait_354/700.

**Result:** 183.75->152.98mm MPJPE (-16.8%), -28.8% lower-body - best at epoch 0 (early overfitting, unresolved).

**Key decisions:**
- Rank alone (4->32) with frozen backbone gave no lower-body gain - unlocking last 6 DINOv3 blocks is what moved the needle.
- shape_loss dominated early-stopping signal -> weight 1.0->0.3. Suspected contributing factor: gait_766/gait_700 have 10 betas (not 11), zero-padded - not yet confirmed as root cause.
- Real per-take camera calibration used directly; MoGe-2 dropped (only needed as fallback for uncalibrated data, not this dataset).
- Equal keypoint weighting (per Shrey), not 5x lower-body upweighting as originally planned.

**Known limitation to state in thesis:** VAL set used both for early stopping and final metric reporting.

**Open:**
- TEST inference launched (Aug 28, ~27h) - confirm completion and evaluate.
- Fix epoch-0 overfitting.

## WP3 - Biomechanics / IK (OpenSim)

- Gait events: Zeni algorithm on OpenSim Body Kinematics output. Cycle matching + DTW-based plotting.
- Signal alignment: frame-count prior + narrow SSE refinement (+/-0.3s), window kept under half a gait cycle to avoid periodicity aliasing.
- IK comparison: independent cycle detection per source, Holm-Bonferroni correction.

**Open:** Take2 anomaly (predicted frames > GT, cause unknown). Add significance markers to plots.

## WP4 - Orthosis comparison

**Blocked** on c1/c2 -> standard/orthosis mapping confirmation from supervisors. Metrics to compute once unblocked: ROM, peak angles, GDI/GPS, symmetry index, spatiotemporal params.

## WP5 - Kinetics/GRF

Not started.

---

## Priority order to Sep 15

1. Confirm TEST inference completed, run evaluation
2. Fix WP2 overfitting
3. Confirm c1/c2 mapping -> unblocks WP4
4. TokenHMR relaunch completion
5. Take2 anomaly
6. WP4 clinical metrics
