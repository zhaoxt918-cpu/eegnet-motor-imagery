# EEGNet — Motor imagery learning notebook

An AI-assisted educational implementation exploring MNE, EEG preprocessing, and EEGNet with the public [PhysioNet EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/).

## 中文简介

基于公开 PhysioNet 脑电运动想象数据，在 Jupyter Notebook 中从 EDF 读取和预处理逐步走到 EEGNet 搭建、训练与测试。

## What it demonstrates
- Read local EDF recordings and distinguish motor-imagery cue annotations.
- Filter 8–30 Hz, cut a three-second segment at 160 Hz (480 samples), standardize from the training data.
- Follow tensor shapes through temporal convolution, depthwise spatial convolution, separable convolution, pooling and classification.
- Train and inspect a small PyTorch EEGNet, visualize loss and evaluate predictions on held-out recordings.
- This is a same-person teaching example, not a cross-subject benchmark.

## Getting started
Install the dependencies in a Python environment with Jupyter; ensure your PyTorch build matches your machine. Obtain S001R04.edf, S001R08.edf, and S001R12.edf from PhysioNet, following the dataset terms. Open `EEGNet_from_zero.ipynb` in Jupyter or VS Code. Set `EDF_DIR` to the folder containing the three recordings if they are not found automatically. Run cells in order.

The repository contains the existing educational notebook with outputs cleared for publication; it does not include EDF signals, trained weights, generated figures or any private local paths. Re-run to regenerate the plots. The notebook's code cells were syntax-checked during packaging, not retrained in this environment. Architecture: [Lawhern et al. EEGNet](https://arxiv.org/abs/1611.08024). 
