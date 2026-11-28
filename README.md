# TEM Analyzer App — Automated Nanoscale Metrology & Inspection

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy&logoColor=white)
![Repo Status](https://img.shields.io/badge/Repository-Public%20Architecture%20%26%20Demo-2ea44f)

An automated computer-vision and metrology desktop application built in **Python** and **OpenCV** to detect, segment, and quantify crystalline nanostructures from Transmission Electron Microscopy (TEM) micrographs.

---

## 2-Minute Application Walkthrough

> **Replace this block after uploading your video via Step 2 below:**  
> Drag and drop your compressed `.mp4` file directly into the GitHub `README.md` editor here to embed an inline playable video, or link an unlisted YouTube walkthrough:
>
> [![Watch the 2-Minute Demo](https://img.shields.io/badge/▶%20Watch%202--Minute%20Demo-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)]
(https://www.youtube.com/watch?v=Eu2ylCLu5y8)

---

## Engineering Problem & Solution

Manual analysis of high-resolution TEM micrographs is slow, operator-dependent, and prone to boundary bias when evaluating densely packed nanoscale features. **TEM Analyzer App** replaces manual measurement with a deterministic, automated inspection pipeline:

* **Throughput:** Processes micrographs and exports full statistical distributions in seconds rather than hours of manual annotation.
* **Repeatability:** Eliminates subjective thresholding by applying standardized frequency-domain and spatial segmentation parameters across image batches.
* **Actionable Metrology:** Converts raw grayscale microscopy data into structured engineering metrics (equivalent diameters, aspect ratios, crystalline area fractions, and spatial distributions).

---

## Core Technical Capabilities

1. **Crystallographic Orientation & Confidence Heatmaps**
   * Applies sliding-window **2D Fast Fourier Transform (FFT)** peak detection and empirical lattice-fringe scoring to distinguish crystalline domains from amorphous matrices.
   * Generates spatial confidence heatmaps highlighting crystal orientation and local structural order.
2. **Automated Boundary & Island Segmentation**
   * Combines confidence-heatmap thresholding, morphological filtering, and edge/contour detection (alongside graph-based homogeneity clustering) to isolate individual nanodot boundaries without manual tracing.
3. **Dimensional & Statistical Metrology**
   * Computes pixel-calibrated island areas ($\text{nm}^2$), equivalent circular diameters ($\text{nm}$), major/minor fitted ellipse axes, and area-precision size bins.
   * Automatically generates publication- and SPC-ready size distribution histograms and exports tabular summaries (`.csv` / `.xlsx`).

---

## Software Architecture

The application follows a modular **Model-View-Controller (MVC)** design to separate core image-processing algorithms from GUI event handling and batch execution:

```text
TEM_Analyzer_App/
├── models/                  # Core computer vision, FFT peak analysis, clustering, and metrology math
├── controllers/             # Pipeline orchestration, calibration scaling, and batch export workflows
├── views/                   # Interactive GUI for parameter tuning, ROI selection, and heatmap overlays
├── assets/                  # Sanitized sample outputs and pipeline diagrams
└── main.py                  # Application entry point
```

### Processing Pipeline

| Stage | Operation | Key Libraries |
| :--- | :--- | :--- |
| **1. Preprocessing & Calibration** | Scale-bar calibration ($\text{nm/px}$), noise suppression, contrast normalization | `OpenCV`, `NumPy` |
| **2. Frequency & Feature Analysis** | Local 2D FFT peak extraction & empirical crystallinity confidence mapping | `NumPy`, `SciPy` |
| **3. Segmentation** | Threshold binarization, contour/edge detection, and region clustering | `OpenCV` |
| **4. Metrology & Reporting** | Equivalent diameter/ellipse fitting, size binning, and CSV/plot generation | `Pandas`, `Matplotlib` |

---

## Repository Scope & Code Walkthrough

To protect unpublished experimental datasets and ongoing peer-reviewed research manuscripts, the core production codebase and raw laboratory micrographs are maintained in a private repository.

* **Included here:** System architecture overview, processing pipeline documentation, and the 2-minute live software demonstration.
* **Technical Interviews:** A complete live code walkthrough (covering `models/` algorithm design, OpenCV optimization, and edge-case handling) is available upon request during technical interviews.

---

## Author

**Abbhiraj Singh** — M.Eng. Candidate in Nanomechatronics Engineering, Kyoto University of Advanced Science  
[LinkedIn](https://www.linkedin.com/in/abbhiraj-singh04) | [Email](mailto:abbhiraj04@gmail.com)
