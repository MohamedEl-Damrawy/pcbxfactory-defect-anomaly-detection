# PCB cross-factory defect detection

Fine-tune a YOLO11 detector on one PCB surface-defect dataset, test the same weights untouched on a second dataset, then measure how much of the gap fine-tuning closes and how little new data that takes.

Every number below comes from `notebooks/pcb_crossfactory.ipynb`, one seed (0), a YOLO11s detector at 640 px, trained on a single Tesla T4. Nothing here is re-typed from a paper.

| run | mAP@0.5 | what it is |
| --- | --- | --- |
| A | 0.853 | trained on DsPCBSD+, scored on its own val split |
| B | 0.335 | same weights, zero-shot on the PCB-IND test split |
| C | 0.772 | A fine-tuned on PCB-IND train, re-scored on PCB-IND test |
| D | 0.764 | control: COCO weights fine-tuned on PCB-IND only |

The story in one line: 0.853 in domain, 0.335 on the next dataset, 0.772 after fine-tuning, and the source weights are worth only +0.008 mAP@0.5 once you have the full target set. They are worth +0.19 when you have 5 percent of it.

## Repository layout

```
notebooks/   the notebook that produced every number (pcb_crossfactory.ipynb)
data/        the YOLO yaml configs used by the runs, and where the datasets come from
models/      best.pt for runs A, C, D and H
results/     each run's results.csv, args.yaml and key plots, plus the results JSONs
docs/report/ the presentation, the exported PDF reports and the Arabic write-up
```

Datasets and training output are not committed. `data/` holds only the yaml configs; the images and labels live on Kaggle or Colab.

## The runs

| run | starts from | trained on | scored on | answers |
| --- | --- | --- | --- | --- |
| A | COCO (yolo11s.pt) | DsPCBSD+, 60 epochs | DsPCBSD+ val | can it learn the task at all |
| B | A | nothing | PCB-IND test | what the move to a new source costs |
| C | A | PCB-IND train, 40 epochs | PCB-IND test | does target data fix it |
| D | COCO (yolo11s.pt) | PCB-IND train, 40 epochs | PCB-IND test | did DsPCBSD+ help at all |
| E (5, 10, 25 pct) | A and COCO | that share of PCB-IND train | PCB-IND test | how much target data is needed |
| F | A | nothing | Peking test | does it survive a synthetic domain |
| G | C | nothing | Peking test | did adapting to PCB-IND cost generality |
| H | A | Peking, 40 epochs | Peking test | can it learn a renderer |
| I | COCO (yolo11s.pt) | Peking, 40 epochs | Peking test | control for H |

A and every fine-tune share the same recipe except for the starting weights: imgsz 640, batch 32, cos_lr, patience 15, seed 0. A used the Ultralytics defaults (optimizer auto, lr0 0.01); C, D, E, H and I used AdamW with lr0 5e-4.

## Datasets

None of these are in the repo. `data/README.md` has the download links and what to point the notebook at.

| dataset | role | classes | images used here |
| --- | --- | --- | --- |
| DsPCBSD+ | source, run A | 9 raw, 6 kept | 5,970 train / 1,455 val |
| PCB-IND | target, runs B, C, D, E | 8 raw, 6 kept | 2,738 train / 348 val / 353 test |
| Peking PCB (Kaggle copy) | extension, runs F to I | 6 raw, 5 kept | 5,259 train / 684 val / 684 test |
| VisA PCB1 to PCB4 | anomaly bonus | no defect labels | 200 normal per board, 200 test |

DsPCBSD+ has no official test split, so run A is scored on its val split and is optimistic.

The two detector datasets are called a source and a target, not two factories. The notebook does not establish that PCB-IND was produced in a different factory from DsPCBSD+, only that it is a different dataset with a different camera, lighting and board.

## One label space

Both datasets ship COCO annotations with their own class names. The notebook maps the names onto six shared classes with regex rules, prints the mapping, and writes YOLO labels with identical ids for both datasets. Images whose only defects fall in a dropped class are removed, so the model is not punished for finding a real defect that has no label. Images with no annotations stay as true negatives.

| shared class | from DsPCBSD+ | from PCB-IND |
| --- | --- | --- |
| short | SH, 915 | short, 360 |
| open | OP, 1,770 | open, 132 |
| mouse_bite | MB, 2,529 | mouse_bite, 844 |
| spurious_copper | SC, 1,593 | spurious_copper, 660 |
| scratch | CS, 2,490 | scratch, 463 |
| spur | SP, 4,584 | copper_burr, 1,174 |
| dropped | HB 2,883, CFO 1,832, BMFO 1,680 | missing_copper 1,714, stain 584 |

Matching DsPCBSD+ `spur` to PCB-IND `copper_burr` is a judgement call, not something either dataset states. The notebook sets `INCLUDE_SPUR = True`; the honest version reports the run with and without it.

## Results

Scored on the PCB-IND test split, 353 images and 363 boxes:

| run | mAP@0.5 | mAP@0.5:0.95 | precision | recall |
| --- | --- | --- | --- | --- |
| A, DsPCBSD+ val | 0.853 | 0.478 | 0.836 | 0.797 |
| B, zero-shot | 0.335 | 0.128 | 0.540 | 0.409 |
| C, fine-tuned from A | 0.772 | 0.524 | 0.679 | 0.754 |
| D, control from COCO | 0.764 | 0.544 | 0.746 | 0.741 |

