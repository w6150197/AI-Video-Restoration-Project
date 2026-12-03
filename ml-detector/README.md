# ML Dust Detector (new, Dec 2026)

A trained-model companion to the main HCCTV Video Restoration tool in this repo.
Built by Annette Bazan for the HCCTV internship at Houston City College, without Abacus.

## Status — read this first

**The training notebook is built and checked, but it has NOT been run yet.**
No model has been trained and no training results exist yet. When it is run in
Google Colab (T4 GPU), the results to report are: best validation Dice,
held-out test IoU, and the Step 7 real-test result (pass/fail + distance).

## What this is

The main tool and the original Colab prototype use classical computer vision
(OpenCV thresholds, local contrast, Telea inpainting, temporal patch
replacement). This folder adds the first **trained** component:

- A small **U-Net segmentation model** that learns to *detect* lens / sensor dust.
- Detection only. The fill still uses the proven classical methods
  (Telea inpainting, temporal patch replacement).
- Training data is **synthetic**: clean patches cut from real Sony A7 III
  footage, with simulated dust added, so the correct mask is known exactly.
- The real defect is **held out** as the final test — it is never trained on.

## Source footage (verified)

`C0009.MP4` from the "Transfer Bash" camera-card folder in Google Drive:
h264, 3840x2160, 29.97 fps, **510 frames, 17.017 s**. The defect is a soft
translucent dust smudge on frame 277 at centre **(1770, 700)**, radius ~15 —
see `frame277_crop_annotated.png` (red circle = notebook coordinates).
The video itself is not in this repo (120 MB); it stays in Drive.

## Dataset (Spec v2, approved 2026-12-02 — see DATASET_SPEC.md)

Three dust types, all soft-edged:
1. Hard black spots (opacity 0.35–0.65)
2. Faint dark translucent dust (opacity 0.08–0.25) — matches the real smudge
3. **Light gray haze spots** (blend toward gray 170–200, alpha 0.15–0.35) —
   dust can be lighter in colour and very faint

Patches are cut away from the real defect zone, and train/val/test are split
**by frame** so no background appears in two splits.

Previews: `synthetic_preview.png` (v1, hard spots) and
`synthetic_preview_v2_light.png` (v2, faint dark + light gray).

## The notebook

`HCCTV_Video_Restoration_ML.ipynb` — 20 cells, run in Colab on a T4 GPU:
loads and verifies the video from Drive, generates the dataset, previews it,
trains the U-Net (BCE + Dice loss, 25 epochs), scores a held-out synthetic
test, then runs the real test on frame 277 with no coordinates given
(pass = a detected region within 60 px of (1770, 700)), fills with Telea on
the predicted mask, and exports the model to ONNX.

## Next steps

1. Run the notebook in Colab and record the three results above.
2. Run the full video through detector + temporal patch fill.
3. Web page: ONNX model in the browser, HCC colours
   (#1956C0 royal blue / #EDDB0A eagle yellow), GitHub Pages + QR code —
   the same delivery route as the HCCTV Troubleshooting Assistant.
