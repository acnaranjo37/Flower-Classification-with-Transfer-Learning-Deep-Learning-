# Flower Classification with CNNs & Transfer Learning

This repository contains a comparative study of Deep Learning architectures for image classification tasks. The project implements and benchmarks three different approaches to classify images from the **Flowers Dataset** (5 classes), ranging from custom Convolutional Neural Networks (CNNs) to state-of-the-art Transfer Learning models.

## Project Overview
The goal of this project is to explore how different Deep Learning strategies impact model performance in Computer Vision. We progressed from training a baseline model from scratch to implementing a production-ready solution using pre-trained networks.

## Key Architectures Implemented
1.  **Baseline Custom CNN:** A standard convolutional network trained from scratch to establish a performance baseline.
2.  **Improved CNN (Regularized):** Enhanced version of the baseline including **Dropout** and **Batch Normalization** to reduce overfitting.
3.  **Transfer Learning (ResNet50):** Leveraged a pre-trained **ResNet50** model (trained on ImageNet). We fine-tuned the final layers to adapt the powerful feature extractors to our specific 5-class flower problem, achieving the highest accuracy.

## Tech Stack
* **Deep Learning:** TensorFlow, Keras (Functional & Sequential APIs).
* **Computer Vision:** Data Augmentation (`ImageDataGenerator`), Image Preprocessing.
* **Analysis:** Matplotlib (for training curves: Accuracy vs. Loss), Confusion Matrices.

## Key Techniques
* **Data Augmentation:** Applied random transformations (rotation, zoom, flips) to the training set to improve model generalization.
* **Transfer Learning:** Used weights from ImageNet to drastically reduce training time and improve accuracy on a small dataset.
* **Model Checkpointing:** Implemented callbacks to save the best model weights during training.

## Contributors
This project was developed collaboratively by:
* **Adrián Campos Naranjo**
* **José Fornés Jiménez**

---
*Note: This project demonstrates proficiency in building, training, and optimizing Neural Networks using modern TensorFlow/Keras workflows.*
