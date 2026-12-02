<div align="center">

# PEP — PROPOSED ENHANCED PIPELINE

### Image Preprocessing for Hán–Nôm Woodblock Text Detection

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Image%20Processing-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Research](https://img.shields.io/badge/Research-Text%20Detection-16803C?style=for-the-badge)

**Tiền xử lý ảnh mộc bản Hán–Nôm phục vụ trực tiếp bài toán phát hiện vùng văn bản.**

[Overview](#1-overview) · [Architecture](#2-architecture) · [Experimental Results](#3-experimental-results) · [Ablation Study](#4-ablation-study) · [Installation](#6-installation) · [Usage](#7-usage)

</div>

---

## 1. Overview

**PEP (Proposed Enhanced Pipeline)** là quy trình tiền xử lý chuyên biệt cho ảnh mộc bản Hán–Nôm, giúp chuẩn hóa hình học, giảm ảnh hưởng của nền và chiếu sáng, đồng thời tăng cường cấu trúc nét khắc để phục vụ **Text Detection**.

| Stage | Component | Objective |
|---|---|---|
| 01 | Global Deskew | Hiệu chỉnh góc nghiêng toàn cục |
| 02 | Crop | Định vị và cắt vùng mộc bản |
| 03 | Main Preprocessing (GP + CDE) | Chuẩn hóa chiếu sáng và tăng tương phản cục bộ |

PEP không phải detector; mô hình **PP-OCRv6 Medium Detection** được sử dụng để đánh giá hiệu quả đầu vào sau tiền xử lý. Nhận dạng nội dung ký tự không thuộc phạm vi đánh giá này.

## 2. Architecture

![PEP architecture](assets/pep_architecture.png)

**Luồng xử lý đầy đủ:**

```text
Original image
    |
    v
[01] Global Deskew
    |
    v
[02] Crop
    |
    v
[03] Main Preprocessing
    |   GP: Grayscale -> Median Blur -> GBE
    |       -> Illumination Normalization -> Percentile Stretching
    |       v
    |   CDE: CLAHE -> Unsharp Masking -> White Top-hat
    |        -> Percentile Stretching -> Intensity Inversion
    |        v
    |   Horizontal Flip
    v
Preprocessed image
    |
    v
Text Detection (downstream)
```

### 2.1. Global Deskew

Ngưỡng hóa ảnh xám, Closing/Opening, chọn thành phần liên thông lớn nhất, tìm contour ngoài và ước lượng góc bằng `minAreaRect`. Xoay affine với canvas mở rộng; bỏ qua góc nhỏ hơn 0.3° về trị tuyệt đối.

### 2.2. Crop

Định vị vùng mộc bản trên ảnh thu nhỏ bằng ba chiến lược, tinh chỉnh bounding box theo biên và cắt tại độ phân giải gốc.

| Locator | Feature |
|---|---|
| Texture | Sobel gradient và mật độ texture |
| Color | Khoảng cách màu LAB so với nền biên |
| Dark | Chênh lệch độ sáng giữa mộc bản và nền |

### 2.3. GP — Gaussian-based Background Estimation and Percentile Stretching

Ước lượng nền bằng **GBE (Gaussian-based Background Estimation)**, chia ảnh cho nền ước lượng để chuẩn hóa chiếu sáng, sau đó kéo giãn tương phản theo phân vị.

```text
B = GaussianBlur(I_median)
I_normalized = clip(180 * I_median / max(B, 1), 0, 255)
GP = PercentileStretch(I_normalized, 0.7, 99.3)
```

### 2.4. CDE — Contrast and Detail Enhancement

CLAHE và Unsharp Masking tăng tương phản cục bộ và chi tiết. White Top-hat trích xuất cấu trúc sáng, sau đó kéo giãn phân vị và đảo cường độ.

```text
Enhanced = Unsharp(CLAHE(GP))
Detail = Enhanced - Opening(Enhanced, K)
CDE = 255 - PercentileStretch(Detail, 0.5, 99.5)
```

Kernel ellipse thích nghi theo kích thước ảnh: `odd(clip(0.013 * min(H, W), 15, 71))`. Horizontal Flip được áp dụng theo cấu hình ở cuối Stage 03, không phải cơ chế tự nhận biết hướng chữ.

---

## 3. Experimental Results

<div align="center">

**84.5237% mIoU (All) · 88.3828% mIoU (Text only) · +4.9448 pp vs. ICICPE-2026 (All)**

</div>

### 3.1. Experimental Setup

| Dataset | Validation | Test | Test có chữ | GT rỗng |
|---|---:|---:|---:|---:|
| Đại Nam thực lục | 0 | 394 | 394 | 0 |
| Tế Xuyên | 198 | 529 | 464 | 65 |
| BTHN | 203 | 1,427 | 1,343 | 84 |
| **Total** | **401** | **2,350** | **2,201** | **149** |

- Detector cố định: **PP-OCRv6 Medium Detection**.
- Validation dùng để lựa chọn cấu hình; test dùng để đánh giá cuối cùng.
- Đối chứng: Raw (không tiền xử lý), ICICPE-2026 và PEP.
- Ground truth: vùng văn bản dạng polygon tứ giác; so sánh trên hệ tọa độ ảnh gốc.
- Chỉ số theo diện tích vùng dự đoán và ground truth, tổng hợp trung bình theo ảnh: mIoU, Precision, Recall, F1-score, FDR. FDR càng thấp càng tốt; các chỉ số còn lại càng cao càng tốt.

Nguồn số liệu: [`evaluation_summary.csv`](assets/evaluation_summary.csv). Tất cả giá trị trong các bảng dưới đây có đơn vị **%**, giữ 4 chữ số thập phân. BTHN tương ứng với `tonghop` trong CSV.

### 3.2. All Test Images (2,350 images)

![mIoU on all images](assets/miou_all.png)

#### Toàn tập (2,350 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| Raw | 66.6599 | 70.8848 | 81.9611 | 72.6122 | 29.1152 |
| ICICPE-2026 | 79.5789 | 86.2885 | 89.5971 | 85.1891 | 13.7115 |
| **PEP** | **84.5237** | **88.8070** | **93.8865** | **88.2341** | **11.1930** |

#### Đại Nam thực lục (394 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| Raw | 76.4295 | 78.8222 | 94.2343 | 85.5147 | 21.1778 |
| ICICPE-2026 | **86.6533** | **92.7674** | 93.0832 | **92.7937** | **7.2326** |
| **PEP** | 85.0764 | 89.6586 | **94.4932** | 91.8984 | 10.3414 |

#### Tế Xuyên (529 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| Raw | 33.8394 | 36.8129 | 52.0165 | 37.4495 | 63.1871 |
| ICICPE-2026 | 65.6412 | 71.2519 | 85.5795 | 71.2461 | 28.7481 |
| **PEP** | **74.3598** | **80.9006** | **90.9424** | **77.9934** | **19.0994** |

#### BTHN (1,427 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| Raw | 76.1293 | 81.3239 | 89.6731 | 82.0848 | 18.6761 |
| ICICPE-2026 | 82.7925 | 90.0739 | 90.1239 | 88.2583 | 9.9261 |
| **PEP** | **88.1389** | **91.5029** | **94.8104** | **91.0187** | **8.4971** |

**Nhận xét:** PEP đạt mIoU cao nhất toàn tập, tăng **17.8638 điểm phần trăm** so với Raw và **4.9448 điểm phần trăm** so với ICICPE-2026. Trên Đại Nam thực lục, ICICPE-2026 vẫn dẫn trước PEP về mIoU (1.5769 điểm phần trăm); PEP đạt Recall cao hơn.

### 3.3. Text-containing Images (2,201 images)

![mIoU on text-containing images](assets/miou_text.png)

#### Toàn tập (2,201 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| Raw | 71.1725 | 75.6834 | 80.7854 | 77.5278 | 24.3166 |
| ICICPE-2026 | 82.3310 | 89.4948 | 88.9383 | 88.3209 | 10.5052 |
| **PEP** | **88.3828** | **92.9562** | **93.4726** | **92.3444** | **7.0438** |

#### Đại Nam thực lục (394 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| Raw | 76.4295 | 78.8222 | 94.2343 | 85.5147 | 21.1778 |
| ICICPE-2026 | **86.6533** | **92.7674** | 93.0832 | **92.7937** | **7.2326** |
| **PEP** | 85.0764 | 89.6586 | **94.4932** | 91.8984 | 10.3414 |

#### Tế Xuyên (464 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| Raw | 38.5798 | 41.9699 | 45.2947 | 42.6957 | 58.0301 |
| ICICPE-2026 | 74.4056 | 80.8023 | 83.5594 | 80.7956 | 19.1977 |
| **PEP** | **84.1300** | **91.5871** | **89.6736** | **88.2726** | **8.4129** |

#### BTHN (1,343 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| Raw | 80.8909 | 86.4104 | 89.1017 | 87.2189 | 13.5896 |
| ICICPE-2026 | 83.8011 | 91.5379 | 89.5807 | 89.6087 | 8.4621 |
| **PEP** | **90.8222** | **94.3966** | **94.4858** | **93.8821** | **5.6034** |

**Nhận xét:** PEP đạt **88.3828% mIoU**, tăng **6.0518 điểm phần trăm** so với ICICPE-2026 và **17.2103 điểm phần trăm** so với Raw. Cải thiện rõ nhất so với Raw tại Tế Xuyên (+45.5502 điểm phần trăm). Không dùng kết quả trên ảnh có chữ thay thế kết quả toàn tập.

---

## 4. Ablation Study

Đánh giá ảnh hưởng khi loại bỏ từng thành phần khỏi PEP trên toàn bộ 2,350 ảnh test.

| Variant | Configuration |
|---|---|
| PEP w/o Global Deskew | `--step 0 1 1 --mode full` |
| PEP w/o Crop | `--step 1 0 1 --mode full` |
| PEP w/o Main Preprocess | Bỏ cả GP và CDE (`--step 1 1 1 --mode none`) |
| PEP w/o GP | `--step 1 1 1 --mode cde_only` |
| PEP w/o CDE | `--step 1 1 1 --mode gp_only` |

Phép lật ngang được giữ theo cấu hình Stage 03. Nhãn biến thể được ánh xạ từ CSV theo báo cáo nghiên cứu; các lệnh trên biểu diễn thiết lập logic, không thay thế log thực nghiệm.

![Ablation mIoU reduction](assets/ablation.png)

### Toàn tập (2,350 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| **PEP** | **84.5237** | **88.8070** | **93.8865** | **88.2341** | **11.1930** |
| PEP w/o Global Deskew | 83.5029 | 88.3329 | 93.2953 | 87.8124 | 11.6671 |
| PEP w/o GP | 81.7980 | 86.2544 | 93.2408 | 86.6862 | 13.7456 |
| PEP w/o CDE | 80.3574 | 87.5934 | 90.2397 | 85.4925 | 12.4066 |
| PEP w/o Main Preprocess | 75.8284 | 82.6109 | 86.2641 | 80.7209 | 17.3891 |
| PEP w/o Crop | 75.1989 | 80.6810 | 91.2187 | 81.6935 | 19.3190 |

### Đại Nam thực lục (394 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| **PEP** | 85.0764 | 89.6586 | 94.4932 | 91.8984 | 10.3414 |
| PEP w/o Global Deskew | 84.7994 | 89.2880 | 94.5569 | 91.7389 | 10.7120 |
| PEP w/o GP | 87.6673 | 91.4412 | **95.6382** | 93.3811 | 8.5588 |
| PEP w/o CDE | 84.8937 | 89.9034 | 93.9947 | 91.7909 | 10.0966 |
| PEP w/o Main Preprocess | **88.0029** | **94.0947** | 93.2734 | **93.5586** | **5.9053** |
| PEP w/o Crop | 83.2484 | 88.3093 | 93.7418 | 90.7742 | 11.6907 |

### Tế Xuyên (529 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| **PEP** | **74.3598** | 80.9006 | 90.9424 | 77.9934 | 19.0994 |
| PEP w/o Global Deskew | 74.2834 | **81.1789** | 90.7085 | **78.0973** | **18.8211** |
| PEP w/o GP | 72.1074 | 76.5250 | **91.1771** | 76.8324 | 23.4750 |
| PEP w/o CDE | 63.7751 | 77.5006 | 81.1211 | 69.9345 | 22.4994 |
| PEP w/o Main Preprocess | 50.1577 | 59.4229 | 66.2992 | 53.8984 | 40.5771 |
| PEP w/o Crop | 61.1832 | 71.0330 | 84.2887 | 68.0863 | 28.9670 |

### BTHN (1,427 ảnh)

| Method | mIoU ↑ | Precision ↑ | Recall ↑ | F1 ↑ | FDR ↓ |
|---|---:|---:|---:|---:|---:|
| **PEP** | **88.1389** | **91.5029** | **94.8104** | **91.0187** | **8.4971** |
| PEP w/o Global Deskew | 86.5627 | 90.7212 | 93.9059 | 90.3297 | 9.2788 |
| PEP w/o GP | 83.7698 | 88.4290 | 93.3439 | 88.4906 | 11.5710 |
| PEP w/o CDE | 85.2521 | 90.6971 | 92.5832 | 89.5209 | 9.3029 |
| PEP w/o Main Preprocess | 81.9833 | 88.0362 | 91.7299 | 87.1196 | 11.9638 |
| PEP w/o Crop | 78.1721 | 82.1514 | 93.0910 | 84.2305 | 17.8486 |

### Key Findings

| Removed component | mIoU after removal | Drop vs. PEP (pp) |
|---|---:|---:|
| Bỏ Global Deskew | 83.5029% | 1.0208 |
| Bỏ GP | 81.7980% | 2.7257 |
| Bỏ CDE | 80.3574% | 4.1663 |
| Bỏ GP và CDE | 75.8284% | 8.6953 |
| Bỏ Crop | 75.1989% | 9.3248 |

- **Crop** và **Main Preprocessing** tạo mức suy giảm mIoU lớn nhất khi bị loại bỏ trên toàn tập.
- GP và CDE bổ trợ cho nhau, nhưng mức đóng góp không cộng tuyến tính.
- Đại Nam thực lục đạt mIoU cao hơn khi bỏ cả GP/CDE (88.0029%); PEP không tối ưu cho mọi nguồn ảnh.
- CSV chỉ chứa kết quả tổng hợp, chưa đủ để suy ra tỷ lệ false positive ở cấp ảnh GT rỗng, kiểm định thống kê hoặc độ chính xác nhận dạng ký tự.

---

## 5. Repository Structure

```text
woodblock-tools/
├── peppreprocess/
│   ├── main.py
│   ├── step_01/global_deskew.py
│   ├── step_02/crop_images.py
│   └── step_03/preprocess.py
├── preprocess.py
├── requirements.txt
├── assets/                     # README diagrams and evaluation CSV
└── README.md
```

## 6. Installation

Python 3.10+ (chọn phiên bản tương thích với dependencies), Git, NumPy, OpenCV, Pillow.

```powershell
git clone https://github.com/mocbanorg/woodblock-tools.git
cd woodblock-tools
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Minimal dependencies for PEP:

```powershell
pip install numpy opencv-python pillow
```

## 7. Usage

Đặt ảnh vào `datasets/`. Pipeline tìm ảnh đệ quy, hỗ trợ JPG, JPEG, PNG, BMP, TIFF và WEBP.

```powershell
python preprocess.py
```

```powershell
python preprocess.py --input datasets --output results --csv results/processing_results.csv --mode full --step 1 1 1
```

| Argument | Description | Default |
|---|---|---|
| `--input` | Input directory | `datasets` |
| `--output` | Output directory | `results` |
| `--csv` | Metadata CSV | `results/processing_results.csv` |
| `--mode` | Main Preprocess mode | `full` |
| `--step` | Deskew / Crop / Main Preprocess (1: on, 0: off) | `1 1 1` |

| Mode | GP | CDE | Flip* |
|---|:---:|:---:|:---:|
| `full` | ✓ | ✓ | ✓ |
| `gp_only` | ✓ | — | ✓ |
| `cde_only` | — | ✓ | ✓ |
| `none` | — | — | ✓ |

*Flip chỉ thực hiện khi Stage 03 bật và `flip=True`.*

```powershell
# Crop only
python preprocess.py --step 0 1 0
# CDE only within full geometric preprocessing
python preprocess.py --mode cde_only --step 1 1 1
```

> Dùng thư mục output và CSV riêng cho từng cấu hình. Nếu thay đổi `--output`, chỉ định lại `--csv` trong thư mục phù hợp.

## 8. Configuration

Tham số mặc định trong `peppreprocess/main.py`:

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
    "flip": True,
}
```

## 9. Processing Metadata

```text
Original image -> Deskew -> Crop -> GP / CDE -> Flip -> Output
                    |        |                    |
                 Affine    BBox / perspective    Flip state
                    +--------+--------------------+
                             v
                    processing_results.csv
```

CSV lưu ma trận affine, crop box, thông tin phối cảnh/lật, kích thước ảnh, phương pháp định vị, tham số JSON, trạng thái và lỗi. Metadata hỗ trợ ánh xạ polygon detection về ảnh gốc.

PEP hỗ trợ xử lý hàng loạt, tiếp tục phiên xử lý, cấu hình độc lập từng module và không yêu cầu huấn luyện mô hình tiền xử lý.

---

<div align="center">

**PEP — Proposed Enhanced Pipeline**

Computer Vision · Historical Document Analysis · Hán–Nôm Text Detection

</div>
