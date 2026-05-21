## PMA AAI

This repository contains the notebooks and supporting documentation for a fruit image project covering:

- image classification experiments
- object detection experiments
- a Google Colab-ready detection workflow

## Main Files

- `classification.ipynb`: classification workflow and experiments
- `detection.ipynb`: local object detection workflow
- `detection_colab.ipynb`: Colab-ready detection notebook with dataset auto-download support
- `pyproject.toml`: project metadata and Python dependencies
- `uv.lock`: locked dependency snapshot for `uv`

## Documentation

Project guides and summaries are in the `docs/` folder:

- `docs/README_DOCUMENTATION.md`
- `docs/STEP_BY_STEP_GUIDE.md`
- `docs/COLAB_SETUP_GUIDE.md`
- `docs/NOTEBOOK_FLOW_DIAGRAM.md`

## What Is Ignored

Large local-only assets are intentionally excluded from Git so the repository can be pushed to GitHub cleanly:

- trained model weights such as `.pth`, `.pt`, and `.pkl`
- local datasets in `Fruits-Classification/` and `Fruits-detection/`
- virtual environments and cache files
- local secret files such as `.env` and `kaggle.json`

## Setup

Using `uv`:

```bash
uv sync
```

Or with `pip`:

```bash
pip install -e .
```

## Notes

The notebooks expect datasets and model artifacts to exist locally when you run training or inference. Those files are kept out of version control on purpose.
