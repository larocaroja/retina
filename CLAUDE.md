# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A desktop data-labeling tool for rat retinal blood vessel images. A PyTorch segmentation model auto-labels components in an uploaded image; the user can manually refine labels via a napari UI; the tool exports labeled images and reports.

Components to identify are TBD — the user will specify them later.
Report format is TBD — the user will specify it later.

## Stack

- **UI:** [napari](https://napari.org/) desktop app (Python)
- **ML:** PyTorch segmentation model (architecture TBD)
- **Platform:** macOS Apple Silicon (MPS backend for GPU acceleration)

## Environment setup

Create a dedicated conda environment:

```zsh
conda_init_arm                        # from ~/.zshrc — initializes miniforge3
conda create -n retina python=3.11
conda activate retina
pip install -r requirements.txt
```

Run the app:

```zsh
conda activate retina
python app/main.py
```

## Project structure

```
app/        # napari UI and plugin code
ml/         # model definitions, training scripts, inference
data/       # raw input images (not committed)
outputs/    # labeled images and reports (not committed)
```

## Key conventions

- Inference runs on Apple Silicon MPS when available, falls back to CPU.
- `data/` and `outputs/` are gitignored — never commit raw images or output files.
