# UltraClean

**Synthetic-to-Real Weakly Supervised Dataset for Annotation Detection and Removal in Ultrasound Images**

> ⚠️ **Status:** Dataset release pending. This README is a placeholder scaffold — sections marked `[TBD]` need real values before publishing the repo or citing it in the paper.

---

## Overview

UltraClean is a dataset developed to support **[TBD: one-sentence description of the task — e.g., "detection and removal of manually annotated markers (calipers, measurement lines, text overlays) from clinical ultrasound images using a synthetic-to-real weakly supervised learning pipeline."]**

This dataset accompanies the paper:

> [TBD: Full citation — Authors, "Synthetic-to-Real Weakly Supervised Learning for Robust Annotation Detection and Removal in Ultrasound Images," *Venue*, Year. DOI: [TBD]]

---

## Motivation

Clinical ultrasound images are frequently annotated by sonographers with calipers, arrows, text labels, and measurement markers during acquisition. These annotations:
- Introduce artifacts that can bias downstream deep learning models (segmentation, classification, detection)
- Are costly to manually mask at scale for supervised training
- Vary widely in style, placement, and modality across clinical sites and manufacturers

UltraClean addresses this by providing **[TBD: synthetic annotated pairs / real annotated images with weak labels / both]**, enabling models to learn annotation detection and removal without requiring exhaustive manual pixel-level ground truth.

---

## Dataset Composition

| Subset | Source | # Images | Annotation Type | Ground Truth |
|---|---|---|---|---|
| Synthetic | [TBD] | [TBD] | Synthetically overlaid markers | Pixel-accurate masks (auto-generated) |
| Real (weakly labeled) | [TBD] | [TBD] | Naturally occurring clinical annotations | Weak/image-level labels |
| Real (test/eval) | [TBD] | [TBD] | Naturally occurring clinical annotations | [TBD: manually verified masks? none?] |

- **Modality/anatomy:** [TBD — e.g., breast, thyroid, general abdominal]
- **Acquisition sources:** [TBD — device manufacturers, clinical sites, or public datasets used as base images]
- **Total size:** [TBD]
- **Train/val/test split:** [TBD]

---

## Data Format

```
UltraClean/
├── synthetic/
│   ├── images/
│   └── masks/
├── real_weak/
│   └── images/
├── real_eval/
│   ├── images/
│   └── masks/          # if available
└── metadata.csv
```

- Image format: [TBD — PNG/JPEG/DICOM]
- Mask format: [TBD — binary PNG, RLE, COCO-style JSON]
- `metadata.csv` columns: [TBD — image_id, source, split, annotation_type, ...]

---

## Download

**Not yet released.** This repository currently hosts code and documentation only.

Planned release: [TBD — date, or "upon paper acceptance"]
Access method: [TBD — direct download, request form, DUA required for clinical subset]

---

## License

[TBD — e.g., CC BY-NC 4.0 for synthetic subset; real clinical images may require a separate data use agreement depending on source institution consent terms. Confirm before publishing.]

---

## Citation

If you use this dataset, please cite:

```bibtex
@article{TBD_ultraclean,
  title   = {Synthetic-to-Real Weakly Supervised Learning for Robust Annotation Detection and Removal in Ultrasound Images},
  author  = {TBD},
  journal = {TBD},
  year    = {TBD},
  doi     = {TBD}
}
```

---

## Contact

[TBD — maintainer name/email, e.g., Yohana [surname], Mbeya University of Science and Technology]

---

## Acknowledgments

[TBD — supervisor, funding, source datasets whose images were used to build the synthetic subset]
