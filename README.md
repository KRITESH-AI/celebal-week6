# celebal-week6
# Denoising Autoencoder on MNIST

## Project Overview

This project implements a **Convolutional Denoising Autoencoder** using the **MNIST handwritten digit dataset**. The objective is to train a deep learning model capable of reconstructing clean handwritten digit images from artificially corrupted (noisy) images.

The project was developed as part of the **Celebal Technologies Week 6 Assessment**.

---

## Objectives

* Load and preprocess the MNIST dataset.
* Add artificial Gaussian noise to create noisy input images.
* Design and implement a Convolutional Denoising Autoencoder.
* Train the model using noisy images as input and clean images as targets.
* Reconstruct denoised images from noisy inputs.
* Evaluate the model using quantitative metrics and visual comparisons.

---

## Dataset

**Dataset:** MNIST Handwritten Digits

* Training Images: **60,000**
* Testing Images: **10,000**
* Image Size: **28 × 28**
* Number of Classes: **10 (Digits 0–9)**

Dataset used:
https://www.kaggle.com/datasets/awsaf49/mnist-dataset

---

## Project Workflow

1. Data Loading and Preprocessing
2. Dataset Exploration
3. Sample Image Visualization
4. Gaussian Noise Generation
5. Building the CNN Denoising Autoencoder
6. Model Training
7. Validation
8. Loss Curve Visualization
9. Image Reconstruction
10. Performance Evaluation
11. Observations and Conclusion

---

## Model Architecture

### Encoder

* Conv2D (1 → 32)
* ReLU
* MaxPooling
* Conv2D (32 → 64)
* ReLU
* MaxPooling

### Decoder

* ConvTranspose2D (64 → 32)
* ReLU
* ConvTranspose2D (32 → 1)
* Sigmoid

The encoder compresses the noisy input image into a latent representation, while the decoder reconstructs the corresponding clean image.

---

## Training Configuration

| Parameter     | Value                    |
| ------------- | ------------------------ |
| Optimizer     | Adam                     |
| Loss Function | Mean Squared Error (MSE) |
| Learning Rate | 0.001                    |
| Batch Size    | 128                      |
| Epochs        | 20                       |
| Noise Type    | Gaussian Noise           |
| Noise Factor  | 0.4                      |

---

## Evaluation Metrics

The model performance was evaluated using:

* Mean Squared Error (MSE)
* Peak Signal-to-Noise Ratio (PSNR)
* Structural Similarity Index Measure (SSIM)

### Final Results

| Metric                |        Value |
| --------------------- | -----------: |
| Final Training Loss   | **0.008934** |
| Final Validation Loss | **0.008787** |
| SSIM                  |   **0.9149** |

> *MSE and PSNR values may vary slightly depending on random initialization and hardware.*

---

## Sample Results

The notebook visualizes:

* Original Images
* Noisy Images
* Denoised (Reconstructed) Images

These comparisons demonstrate that the autoencoder effectively removes Gaussian noise while preserving the structure of handwritten digits.

---

## Project Structure

```text
├── Denoising_Autoencoder_MNIST.ipynb
├── README.md
└── denoising_autoencoder.pth   (optional)
```

---

## Libraries Used

* Python
* PyTorch
* Torchvision
* NumPy
* Matplotlib
* scikit-image

---

## Key Learnings

* Image preprocessing using PyTorch
* Gaussian noise generation
* Convolutional Autoencoders
* Encoder–Decoder architectures
* Image reconstruction
* Model evaluation using MSE, PSNR, and SSIM
* Deep learning workflow for image denoising

---


## Conclusion

A Convolutional Denoising Autoencoder was successfully developed to reconstruct clean MNIST handwritten digit images from noisy inputs. The model demonstrated stable training, low reconstruction error, and high structural similarity between reconstructed and original images. This project highlights the effectiveness of convolutional autoencoders for image denoising and provides a foundation for more advanced image restoration tasks.

---


