# Hand Gesture Classification using Classical Computer Vision

## Executive Summary
This project implements a classical computer vision pipeline for hand image classification. The solution relies on handcrafted image processing techniques for hand segmentation and feature extraction, followed by traditional machine learning classifiers.

The focus is on understanding the full computer vision workflow, from raw image preprocessing to feature engineering and classification, without using deep learning.

---

## Project Objectives
- Perform image preprocessing and normalization
- Segment and extract hand regions from RGB images
- Apply rule-based skin color segmentation
- Extract shape and texture features using HOG
- Classify hand images using k-NN and SVM
- Evaluate performance using accuracy and confusion matrix

---

## Dataset
- Custom hand image dataset
- Number of classes: 4
- Images per class: 10
- Image format: RGB `.jpg`

### Dataset Handling
To avoid repository bloat, the dataset is included as a compressed archive.

### Setup Instructions
```bash
unzip Dataset.zip
```
The notebook expects the dataset path to be:
base_path = "Dataset/"

---

## Methodology

### 1. Data Preparation
- Dataset loading and class-wise organization
- Manual train/test split (7 training, 3 test images per class)
- Image resizing and color space conversion (BGR → RGB)

---

### 2. Image Preprocessing
- Image downscaling for computational efficiency
- RGB histogram analysis
- Rule-based background removal
- Skin color segmentation using RGB thresholding
- Binary mask generation

---

### 3. Hand Segmentation
- Binary image processing
- Contour detection
- Bounding box extraction
- Cropping of the hand region
- Background suppression outside the hand contour

---

### 4. Feature Extraction
- Histogram of Oriented Gradients (HOG)
- Fixed window size: 128 × 64
- Feature vectors extracted from cropped hand regions

---

### 5. Classification
Two classical classifiers are used:
- k-Nearest Neighbors (k = 3)
- Linear Support Vector Machine (SVM)

Both models are trained on HOG feature vectors.

---

## Experimental Setup
- Training set: 28 images
- Test set: 12 images
- Feature normalization implicit via HOG
- Evaluation performed on held-out test data

---

## Results
- Accuracy: ~58%
- Confusion matrix highlights class overlap
- Performance limited by small dataset size and handcrafted segmentation rules

---

## Visual Outputs
The notebook includes:
- Sample images per class
- RGB histograms
- Binary segmentation masks
- Cropped hand regions
- HOG feature visualization
- Confusion matrix

---

## Tech Stack
- Python 3
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

---

## How to Run
```bash
pip install opencv-python numpy matplotlib
