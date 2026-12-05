<h1 align="center">Lab Task 07</h1>
<h3 align="center">Frequency Domain Filtering</h3>

<p align="center">
  <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Jupyter Notebook" src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white">
</p>

<p align="center">
  <img alt="Matplotlib" src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square">
  <img alt="scikit-image" src="https://img.shields.io/badge/scikit--image-F7931E?style=flat-square">
  <img alt="Course" src="https://img.shields.io/badge/Course-Digital%20Image%20Processing%20Lab-4C566A?style=flat-square">
  <img alt="Lab" src="https://img.shields.io/badge/Lab-07-5E81AC?style=flat-square">
  <img alt="Session" src="https://img.shields.io/badge/Session-2024--28%20(SE)-4A8F8F?style=flat-square">
  <img alt="Due" src="https://img.shields.io/badge/Due-11%20Dec%202026-BF616A?style=flat-square">
  <img alt="Rule checks" src="https://img.shields.io/badge/Rule%20checks-6%20of%206%20passing-2EA44F?style=flat-square">
  <img alt="Notebook status" src="https://img.shields.io/badge/Notebook-run%20top%20to%20bottom%2C%200%20errors-2EA44F?style=flat-square">
</p>

<p align="center">
  <b>Shahzad Ahmed Awan</b> &nbsp;|&nbsp; Roll No. 2024-SE-15<br>
  Department of Software Engineering, The University of Azad Jammu and Kashmir<br>
  Instructor: Engr. Fahad Nisar
</p>

---

## Overview

This lab applies frequency-domain filtering to real and synthetic images. It builds filters that were not covered in lecture (trapezoidal, exponential and raised-cosine low-pass, the box filter, the high-boost filter and the Butterworth notch-reject filter), studies filter shape, cutoff, order and ringing, verifies the convolution theorem, and removes periodic noise with a notch filter.

| | |
|---|---|
| **Course** | Digital Image Processing Lab |
| **Semester / Session** | Fifth / 2024-28 (SE) |
| **Assigned** | 04 December 2026 |
| **Due** | 11 December 2026, 11:59 PM |
| **Test images** | `camera` (512 x 512) and `coins` (303 x 384, non-square and odd height), both from scikit-image |

## Pipeline

```mermaid
flowchart LR
    A["Load image<br/>uint8"] --> B["Cast to<br/>float64"]
    B --> C["fft2 and<br/>fftshift"]
    C --> D["Multiply by H<br/>on the centred spectrum"]
    D --> E["ifftshift"]
    E --> F["ifft2<br/>keep real part"]
    F --> G["Measure min / max,<br/>overshoot, PSNR"]
    G --> H["Compare with the<br/>clean original"]
```

## Filtering rules

The notebook follows six rules throughout and ends with an automatic audit of each one.

| Rule | Requirement |
|---|---|
| **R1** | Convert every image to `float64` before any FFT |
| **R2** | Build every filter on the `fftshift`-centred spectrum |
| **R3** | Every `H` is a real array of the image shape, with its min and max printed (low-pass filters stay in 0 to 1) |
| **R4** | High-pass = 1 - low-pass, and notch-pass = 1 - notch-reject |
| **R5** | Keep the real part after every inverse FFT, and clip only for display |
| **R6** | Judge every result against the clean original, never the noisy input |

## Key results

| Check | Result |
|---|---|
| Trapezoidal low-pass ringing (camera, D0 = 30) | Result range -9.73 to 272.87; impulse-response lobe -8.14% of peak |
| Exponential order sweep n = 1, 2, 4, 8 (camera overshoot) | 0.00, 0.00, 4.60, 24.89 grey levels; ringing grows with n |
| Low-pass + high-pass | Reproduces the original to floating-point rounding (about 1e-13) |
| Raised-cosine fraction of H > 0.5 (D0 = 10, 20, 40, 80) | 0.00116, 0.00475, 0.01912, 0.07656, matching pi*D0^2/(M*N) |
| 5x5 box filter | Spatial and frequency-domain results differ only by rounding (about 1e-13); H minimum -0.2500 over 47.9% of the spectrum |
| Negative H made visible | 4-pixel stripes at H = -0.2000 come back at 20% contrast with correlation -1.0000 |
| High-boost (k = 0.5, 1, 2, 4) | Mean brightness stays 129.060726; mean gradient rises from 7.34 to 36.45 |
| Notch-reject vs band-reject ring (peaks at (28, 45)) | PSNR 23.18 dB noisy, 33.56 dB ring, 46.94 dB notch |
| Notch-pass recovery | Correlation 0.9979 with the added sine |

## What the notebook covers

| Part | Topic |
|---|---|
| 0 to 1 | Setup, the two Lab 7 helpers (`distance_grid`, `apply_filter`), the two test images and the filter definitions |
| 2 | Dry-run Exercises 1 and 2, worked by hand in markdown and confirmed by code |
| 3 to 4 | Trapezoidal, exponential and raised-cosine low-pass at D0 = 30, with both images beside their results |
| 5 and 5b | Exponential order sweep, impulse-response profiles and the step-edge ringing test |
| 6 | High-pass filters and the check that low-pass + high-pass = original |
| 7 | Raised cosine at four cutoffs, and the fraction of H > 0.5 |
| 8 | Convolution theorem with the 5x5 box filter, and what a negative H does |
| 9 | Lab Task 1: high-boost filter |
| 10 | Lab Task 2: Butterworth notch-reject, band-reject ring comparison and notch-pass recovery |
| 11 to 12 | Rule audit (R1 to R6) and a check of every number quoted in the explanations |
| 13 to 14 | Viva preparation and the coverage map of the manual |

## Repository structure

```text
.
├── 2024-SE-15-LAB07.ipynb    completed notebook
├── requirements.txt          Python packages
├── .gitignore                virtual environments and caches
└── README.md                 this file
```

## Quick start

```bash
pip install -r requirements.txt
jupyter notebook 2024-SE-15-LAB07.ipynb
```

Choose **Kernel > Restart & Run All**. Nothing in the notebook is random, so every number in the written explanations is reproduced exactly. The test images come with scikit-image, so nothing needs to be downloaded, and the notebook reads and writes no other files.

<details>
<summary><b>Tested environment</b></summary>

<br>

| Package | Version |
|---|---|
| Python | 3.12 |
| NumPy | see `requirements.txt` |
| Matplotlib | see `requirements.txt` |
| scikit-image | see `requirements.txt` |

`requirements.txt` lists `numpy`, `matplotlib`, `scikit-image` and `notebook`.

</details>
