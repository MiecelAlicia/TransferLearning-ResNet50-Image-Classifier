# Image Classification with ResNet50 (Deep Learning Mid-Exam)

This project is a submission for the Deep Learning Mid-Exam (UTS). It implements a transfer learning model using ResNet50 to classify images into one of three categories.

## 🧠 Overview
The project fine-tunes a pre-trained ResNet50 model on a custom image dataset. It utilizes `ImageDataGenerator` for data augmentation and processing, and the Keras Functional API to build the final model. The goal is to achieve high classification accuracy by leveraging the learned features from the ResNet50 model.

## 🧮 Tools & Libraries
- Python
- Jupyter Notebook
- **TensorFlow** & **Keras**
    - `Model` (Functional API)
    - `Dense`, `GlobalAveragePooling2D`
    - **Applications:** `ResNet50`
    - **Preprocessing:** `ImageDataGenerator`, `resnet50.preprocess_input`
- **Matplotlib** (for plotting images and training history)
- **PIL** (Pillow)
- **OS** (for file/directory handling)

## 📊 Features
- Data loading and augmentation using `ImageDataGenerator`.
- Implementation of Transfer Learning using ResNet50 as a base.
- Building a custom classifier head on top of the ResNet50 base.
- Model training (`.fit()`) and compilation (`.compile()`).
- Visualization of training/validation accuracy and loss curves.

## 📁 Files
- `Code 2B.ipynb` → Main Jupyter Notebook with model implementation and training.
