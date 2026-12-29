# UNSUP_DomainAdapt_PixelDA

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | supervised (source) + unsupervised (target) |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 -> Crop36-C |
| Verdict | **pass** - converged, above the reference |
| Metric | target test accuracy (Crop36-C) = **0.139** (reference: chance / trivial baseline = 0.0267) |
| Training loss, first 10 % → last 10 % | 3.33858 → 0.52377 |
| Compute | 0.011 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

PixelDA (Bousmalis et al. 2017): generator (residual conv, noise 10 channels) maps source crops to the target style, discriminator target-vs-generated, task classifier on generated (+ source) crops; content-similarity L2 0.1; GAN weight 0.1; source 26716 / target 26716 crops; reference = source-only; 3000 steps; logged loss = classification loss; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b11.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b11.py --model pixelda
python - <<'EOF'
import json; print(json.load(open("runs/uab_pixelda/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
