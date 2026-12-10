# data

The YOLO dataset configs used by the notebook. No images and no labels: the datasets are too large for a repo and each one has its own download route.

## What belongs here

| file | train on | notes |
| --- | --- | --- |
| `ds.yaml` | DsPCBSD+ train | 5,970 images, 6 classes |
| `ind.yaml` | PCB-IND train | 2,738 images, has a test split |
| `ind_5pct.yaml` | 5 percent of PCB-IND train | few-shot run |
| `ind_10pct.yaml` | 10 percent of PCB-IND train | few-shot run |
| `ind_25pct.yaml` | 25 percent of PCB-IND train | few-shot run |
| `pku.yaml` | Peking train | 5,259 tiles, no `scratch` class present |

These six are written by the notebook, not by hand. Copy them out of `ROOT` after a full run.

Each one points at absolute paths from the machine that produced it, typically `/kaggle/working/pcb_xfactory`, and its `train`, `val` and `test` entries are lists of image paths under `lists/`. They will not run anywhere else as they are. Either regenerate them by running the notebook on the new machine, or edit `path` and the three list files. The class ids must keep the same order, because the weights in `models/` were trained with that order:

```
0 short
1 open
2 mouse_bite
3 spurious_copper
4 scratch
5 spur
```

## Where the datasets come from

- DsPCBSD+ (source): https://figshare.com/articles/dataset/DsPCBSD_/24970329
  Ships COCO annotations. 10,259 images, 9 classes, no official test split. The notebook keeps 5,970 train and 1,455 val after dropping images whose only defects are in a class outside the shared six.
- PCB-IND (target): https://doi.org/10.5281/zenodo.19723114, CC BY 4.0.
  Official split 3,833 train / 478 val / 478 test, 8 classes. After conversion: 2,738 / 348 / 353.
- Peking PCB (extension), Kaggle copy: https://www.kaggle.com/datasets/norbertelter/pcb-defect-dataset
  YOLO format, 6 classes. Defects were drawn onto 10 template boards per Huang and Wei, arXiv:1901.08204. `missing_hole` has no counterpart in the shared six and is dropped, and images that contained only `missing_hole` are removed.
- VisA PCB1 to PCB4 (anomaly bonus): https://github.com/amazon-science/spot-diff, CC BY 4.0.
  The notebook reads either the raw `pcbN/Data/Images/{Normal,Anomaly}` layout or the MVTec-style `VisA_pytorch/1cls` layout. Only the second carries the official split.

Download them yourself and point `DS_SOURCE`, `IND_SOURCE`, `PKU_SOURCE` and `VISA_SOURCE` in the notebook at the downloaded folders. Each dataset keeps its own licence; check it before redistributing anything.

## Why nothing else is here

The converted YOLO images and labels are written to `ROOT/yolo/` on the training machine. They are rebuildable from the raw datasets in a couple of minutes and would add several GB to the repo, so they stay out, and `.gitignore` keeps `data/` clear of anything except these configs and this file.
