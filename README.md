# DearyMe — Snapshot WI: Oh Deer!

Our project for the UW–Madison Machine Learning Marathon 2026,
classifying deer age and antler status from Snapshot Wisconsin
trail-camera images.

**Team:** Akash Anand, Sophia Yao, and Michael Zou

## Approach

- Used Qwen to screen for deer head visibility, retaining 4,537
  of 4,880 labeled records.
- Applied bounding-box cropping, data augmentation, and transfer learning.
- Compared EfficientNet-B0, ConvNeXt V2 Base, DINOv3, BioCLIP2,
  and EfficientNetV2-S.
- Examined predictions using Grad-CAM and classification error analysis.

The combined task predicts three classes: young antlerless,
adult antlerless, and adult antlered.

## Results

Macro-F1 scores reported in our writeup:

| Model | Macro-F1 |
|-------|----------|
| ConvNeXt V2 Base | **0.838** |
| DINOv3 ViT-B/16 | 0.832 |
| EfficientNet-B0 baseline | 0.814 |
| BioCLIP2 | 0.810 |
| EfficientNetV2-S | 0.806 |

We selected ConvNeXt V2 Base, which achieved the highest observed
macro-F1 on our held-out evaluation.

## Repository Guide

- `Final/Scripts/`: final training and evaluation notebooks.
- `Final/*_ZIP/`: model checkpoints, data splits, predictions,
  classification reports, and confusion matrices.
- `Final/ConvNeXtV2_Base/`: preliminary ConvNeXt V2 experiments.
- `Qwen_model/`: head-visibility screening notebook and filtered labels.
- `Experiments/`: earlier experiments and Qwen ablation studies.

Start with [the ConvNeXt V2 notebook](Final/Scripts/ConvNextV2_base_with_qwen.ipynb).
The final selected model and its evaluation results are available in
[Final/ConvNeXtV2_Base_ZIP/](Final/ConvNeXtV2_Base_ZIP/).

## Running

Download the image archive from the
[Kaggle challenge](https://www.kaggle.com/competitions/snapshot-wi-oh-deer).
Open a notebook in `Final/Scripts/`, follow its dependency installation
cells, and update the data and output paths in `CFG` before running.
Training used AWS SageMaker with an NVIDIA T4 GPU.

Model checkpoints are stored with Git LFS; run `git lfs pull`
after cloning to download the weights.
