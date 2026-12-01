# AI Projects

A collection of machine learning, deep learning, and AI experiments built using Python, TensorFlow/Keras, and Google Colab.

## Notebooks & Experiments

### 1. Brain Tumor Classification (CNN) — `day1.ipynb`
- **Task:** Binary image classification on brain tumor MRI scans (`yes` vs. `no` / binary classes).
- **Dataset Split:** `224x224` resized images with `batch_size = 32` (`80/20` split: **1,604** training images and **400** validation images).
- **Architecture:** `keras.Sequential` CNN with three `Conv2D` + `MaxPooling2D` blocks (`32`, `64`, and `128` filters), `Flatten`, `Dense(128, activation="relu")`, and a `Dense(1, activation="sigmoid")` output layer (**11,169,089** total parameters).
- **Training & Inference:** Compiled with `adam` optimizer and `binary_crossentropy` loss, trained for `5` epochs, saved to `brain_tumor.h5`, and tested on sample MRI images (`prediction >= 0.5`).

## Tech Stack
- **Languages & Libraries:** Python, TensorFlow / Keras, NumPy, Matplotlib
- **Environment:** Google Colab, GitHub
