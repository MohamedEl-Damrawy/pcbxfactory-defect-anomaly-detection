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
