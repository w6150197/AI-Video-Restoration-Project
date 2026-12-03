# HCCTV Video Restoration — ML Dataset Spec (v2, approved by Annette 2026-12-02)

Source: C0009.MP4 (Transfer Bash copy, verified: 3840x2160, 29.97 fps, 510 frames, 17.017 s)
Downloaded copy: real_footage/C0009.MP4 — never overwrite the original.

## Rules
- Clean patches are cut AWAY from the real defect zone (x 1500–2050, y 500–900, full-frame coords).
- The real defect at (1770, 700) on frame 277 is HELD OUT — never trained on. It is the final real-world test.
- Patch size 512x512 (training crops 256x256 from these).

## Dust types (all soft-edged, Gaussian blur on the opacity canvas)
1. Hard black spots — notebook original: darken, opacity 0.35–0.65, blur ~5, radius 7–20 px.
2. Faint dark translucent dust — darken, opacity 0.08–0.25, blur 8–12, radius 14–45 px.
   (Matches the real smudge, which is only a few gray levels darker than its background.)
3. Light gray haze spots — ADDED at Annette's request 2026-12-02: blend toward light gray
   (gray value 170–200), alpha 0.15–0.35, blur 8–12, radius 14–45 px.
   These are lighter in colour and can be very faint.
4. Mixed patches may combine types 2 and 3.

## Per example
- 1–4 spots, random position/size/strength within the ranges above.
- Ground-truth mask = opacity canvas thresholded at >10 (of 255).
- Save: clean patch, damaged patch, mask, plus a JSON line with spot types/params.

## Split
- Train / validation / held-out synthetic test, split BY FRAME so the same
  background never appears in both train and test.

Previews: inspection/synthetic_preview.png (v1, hard spots),
inspection/synthetic_preview_v2_light.png (v2, faint + light gray).
