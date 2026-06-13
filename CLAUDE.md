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

Restore the environment from `environment.yml`:

```zsh
conda_init_arm                        # from ~/.zshrc — initializes miniforge3
conda env create -f environment.yml
conda activate retina
```

Run the app:

```zsh
conda activate retina
KMP_DUPLICATE_LIB_OK=TRUE python app/main.py
```

`KMP_DUPLICATE_LIB_OK=TRUE` is required because conda-forge (napari/pyqt) and pip (PyTorch) each ship their own OpenMP runtime, causing a conflict on startup. Set it in the shell or prefix all `python` invocations with it.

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
