Tasting Memory UX/UI v17

Camera scene update:
- Replaced the previous bottle-only virtual camera preview with a realistic studio photograph of a hand holding a wine bottle.
- No physical camera permission is requested; this remains a virtual camera scene.
- Added a single label-detection frame and animated scan line over the actual bottle label.
- Removed the old synthetic 3D bottle, duplicate frame brackets, extra HUD overlays and preview thumbnail from the camera scene.
- Existing flash/zoom controls, shutter interaction, randomized 20-item label recognition simulation, analysis, records, favorites and QR flows remain.

Bottle image backgrounds:
- Existing transparent PNG assets and the shared PNG conversion/fallback behavior are preserved.

Run: python3 -m http.server 8000 then open http://localhost:8000
