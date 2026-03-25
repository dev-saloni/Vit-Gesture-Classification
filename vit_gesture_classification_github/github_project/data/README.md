# Dataset

This folder contains sample gesture images used to train and evaluate the ViT model.

## Structure

```
data/
├── thumbs_up/       # Thumbs up gesture frames
├── thumbs_down/     # Thumbs down gesture frames
└── neutral/         # Neutral / no gesture frames
```

## Collecting Your Own Data

Run **Cell 3** in `vit_gesture_classification.ipynb` to capture your own images via webcam.

Controls during capture:
- `SPACE` — save current frame for the active class
- `ENTER` — move to next gesture class
- `ESC` — exit capture

Aim for **50–100 images per class** for good model performance.

## Full Dataset

The complete dataset (used for the original training run) is available on Google Drive:  
🔗 https://drive.google.com/drive/folders/1ITz5sqJL-JXD0Iy3yGsWWqnssCQLMh-E

The sample images included in this repo are provided for reference and quick testing only.
