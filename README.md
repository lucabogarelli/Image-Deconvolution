# Mathematical Imaging and Signal Processing: Tikhonov Regularization

## Context & Objective
This project focuses on image restoration by comparing two different deconvolution techniques: **L2-based Tikhonov regularization** and **H1-based Tikhonov regularization**. The goal is to take an image corrupted by blur and noise, apply both regularization methods to restore it, and evaluate their comparative performance.

## Image Preprocessing
Before applying the corruption and restoration steps, the input image undergoes several preprocessing stages:
* **Grayscale Conversion:** The original RGB image tensor is converted to a 2D grayscale matrix using appropriate luminance weights.
* **Resizing:** The image is resized using linear interpolation (`ndimage.zoom`) so that its shortest dimension is exactly 256 pixels.
* **Cropping:** A center-crop is applied to achieve a final uniform dimension of 256 x 256 pixels.

## Methodology & Design Choices
The restoration pipeline is built upon the following design choices:
1. **Image Corruption:** The ground-truth image is artificially degraded using a **Gaussian blur** ($\sigma = 1$) followed by additive **Gaussian noise** ($\sigma = 0.01$).
2. **Deconvolution:** Both L2 and H1 Tikhonov regularizations are implemented to deblur and denoise the image. 
3. **Parameter Tuning:** The regularization parameter $\mu$ is fine-tuned by testing 20 different values extracted from a log-space.
4. **Evaluation Metric:** The **Peak Signal-to-Noise Ratio (PSNR)** is used to objectively evaluate the quality of the restored images and to select the optimal $\mu$ for each method.

## Results & Conclusions
The project successfully implements both regularizations and visualizes the best results alongside a log-scaled plot of PSNR vs. $\mu$. The main observations are:
* **L2 Regularization:** By penalizing only the energy of the image, L2 tends to oversmooth structural edges.
* **H1 Regularization:** By penalizing both the energy and the gradient of the image, H1 manages to preserve edge structures much better.
* **Performance:** H1 regularization generally outperformed L2 regularization in terms of visual sharpness and edge preservation. Peak PSNR values reached around *30 dB* for the specific noise/blur parameters used.
* **Tuning Importance:** The optimal $\mu$ values differed slightly between the L2 and H1 methods, highlighting the necessity of proper parameter tuning. 

Both methods proved effective at deblurring and denoising, with H1 holding a slight edge over L2.

## Requirements
* `numpy`
* `matplotlib`
* `scipy` (specifically `scipy.ndimage`)
