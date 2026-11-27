# Breast Lesion Segmentation: Deep Learning Models

This repository contains the codebase, model architectures, and training notebooks developed for automatic breast lesion segmentation and cancer detection. It showcases a progressive engineering approach, comparing standard convolutional architectures with attention mechanisms and deep transfer learning.

---

## Repository Structure
Each directory contains the specific model architecture implementation, its training Jupyter Notebook, and a dedicated `README.md` detailing hyperparameters and evaluation metrics.

```text
Breats_cancer_models/
├── figures/                       # Architecture diagrams
│   ├── unet_archi.png
│   ├── cbam_archi.png
│   └── vgg_archi.png
├── main_gradio.py                 # Unified local Radiology Assistant UI
├── U-Net/                         # 1. Standard convolutional baseline
│   ├── model.py, model.ipynb, README.md
├── CBAM-UNet/                     # 2. Spatial & Channel attention network
│   ├── model.py, model.ipynb, README.md
├── VGG19-UNet/                    # 3. Transfer Learning architecture
│   ├── model.py, model.ipynb, README.md
├── .gitignore
└── README.md                      # Project documentation
```

---

## Implemented Architectures

* **1. U-Net:** Standard encoder-decoder spatial baseline for medical image segmentation.
* **2. CBAM-UNet:** Integrates Convolutional Block Attention Modules (spatial and channel attention) to suppress tissue noise and improve low-contrast lesion detection.
* **3. VGG19-UNet:** Leverages pre-trained VGG19 weights for deeper feature extraction and sharper tumor boundary delineation.

