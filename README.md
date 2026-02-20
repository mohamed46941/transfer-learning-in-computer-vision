# Brain Tumor Detection 🧠

**Brain Tumor Detection** is a computer vision project that classifies **MRI brain images** into two categories: **tumor present** or **tumor absent** using a **VGG16-based Convolutional Neural Network (CNN)** built with **TensorFlow** and **Keras**.

---

## Dataset

The project uses the [Brain MRI Images for Brain Tumor Detection](https://www.kaggle.com/navoneel/brain-mri-images-for-brain-tumor-detection) dataset from Kaggle.

* The dataset contains MRI images of brains labeled as:

  * `yes` — tumor present
  * `no` — tumor absent
* Images are stored in two separate folders (`yes` and `no`).
* Each image is resized to **224x224 pixels** for model input.

---

## Data Preprocessing

* Images are loaded using **OpenCV** and resized to `(224, 224, 3)`.
* Labels are encoded as integers (`no:0`, `yes:1`).
* Data is shuffled and split into **train** and **test** sets (80/20 split).
* Optional: **Data augmentation** can be applied (rotation, shift, flip) to improve model generalization.

---

## Model Architecture

The model is a **CNN using transfer learning** with **VGG16** as the base:

1. **VGG16 (pretrained)** – convolutional base for feature extraction (frozen during training).
2. **Global Average Pooling** – reduces feature maps to a single vector.
3. **Dense Layer (512 units, ReLU)** – learns higher-level features.
4. **Dropout (0.5)** – prevents overfitting.
5. **Output Layer (1 unit, Sigmoid)** – binary classification for tumor detection.

* Loss function: `binary_crossentropy`
* Optimizer: `Adam`
* Metrics: `accuracy`

---

## Training

* Batch size: 32
* Epochs: 25
* Early Stopping with patience = 5 to prevent overfitting
* Validation on the test set

**Sample Training Results:**

* Early epochs: model rapidly learns features of brain tumors
* Final validation accuracy: ~92%
* Model can successfully detect tumor presence from MRI scans

---

## Features

* Detects brain tumors from MRI images with high accuracy.
* Uses transfer learning for fast convergence and better generalization.
* Supports easy integration into medical diagnostic tools.
* Preprocessing pipeline allows resizing, shuffling, and augmentation.

---

## Requirements

* Python 3.8+
* TensorFlow / Keras
* numpy, pandas
* OpenCV, matplotlib
* KaggleHub (for dataset download)

---

## Usage

1. Download the dataset from Kaggle.
2. Load and preprocess images (resize, encode labels, shuffle).
3. Build and train the CNN model with transfer learning.
4. Evaluate the model on the test set.
5. Use the trained model to predict tumor presence on new MRI images.

---

## Notes

* Preprocessing and image resizing are critical for consistent model performance.
* Freezing the VGG16 base helps speed up training and leverage pretrained features.
* Model performance can be improved by using data augmentation or more advanced architectures.
