<div align="center">

# PEP — PROPOSED ENHANCED PIPELINE

### Image Preprocessing for Hán–Nôm Woodblock OCR

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Image%20Processing-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Research](https://img.shields.io/badge/Project-Scientific%20Research-16803C?style=for-the-badge)

---

[Overview](#1-overview) •
[Architecture](#2-architecture) •
[Repository structure](#3-repository-structure) •
[Installation](#4-installation) •
[Usage](#5-usage) •
[Configuration](#6-configuration) •
[Usage](#7-processing-metadata)

</div>

---

## 1. Overview

**PEP (Proposed Enhanced Pipeline)** là pipeline tiền xử lý ảnh chuyên biệt dành cho ảnh mộc bản Hán–Nôm, hướng đến cải thiện chất lượng đầu vào phục vụ detection.

### Challenges

- Ảnh bị nghiêng hoặc xoay.
- Nền ngoài mộc bản và vật thể gây nhiễu.
- Chiếu sáng không đồng đều.
- Độ tương phản thấp.
- Vân gỗ, vết xước và nét chữ mờ.
- Nội dung bản khắc bị đối xứng gương.

### Proposed Solution

| Stage | Component          | Objective                                   |
| ----- | ------------------ | ------------------------------------------- |
| 01    | Global Deskew      | Hiệu chỉnh góc nghiêng                      |
| 02    | Crop               | Định vị và cắt vùng mộc bản                 |
| 03    | Main Preprocessing | Chuẩn hóa chiếu sáng và tăng cường chi tiết |

---

## 2. Architecture

```mermaid
flowchart TD
    A["Input Woodblock Image"] --> B

    subgraph S1["STAGE 01 — GLOBAL DESKEW"]
        B["Board Segmentation"]
        B --> C["Morphological Processing"]
        C --> D["Angle Estimation"]
        D --> E["Affine Rotation"]
    end

    E --> F

    subgraph S2["STAGE 02 — CROP"]
        F["Feature Extraction"]
        F --> G1["Texture Locator"]
        F --> G2["Color Locator"]
        F --> G3["Dark Locator"]

        G1 --> H["Adaptive Selection"]
        G2 --> H
        G3 --> H

        H --> I["Bounding Box Refinement"]
        I --> J["Original-resolution Crop"]
    end

    J --> K

    subgraph S3["STAGE 03 — MAIN PREPROCESSING"]
        subgraph GP["GP — Gaussian-based Background Estimation and Percentile Stretching"]
            K["Grayscale"]
            K --> L["Median Blur"]
            L --> M["Gaussian Background Estimation"]
            M --> N["Illumination Normalization"]
            N --> O["Percentile Stretching"]
        end

        O --> P

        subgraph CDE["CDE — Contrast and Detail Enhancement"]
            P["CLAHE"]
            P --> Q["Unsharp Masking"]
            Q --> R["White Top-hat"]
            R --> T["Percentile Stretching"]
            T --> U["Intensity Inversion"]
        end

        U --> V["Horizontal Flip"]
    end

    V --> W["Preprocessed Image"]
    W -.-> X["Downstream OCR"]

    classDef input fill:#e0e7ff,stroke:#4338ca,color:#111827
    classDef geometry fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef gp fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef cde fill:#fef3c7,stroke:#d97706,color:#111827
    classDef output fill:#ede9fe,stroke:#7c3aed,color:#111827

    class A input
    class B,C,D,E,F,G1,G2,G3,H,I,J geometry
    class K,L,M,N,O gp
    class P,Q,R,T,U,V cde
    class W,X output
```

$$
I_{out} =
F_{flip}\circ
F_{CDE}\circ
F_{GP}\circ
F_{crop}\circ
F_{deskew}(I_{in})
$$

---

## 3. Repository Structure

```text
woodblock-tools/
│
├── peppreprocess/
│   ├── main.py
│   │
│   ├── step_01/
│   │   └── global_deskew.py
│   │
│   ├── step_02/
│   │   └── crop_images.py
│   │
│   └── step_03/
│       └── preprocess.py
│
├── preprocess.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 4. Installation

### Requirements

- Python 3.10+
- Git
- OpenCV
- NumPy
- Pillow

### Clone repository

```powershell
git clone https://github.com/mocbanorg/woodblock-tools.git
cd woodblock-tools
```

### Create virtual environment

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### Install dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Minimal dependencies for PEP:

```powershell
pip install numpy opencv-python pillow
```

---

## 5. Usage

### 5.1. Prepare dataset

```text
datasets/
├── collection_01/
│   ├── image_001.jpg
│   └── image_002.jpg
└── collection_02/
    └── image_003.png
```

Supported formats: JPG, JPEG, PNG, BMP, TIFF and WEBP.

### 5.2. Run PEP

```powershell
python preprocess.py
```

Custom configuration:

```powershell
python preprocess.py `
    --input datasets `
    --output results `
    --csv results/processing_results.csv `
    --mode full `
    --step 1 1 1
```

### 5.3. CLI Arguments

| Argument   | Description           | Default                          |
| ---------- | --------------------- | -------------------------------- |
| `--input`  | Input directory       | `datasets`                       |
| `--output` | Output directory      | `results`                        |
| `--csv`    | Metadata CSV          | `results/processing_results.csv` |
| `--mode`   | Enhancement mode      | `full`                           |
| `--step`   | Enable/disable stages | `1 1 1`                          |

### 5.4. Enhancement Modes

| Mode       | GP  | CDE | Flip\* |
| ---------- | :-: | :-: | :----: |
| `full`     |  ✓  |  ✓  |   ✓    |
| `gp_only`  |  ✓  |  —  |   ✓    |
| `cde_only` |  —  |  ✓  |   ✓    |
| `none`     |  —  |  —  |   ✓    |

_Flip được thực hiện khi Stage 03 được bật và `flip=True`._

### 5.5. Stage Configuration

| `--step` | Deskew | Crop | Preprocess |
| -------- | :----: | :--: | :--------: |
| `1 1 1`  |   ✓    |  ✓   |     ✓      |
| `0 1 1`  |   —    |  ✓   |     ✓      |
| `1 0 1`  |   ✓    |  —   |     ✓      |
| `1 1 0`  |   ✓    |  ✓   |     —      |
| `1 0 0`  |   ✓    |  —   |     —      |
| `0 1 0`  |   —    |  ✓   |     —      |
| `0 0 1`  |   —    |  —   |     ✓      |
| `0 0 0`  |   —    |  —   |     —      |

Example:

```powershell
# Full PEP
python preprocess.py --mode full --step 1 1 1

# GP Only
python preprocess.py --mode gp_only --step 1 1 1

# CDE Only
python preprocess.py --mode cde_only --step 1 1 1

# Crop Only
python preprocess.py --step 0 1 0
```

> Sử dụng thư mục output và CSV riêng cho từng cấu hình để tránh ghi đè dữ liệu.

---

## 6. Configuration

Pipeline parameters are defined in `peppreprocess/main.py`.

```python
parameters = {
    # Global Deskew
    "threshold_deskew": 170,
    "kernel_size": 15,
    "connectivity": 8,
    "min_angle": 0.3,

    # Crop
    "max_side": 1500,
    "mask_background": False,
    "perspective_rectified": False,

    # GP
    "kernel_size_median_blur": 3,
    "scale": 180.0,
    "low_percentile_stretch_illum": 0.7,
    "high_percentile_stretch_illum": 99.3,

    # CDE
    "minimum": 15,
    "maximum": 71,
    "low_percentile_stretch_tophat": 0.5,
    "high_percentile_stretch_tophat": 99.5,

    # Orientation
    "flip": True,
}
```

---

## 7. Processing Metadata

```mermaid
flowchart TD
    A["Input"] --> B["Deskew"]
    B --> C["Crop"]
    C --> D["Enhancement"]
    D --> E["Flip"]
    E --> F["Output"]

    B -.-> G["Affine Matrix"]
    C -.-> H["Bounding Box / Perspective"]
    E -.-> I["Flip Information"]

    G --> J["Metadata CSV"]
    H --> J
    I --> J
```

| Metadata      | Description                                 |
| ------------- | ------------------------------------------- |
| Geometry      | Affine matrix, crop box, perspective matrix |
| Orientation   | Deskew angle và horizontal flip             |
| Dimensions    | Kích thước đầu vào và đầu ra                |
| Localization  | Crop method và heuristic confidence         |
| Configuration | Tham số xử lý dạng JSON                     |
| Status        | Trạng thái và lỗi từng bước                 |

Metadata hỗ trợ truy vết quá trình xử lý và ánh xạ tọa độ về ảnh gốc.

---

## 8. Key Features

- **Domain-specific:** Chuyên biệt cho ảnh mộc bản Hán–Nôm.
- **Modular:** Các giai đoạn hoạt động độc lập.
- **Adaptive:** Định vị và điều chỉnh kernel thích nghi.
- **Geometry-aware:** Lưu metadata biến đổi hình học.
- **Batch Processing:** Xử lý ảnh hàng loạt.
- **Resumable:** Hỗ trợ tiếp tục phiên xử lý.
- **Configurable:** Hỗ trợ Ablation Study.
- **Lightweight:** Không yêu cầu huấn luyện mô hình hoặc GPU.
- **Model-independent:** Có thể tích hợp với nhiều hệ thống OCR.

---
