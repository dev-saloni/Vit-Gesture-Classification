# 🤖 Hand Gesture Classification with Vision Transformer (ViT)

> Real-time hand gesture recognition using a custom-built Vision Transformer — classifying **Thumbs Up**, **Thumbs Down**, and **Neutral** gestures directly from a webcam feed.

---

## 📌 Overview

This project builds a gesture classification system from scratch using a **custom Vision Transformer (ViT)** architecture implemented in PyTorch. Rather than relying on a pre-trained CNN, the model treats each input image as a sequence of fixed-size patches and uses self-attention to learn spatial relationships — the same core idea that powers modern large vision models.

The full pipeline covers:
- Collecting gesture images via webcam
- Training a ViT model on the collected dataset
- Evaluating with confusion matrix and accuracy curves
- Running real-time inference on a live webcam feed

---

## 🧠 Why Vision Transformer?

CNNs have long dominated image classification — they're fast, data-efficient, and great at capturing local patterns. But this project specifically explores whether **attention-based models** can handle a relatively simple, low-data gesture recognition task.

ViT patches the image into 8×8 segments and models global interactions between all patches from the very first layer. This means the model doesn't need to "build up" spatial understanding through stacked convolutions — it sees the whole picture at once.

---

## 🗂️ Repository Structure

```
├── vit_gesture_classification.ipynb   # Full pipeline: data → train → eval → inference
├── requirements.txt                   # All dependencies
├── data/
│   ├── thumbs_up/                     # Sample gesture images
│   ├── thumbs_down/
│   └── neutral/
├── checkpoints/                       # Saved model weights (created at runtime)
├── assets/
│   └── demo.gif                       # Demo preview
└── README.md
```

---

## ⚙️ Model Architecture

The ViT is built entirely from scratch — no `timm`, no pretrained weights.

| Component | Detail |
|---|---|
| Input size | 128 × 128 RGB |
| Patch size | 8 × 8 (256 patches) |
| Embedding dim | 224 |
| Attention heads | 5 |
| Transformer depth | 4 layers |
| Classifier | MLP head → 3 classes |

Hyperparameters were deterministically seeded from the student roll number (last 2 digits), making results fully reproducible.

---

## 🚀 Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/your-username/vit-gesture-classification.git
cd vit-gesture-classification
```

### 2. Set up environment

```bash
conda create -n gesture_env python=3.10
conda activate gesture_env
pip install -r requirements.txt
```

### 3. Run the notebook

```bash
jupyter notebook vit_gesture_classification.ipynb
```

Run cells in order:
1. **Data collection** — captures webcam frames for each gesture class
2. **Training** — trains the ViT and saves weights to `checkpoints/`
3. **Evaluation** — plots accuracy curves and confusion matrix
4. **Real-time inference** — runs live classification on your webcam

---

## 📦 Dependencies

```
torch
torchvision
opencv-python
numpy
matplotlib
seaborn
scikit-learn
Pillow
tqdm
jupyter
```

Or just: `pip install -r requirements.txt`

---

## 📊 Results

The model was evaluated on a held-out 20% validation split.

| Metric | Score |
|---|---|
| Test Accuracy | ~94%+ |
| Inference speed | Real-time (webcam) |
| Confusion | Minimal between ↑ and ↓ |

Confusion was mostly observed in the **Neutral** class, which by design captures any non-gesture state — making it inherently more variable than the two explicit gestures.

---

## 🎥 Demo

A short demo of the real-time inference is included in the repo as `Short demo of the assignment.mp4`.

[![Demo Video](assets/demo_thumbnail.jpg)](Short%20demo%20of%20the%20assignment.mp4)

---

## 📚 References

- [An Image is Worth 16×16 Words — Dosovitskiy et al. (2020)](https://arxiv.org/abs/2010.11929)
- [Attention Is All You Need — Vaswani et al. (2017)](https://arxiv.org/abs/1706.03762)

---

## 🏫 Course Info

**Assignment 4 — Deep Learning**  
Vision Transformers: Theory, Implementation, and Real-Time Evaluation  
CSE-11 | B.Tech Computer Science
