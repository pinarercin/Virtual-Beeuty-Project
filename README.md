# 💄 Virtual Beeuty: Virtual Makeup Try-On with Style-Injected U-Net

This project presents a complete pipeline for simulating **virtual makeup** on facial images, from **landmark-based rule rendering** to a **generative U-Net model with style injection**. We enable personalized cosmetic previews like lipstick, blush, and eyeshadow with high realism — driven by both handcrafted region masks and a deep learning–based model trained on synthetic data.

---

## 📝 Project Overview

Virtual makeup systems offer a digital, contactless alternative to physical try-ons — especially useful in e-commerce and personalized beauty tech. This project tackles:
- Precise **facial region detection** using MediaPipe
- Custom **rule-based makeup rendering**
- Synthetic dataset generation using **FFHQ**
- Style-controlled **makeup generation via conditional U-Net**
- Quantitative and visual evaluation using **MS-SSIM**

---

## 🛠️ Key Components

### 1. Facial Landmark Detection
- Evaluated `MediaPipe Face Mesh` (468 points) vs `Face Alignment` (68 points)
- Selected **MediaPipe** for detailed landmark coverage and real-time speed
- Defined custom regions (e.g., LIPS_UPPER, LEFT_CHEEK) for targeted makeup masks

### 2. Rule-Based Makeup Rendering
- Applied effects using **Gaussian blur**, **alpha blending**, and **convex hull masks**
- Three style presets:
  - **Natural** – soft colors, light application  
  - **Glam** – bold lipstick, warm blush  
  - **Smokey** – dark tones, eyeliner emphasis

### 3. Dataset Creation
- Source: [FFHQ Dataset](https://www.kaggle.com/datasets/arnaud58/flickrfaceshq-dataset-ffhq)
- Generated 10,000 image pairs: (no-makeup image, synthetic-makeup image)
- Each pair labeled with style vector (`natural`, `glam`, `smokey`)

### 4. Conditional Generative Model
- **Architecture**: U-Net with ResNet-34 encoder (ImageNet pretrained)  
- **Style Injection**: via Adaptive Instance Normalization (AdaIN)  
- **Losses**:
  - L1 loss (pixel reconstruction)
  - Adversarial loss (conditional discriminator)
  - Teeth mask penalty (to prevent lipstick overflow)
- **Evaluation Metric**: MS-SSIM for perceptual similarity

---

## 🧪 Results

| Component         | Outcome |
|------------------|---------|
| MS-SSIM          | 0.9654 avg (on 2088 samples) |
| Landmark Model   | MediaPipe chosen (≈12ms inference time) |
| Realism Quality  | High visual fidelity on lips, cheeks, eyes |
| Demo Interface   | Implemented for webcam input (Colab runtime) |

---

## 🎨 Sample Styles

- ✅ Rule-Based Results: clear alignment, smooth blending  
- 🤖 Generated Results: learned accurate style modulation  
- ⚠️ Challenge: lip segmentation on teeth — improved with refined rules & masking

---

## 🌈 Future Directions

- Add new makeup types: **mascara, brow filler, contour**
- Support **style interpolation** and intensity sliders
- Improve **domain realism** with perceptual and GAN-based losses
- Extend to **video-based** real-time virtual makeup

---

## 👥 Teammates
- [Eda Selin Küçükkara](https://github.com/edakucukkara)
- [Revna Altınöz](https://github.com/revnaltinoz)
- [Pınar Erçin](https://github.com/pinarercin)
---

## More Info About Project
- [LinkedIn Post](https://www.linkedin.com/posts/pinar-ercin_bu-d%C3%B6nem-ald%C4%B1%C4%9F%C4%B1m-yzv-416e-computer-vision-activity-7345504982600712192-LgWs?utm_source=share&utm_medium=member_desktop&rcm=ACoAADrV-xMBz_XOQ7Nr3vkxGqGpMgOAT2y9PQE)