# EduGuard AI | AIC380 Lab 3

Four PyTorch baselines predict **Dropout**, **Enrolled** or **Graduate** from student records. The Colab notebook writes these modules, reads the accompanying public UCI CSV and runs the same entry points.

## Run locally

Use Python 3.11 or 3.12 in a virtual environment. A CPU is sufficient.

```bash
python -m pip install torch==2.7.1 --index-url https://download.pytorch.org/whl/cpu
python -m pip install -r requirements.txt
python -m src.data_pipeline
python -m src.baselines.train_baselines
python -m src.baselines.evaluate_baselines
python -m src.baselines.verify_weights
python -m src.report
```

The first standalone data run downloads the public [UCI 697 data](https://doi.org/10.24432/C5MC89). You can also extract the official `data.csv` into `data/raw/`. Source attribution is in `data/README.md`. The notebook records the actual runtime versions in the manifest when it uses Colab's preinstalled libraries.

## Submission files

| Item | Location |
| --- | --- |
| Configuration | `configs/config.yaml` |
| Data checks, saved transformer and exact row IDs | `src/data_pipeline.py`, `saved_models/preprocessors/` |
| Four model definitions and shared trainer | `src/baselines/` |
| Checkpoints, dimensions, epochs and hashes | `saved_models/baselines/`, `saved_models/weights_manifest.json` |
| Reusable metrics and published comparison inputs | `src/metrics.py`, `experiments/` |
| Four-page PDF from the run | `Lab3_Technical_Report.pdf` |

The release tag required by AIC380 is `v1.0-lab3`. Check the run and record each member's actual contributions in the project's Git history before creating the release. During live verification run `python -m src.baselines.verify_weights` from this directory. For Lab 4 reuse the saved split and `src/metrics.py`, and make model decisions on validation data.
