## Project Overview

**Super-resolution** aims to enhance the visual quality of an image by increasing its resolution while preserving details and edges.  
Unlike traditional interpolation methods, which rely on fixed mathematical kernels, CNNs **learn feature representations** that capture image textures and patterns, enabling sharper and more natural reconstructions.

This project re-implements the **SRCNN** model proposed by Dong et al. (2015) and evaluates it on the **DIV2K** dataset.

---

## Problem Statement

Low-resolution (LR) images lose fine details and appear blurry when enlarged.  
The goal is to train a deep learning model that can generate a **high-resolution (HR)** version of the image with improved **Peak Signal-to-Noise Ratio (PSNR)** and visual clarity.

---

## Dataset

- **Dataset:** [DIV2K](https://data.vision.ee.ethz.ch/cvl/DIV2K/)
- **Images Used:** Subset of 100 images (due to GPU limits)
- **Preprocessing Steps:**
  - Center-cropped and resized to **224×224**
  - Downsampled by 2× and upsampled using **bicubic interpolation**
  - Split: **60% training**, **20% validation**, **20% testing**

---

## Model Architecture

The **SRCNN** model consists of three convolutional layers:

| Layer | Filters | Kernel Size | Activation | Description |
|-------|----------|--------------|-------------|--------------|
| Conv1 | 64 | 9×9 | ReLU | Feature extraction |
| Conv2 | 32 | 1×1 | ReLU | Non-linear mapping |
| Conv3 | 3 | 5×5 | Linear | Reconstruction |

**Loss Function:** Mean Squared Error (MSE)  
**Optimizer:** Adam  
**Learning Rate:** 0.001  
**Batch Size:** 2  
**Epochs:** 25–50  
