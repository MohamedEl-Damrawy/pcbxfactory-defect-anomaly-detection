# models

`best.pt` for the four models that are worth keeping. Each file is about 18 MB: the best checkpoint of its run, YOLO11s at 640 px, six classes in the shared order.

| file | trained on | starts from | scored on | mAP@0.5 |
| --- | --- | --- | --- | --- |
| `A_dspcbsd_source.pt` | DsPCBSD+, 60 epochs | COCO (yolo11s.pt) | DsPCBSD+ val | 0.853 |
| `C_finetune_from_A.pt` | PCB-IND, 40 epochs | A | PCB-IND test | 0.772 |
| `D_control_from_coco.pt` | PCB-IND, 40 epochs | COCO (yolo11s.pt) | PCB-IND test | 0.764 |
| `H_finetune_A_on_peking.pt` | Peking, 40 epochs | A | Peking test | 0.991 |

Class order, which the files depend on:

```
0 short  1 open  2 mouse_bite  3 spurious_copper  4 scratch  5 spur
```

## How to use one

```python
from ultralytics import YOLO

model = YOLO("models/C_finetune_from_A.pt")
results = model.predict("board.jpg", imgsz=640, conf=0.45)
```

Each model has its own confidence threshold, picked on its own validation split rather than on the test set: 0.43 for the A weights, measured on DsPCBSD+ val, and 0.45 for C, measured on PCB-IND val. Use 0.45 for C and H, and treat any number on an unseen board as a look, not a measurement.

## What is not here

The few-shot runs (5, 10 and 25 percent, from A and from COCO) and the Peking control I. Their weights exist in the run folders on the training machine and are reproducible from the notebook. Only the four above are the models the results table and the deck refer to by name.

Model A is the same weights as run B: B is A, scored zero-shot on PCB-IND, with no extra training.

======================================================================
FILE: results/README.md
======================================================================
# results

One folder per run, holding the small text and image files that document it. The weights are in `models/`, the full run folders (dataloaders, batch images, checkpoints) stay on the training machine.

## One folder per run

```
results/
  A_dspcbsd_source/
  C_finetune_from_A/
  D_control_from_coco/
  E_5pct_from_A/
  E_5pct_from_COCO/
  E_10pct_from_A/
  E_10pct_from_COCO/
  E_25pct_from_A/
  E_25pct_from_COCO/
  H_finetune_A_on_peking/
  I_control_coco_on_peking/
```

Copy these files out of each run folder in `runs/`:

| file | what it shows |
| --- | --- |
| `results.csv` | every epoch's losses and validation mAP |
| `args.yaml` | the exact settings that run used |
| `confusion_matrix.png` | which classes get mixed up |
| `confusion_matrix_normalized.png` | the same, as shares |
| `PR_curve.png` | precision against recall per class |
| `P_curve.png`, `R_curve.png`, `F1_curve.png` | the three curves the confidence threshold is picked from |

Skip `weights/`, `train_batch*.jpg` and `val_batch*.jpg`. They are large and add nothing to the record.

## Files at the top of this folder

| file | what it is |
| --- | --- |
| `results.json` | every run's mAP@0.5, mAP@0.5:0.95, precision, recall and per-class AP@0.5, plus the few-shot curve, the class list and the epoch counts |
| `visa_results.json` | the PatchCore table for VisA PCB1 to PCB4, with the settings used |
| `results_overview.png` | the bar chart of A to D next to the few-shot curve |
| `failure_gallery.png` | ground truth against zero-shot and fine-tuned predictions, the boards that were fixed and the boards that still fail |

## Reading the numbers

| run | mAP@0.5 | what it is |
| --- | --- | --- |
| A | 0.853 | DsPCBSD+ val, optimistic, no official test split |
| B | 0.335 | A zero-shot on PCB-IND test |
| C | 0.772 | fine-tuned from A on PCB-IND |
| D | 0.764 | control, COCO weights fine-tuned on PCB-IND |
| E, 5 percent | 0.658 from A, 0.464 from COCO | few-shot |
| E, 10 percent | 0.689 from A, 0.600 from COCO | few-shot |
| E, 25 percent | 0.713 from A, 0.674 from COCO | few-shot |
| F, G | 0.000, 0.000 | zero-shot on Peking, nothing detected |
| H, I | 0.991, 0.990 | fine-tuned on Peking, level with its own control |

All of it is one seed (0). A second seed would show how much of the C versus D gap is noise.
