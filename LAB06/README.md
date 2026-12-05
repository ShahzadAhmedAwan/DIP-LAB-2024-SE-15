<h1 align="center">Lab Task 06</h1>
<h3 align="center">Discrete Fourier Transform and Spectrum Analysis</h3>

<p align="center">
  <img alt="Python 3.12" src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Jupyter Notebook" src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-2.5.4-013243?style=for-the-badge&logo=numpy&logoColor=white">
</p>

<p align="center">
  <img alt="Matplotlib" src="https://img.shields.io/badge/Matplotlib-3.11.2-11557C?style=flat-square">
  <img alt="scikit-image" src="https://img.shields.io/badge/scikit--image-0.26.0-F7931E?style=flat-square">
  <img alt="Course" src="https://img.shields.io/badge/Course-Digital%20Image%20Processing%20Lab-4C566A?style=flat-square">
  <img alt="Lab" src="https://img.shields.io/badge/Lab-06-5E81AC?style=flat-square">
  <img alt="Session" src="https://img.shields.io/badge/Session-2024--28%20(SE)-4A8F8F?style=flat-square">
  <img alt="Due" src="https://img.shields.io/badge/Due-05%20Dec%202026-BF616A?style=flat-square">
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

This lab computes and interprets the 2D discrete Fourier transform of real and synthetic images. It extracts magnitude and phase, centres and displays the spectrum correctly, relates spectral peaks to spatial frequency and direction, and shows that the inverse transform rebuilds the original image.

| | |
|---|---|
| **Course** | Digital Image Processing Lab |
| **Semester / Session** | Fifth / 2024-28 (SE) |
| **Assigned** | 27 November 2026 |
| **Due** | 05 December 2026, 11:59 PM |
| **Test images** | `camera` (512 x 512) and `coins` (303 x 384), both from scikit-image |

## Pipeline

```mermaid
flowchart LR
    A["Load image<br/>uint8"] --> B["Cast to<br/>float64"]
    B --> C["fft2"]
    C --> D["Check F[0, 0]<br/>against sum and mean"]
    C --> E["np.abs and np.angle<br/>magnitude and phase"]
    E --> F["fftshift"]
    F --> G["log1p<br/>display"]
    F --> H["Peak distance<br/>and angle"]
    F --> I["Energy inside<br/>a circle"]
    F --> J["ifftshift"]
    J --> K["ifft2<br/>keep real part"]
    K --> L["Compare with<br/>the original"]
```

## Transform rules

The notebook follows six rules throughout and ends with an automatic check of each one.

| Rule | Requirement |
|---|---|
| **R1** | Cast every image to `float64` before any FFT work |
| **R2** | `F[0, 0].real` equals `img.sum()`, and divided by `img.size` equals `img.mean()` |
| **R3** | Spectra are shifted before display and measurement; `ifftshift` is applied before every inverse transform |
| **R4** | Every magnitude spectrum is shown as `log1p(|F|)` of a shifted array |
| **R5** | After inversion, keep the real part only and confirm the imaginary part is rounding error |
| **R6** | The measured peak distance and angle of each stripe image match its chosen (u, v) |

## Key results

| Check | Result |
|---|---|
| DC term `F[0, 0]` equals the pixel sum | Camera 33,832,495 and coins 11,269,333, both exact |
| Stripe peaks (4 test images) | Distance, angle and height all match the chosen (u, v) |
| Energy inside a circle of radius 10 | Camera 96.84% and coins 92.90% of the total |
| Reconstruction error with `ifftshift` | About 1e-13 for both images |
| Reconstruction with `ifftshift` skipped | Checkerboard of sign flips on the camera image; not a clean flip on the odd-sized coins image |

## What the notebook covers

| Part | Topic |
|---|---|
| 1 to 3 | Helper functions, loading the test images, forward 2D FFT and the DC-term check against the pixel sum and mean |
| 4 and 6 | The two dry-run exercises, worked by hand and confirmed by code |
| 5 | Magnitude and phase, with ranges in radians and degrees |
| 6 | `fftshift` and the log-scaled spectrum grid for the real images |
| 7 | Synthetic stripe images, with peak distance and angle read back from the spectrum |
| 8 | Energy concentration inside circles around the centre of the spectrum |
| 9 | Inverse FFT reconstruction, and what happens when `ifftshift` is skipped |
| 10 to 12 | Written answers, viva preparation and the rule compliance checks |

## Repository structure

```text
.
├── 2024-SE-15-LAB06.ipynb    completed notebook
├── requirements.txt          Python packages
├── .gitignore                virtual environments and caches
└── README.md                 this file
```

## Quick start

```bash
pip install -r requirements.txt
jupyter notebook 2024-SE-15-LAB06.ipynb
```

Choose **Kernel > Restart & Run All**. The run takes only a few seconds. The test images come with scikit-image, so nothing needs to be downloaded, and the notebook reads and writes no other files.

<details>
<summary><b>Tested environment</b></summary>

<br>

| Package | Version |
|---|---|
| Python | 3.12 |
| NumPy | 2.5.4 |
| Matplotlib | 3.11.2 |
| scikit-image | 0.26.0 |

These are the versions recorded in the notebook's saved output.

</details>