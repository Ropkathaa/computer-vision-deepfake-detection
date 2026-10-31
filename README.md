# Frequency-Enhanced Explainable AI Image Detection

**Frequency-Enhanced Explainable Deep Learning for AI-Generated Image Detection**

This repository accompanies my research on detecting AI-generated images using deep learning, frequency-based feature enhancement, and explainable AI techniques.

The work investigates how high-frequency image information can support the identification of synthetic images and how explainability methods can make model predictions more interpretable.

## Research Overview

AI-generated images are becoming increasingly realistic, making the distinction between authentic and synthetic visual content a challenging computer vision problem.

This project explores a frequency-enhanced deep learning approach for binary image classification, distinguishing between:

- **REAL:** Authentic images.
- **FAKE:** AI-generated images.

The research combines convolutional neural networks, image-frequency enhancement, decision-threshold analysis, and visual explainability.

## Methodology

The research workflow includes the following components:

1. **Image Preprocessing**
   - Image resizing and normalization.
   - Preparation of images for deep learning-based classification.

2. **Frequency Enhancement**
   - Laplacian-based high-frequency enhancement.
   - Emphasis on structural and high-frequency image information.

3. **Deep Learning Classification**
   - ResNet50 architecture initialized with ImageNet-pretrained weights.
   - Binary classification of real and AI-generated images.
   - Classification head incorporating fully connected layers, ReLU activation, and dropout.

4. **Explainable AI**
   - Grad-CAM for visualizing important image regions influencing model predictions.
   - LIME for local, interpretable explanations of individual predictions.

5. **Decision Threshold Analysis**
   - Evaluation of classification behavior under different probability thresholds.
   - Analysis of accuracy, recall, and F1-score to examine the real–fake classification trade-off.

## Datasets

The research uses:

- **Ai_VS_Real_ART** — primary dataset.
- **RVF10K** — supplementary benchmark dataset.

Please refer to the research paper and the respective dataset sources for dataset access, licensing, and usage conditions.

## Reported Experimental Findings

The accompanying research reports the following results for the evaluated classification setup:

| Metric | Threshold 0.50 | Threshold 0.25 |
|---|---:|---:|
| Accuracy | 60.62% | 60.62% |
| FAKE Recall | 51.85% | 82.72% |
| FAKE F1-score | 42.00% | 53.60% |

These results illustrate how adjusting the classification threshold can improve the detection of AI-generated images while maintaining the reported accuracy in the evaluated setting.

For the complete experimental setup, interpretation, and limitations, consult the research paper.

## Research Publication

**Title:** Frequency-Enhanced Explainable Deep Learning for AI-Generated Image Detection

**Author:** Ropkathaa Choudhury

**Publication platform:** SSRN

**Research paper:** https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7466726

## Technologies

- Python
- PyTorch
- Torchvision
- ResNet50
- Computer Vision
- Grad-CAM
- LIME
- Image Processing
- Explainable Artificial Intelligence (XAI)

## Repository Status

This repository is being organized to document the research implementation, experimental workflow, evaluation procedures, and explainability components.

Implementation files, notebooks, and supporting documentation will be added as the repository is prepared for public access.

## Research Focus

The broader objective is to explore more interpretable and reliable approaches to AI-generated image detection, with particular attention to frequency-based visual information, classification behavior, and model explainability.

---

**Author:** Ropkathaa Choudhury  
**Research Area:** Computer Vision | Deep Learning | Explainable AI | AI-Generated Image Detection