The drop A to B is 0.518 mAP@0.5, but A and B are scored on different datasets, so part of that gap is test-set difficulty rather than domain shift. Runs D and E are what make the comparison honest.

Per-class AP@0.5:

| class | A | B | C | D |
| --- | --- | --- | --- | --- |
| short | 0.876 | 0.775 | 0.913 | 0.866 |
| open | 0.907 | 0.148 | 0.394 | 0.401 |
| mouse_bite | 0.866 | 0.407 | 0.857 | 0.827 |
| spurious_copper | 0.847 | 0.141 | 0.685 | 0.741 |
| scratch | 0.770 | 0.052 | 0.881 | 0.847 |
| spur | 0.854 | 0.487 | 0.901 | 0.904 |

Few-shot curve, mAP@0.5 on the PCB-IND test split:

| share of PCB-IND train | from A | from COCO | gap |
| --- | --- | --- | --- |
| 5 percent | 0.658 | 0.464 | +0.19 |
| 10 percent | 0.689 | 0.600 | +0.09 |
| 25 percent | 0.713 | 0.674 | +0.04 |
| 100 percent | 0.772 | 0.764 | +0.01 |

The source weights pay off exactly where labels are scarce, and the advantage is gone by the time you have the whole target set.

Extension, the Peking synthetic dataset (test split, 684 tiles):

| run | mAP@0.5 |
| --- | --- |
| F, A zero-shot | 0.000 |
| G, C zero-shot | 0.000 |
| H, A fine-tuned on Peking | 0.991 |
| I, COCO control on Peking | 0.990 |

A detector trained on real boards finds nothing on drawn defects, and fine-tuning to the renderer is what scores 0.99. H is level with its own control, so that number says the model learned the renderer, not a factory.

Bonus, PatchCore anomaly detection on VisA PCB1 to PCB4. No weights are trained and no defect labels are used: a frozen WideResNet50 turns normal boards into patch features, and a test board is scored by its distance to the nearest patch in a 10 percent coreset memory bank. 200 normal images per board, input 256 px.

| board | image AUROC | pixel AUROC |
| --- | --- | --- |
| pcb1 | 0.944 | 0.997 |
| pcb2 | 0.939 | 0.983 |
| pcb3 | 0.931 | 0.984 |
| pcb4 | 0.992 | 0.982 |
| mean | 0.952 | 0.987 |

The notebook caps training images at 200 and uses a 10 percent coreset to fit a free GPU session, so these are not comparable to published PatchCore numbers.

## What these numbers do not say

- DsPCBSD+ has no official test split. 0.853 is a validation score on the same distribution it trained on.
- A is scored on DsPCBSD+ val and B on PCB-IND test, so "the drop" mixes domain shift with test-set difficulty.
- One seed. A 353-image test split can move by several points between seeds.
- The spur to copper_burr match is a judgement call. Report both settings.
- Peking's split does not separate boards (file names carry no board id), so H and I may be optimistic. F and G stay valid, those models never saw the data.
- The Peking defects are drawn, not photographed. It is a sanity check, not evidence about a real line.
- PCB-IND boxes come from small crops; training at 640 px upsamples them. The typical training defect is about 17 px across in DsPCBSD+ and about 40 px in PCB-IND.

## Running it

1. Open `notebooks/pcb_crossfactory.ipynb` in Colab or Kaggle and pick a GPU runtime.
2. Leave `SMOKE_TEST = True` for the first pass. It runs a tiny version end to end so broken paths show up in minutes. Smoke-test numbers are not results.
3. Point `DS_SOURCE`, `IND_SOURCE`, `PKU_SOURCE` and `VISA_SOURCE` at the downloaded datasets (see `data/README.md`). Set a source to `None` to skip that section.
4. Read the class mapping table the notebook prints in Step 2 before trusting anything after it.
5. Set `SMOKE_TEST = False`, then Restart and run all.

The notebook writes yaml configs, label lists and runs under `ROOT`, which is `/kaggle/working/pcb_xfactory` by default. `runs/` and `outputs/` are gitignored.

## Data credits

- DsPCBSD+ : https://figshare.com/articles/dataset/DsPCBSD_/24970329
- PCB-IND : https://doi.org/10.5281/zenodo.19723114 (CC BY 4.0)
- Peking PCB, Kaggle copy : https://www.kaggle.com/datasets/norbertelter/pcb-defect-dataset (defects drawn per Huang and Wei, arXiv:1901.08204)
- VisA : https://github.com/amazon-science/spot-diff (CC BY 4.0)

Check each dataset's own licence before reusing anything beyond this project.

======================================================================
FILE: .gitignore
======================================================================
# datasets: only the yaml configs are tracked, the images and labels are not
data/*
!data/README.md
!data/*.yaml

# training output from the notebook
runs/
outputs/

# python
__pycache__/
*.py[cod]
.venv/
venv/
.ipynb_checkpoints/

# os
.DS_Store
Thumbs.db
