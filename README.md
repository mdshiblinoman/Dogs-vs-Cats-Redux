Dogs vs Cats — Transfer Learning Baseline

This workspace contains a compact Jupyter notebook that trains a MobileNetV2-based classifier on the provided `train/` images and produces a submission CSV for the `test/` images.

Files added:
- `notebooks/dogs_vs_cats_solution.ipynb` — runnable baseline notebook

Quick start (from repository root):

1. Create a Python environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Open and run the notebook with Jupyter:

```bash
jupyter notebook notebooks/dogs_vs_cats_solution.ipynb
```

The notebook writes `sample_submission_from_notebook.csv` to the repository root when predictions are generated.

Tips: reduce `BATCH_SIZE` or `EPOCHS` in the notebook for quick tests. For best results, fine-tune the base model and use larger training runs or stronger augmentations.
