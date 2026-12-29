# niivue-neglect

Static page that predicts chronic spatial neglect from a normalized lesion map. All logic is in `main.js`; there is no server and no test suite.

- `npm run dev`, `npm run build` (output in `dist/`). Vite 8 needs Node 20.19+ or 22.12+.
- Pushing to `main` deploys the live demo (`.github/workflows/ghpages.yml`).

## Invariants

- Volume order is fixed: 0 = T1, 1 = `mask_noCoC`, 2 = `mask`, 3 = lesion.
- Predictions read raw `volume.img`: `scl_slope` is ignored. Opening a lesion checks its dimensions and affine against the mask; a rejected file leaves the previous lesion in place.
- Mask thresholds differ on purpose until shown otherwise: `> 0` without CoC, `> 1` with CoC. Do not unify them.
- Model weights are float64 NIfTI read by `loadFloat64()`; NiiVue's `nii2volume` narrows to float32.
- `openBtn` and `predictBtn` stay disabled while volumes load, or `loadVolumes` replaces the user's lesion with the example.
- NiiVue is pinned to a 1.0 release candidate, imported from `/webgl2`. It does not size the canvas; `public/niivue.css` does.

## Checking changes

Compare predictions in a browser (default scores: letters 0.87, bells 0.81, copy 2):

| Lesion | Scores | Volume (ml) | Chronic CoC |
|--------|--------|-------------|-------------|
| example_lesion | default | 180.4640 | 0.0413 |
| example_lesion | letters and bells empty | 180.4640 | 0.0104 |
| M2095_lesion | default | 96.7710 | 0.0787 |
| M2095_lesion | letters 0.5, bells empty | 96.7710 | 0.0535 |
| M2306_lesion | letters 0.5, bells empty | 120.6910 | -0.0105 |

## Known issues

- NaN voxels inside the mask give a NaN prediction. Treating them as zero is a scientific choice for the authors.
- Leaving only the copying score empty raises the prediction sharply (M2095: 0.0787 to 0.3367), because `acuteZ` averages the available z-scores. `neglect_predict.m` does the same; do not change it without the authors.
- 1-bit (DT_BINARY) lesions fail to load in NiiVue rc.368; fix upstream.
- Cleanup candidates: duplicate `meanOmitNaN`, duplicated RBF code, unused CSS, MATLAB files deployed from `public/`.
