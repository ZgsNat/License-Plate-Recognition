# 🚗 License Plate Recognition (LPR) Project

Dự án nhận dạng biển số xe Việt Nam (License Plate Recognition) được xây dựng theo mô hình modular hoá code để dễ dàng tích hợp và phân chia công việc giữa các thành viên trong nhóm.

## 📂 Cấu trúc thư mục dự án

Dưới đây là cấu trúc thư mục đề xuất khi nộp code đã được scaffold:

```
license-plate-recognition/
├── data/                      ← Quản lý bởi Member 1 (Dataset)
│   ├── plates/                ← Ảnh biển số xe đã cắt
│   └── characters/            ← Ảnh ký tự đơn lẻ phục vụ train phân loại
├── src/                       ← Mã nguồn module hoá các bước của pipeline
│   ├── preprocessing.py       ← Phụ trách bởi Member 2 (Tiền xử lý ảnh gốc)
│   ├── detection.py           ← Phụ trách bởi Member 3 (YOLOv8 Detection & Fallback)
│   ├── plate_classifier.py    ← Phụ trách bởi Member 3 (Phân loại loại biển 1-line/2-line)
│   ├── segmentation.py        ← Phụ trách bởi Member 3 (Tách ký tự đơn lẻ)
│   ├── features.py            ← Phụ trách bởi Member 3 (Trích xuất đặc trưng với ResNet18)
│   ├── classifier.py          ← Phụ trách bởi Member 3 (Phân loại ký tự với SVM)
│   └── pipeline.py            ← Phụ trách bởi Member 4 (Tích hợp và gộp pipeline end-to-end)
├── notebooks/                 ← Các notebooks nghiên cứu & demo
│   ├── 01_eda.ipynb           ← Phụ trách bởi Member 1 (EDA & xử lý nhãn)
│   ├── 02_demo.ipynb          ← Baseline Demo Notebook (gộp từ demo của Member 3)
│   └── 03_experiments.ipynb   ← Phụ trách bởi Member 4 (Thử nghiệm các model phân loại khác)
├── results/                   ← Lưu trữ kết quả đầu ra (biểu đồ, bảng so sánh)
├── requirements.txt           ← Các thư viện phụ thuộc của dự án
└── README.md                  ← Hướng dẫn sử dụng dự án
```

## 👥 Phân chia công việc (Member Section)

### Member 1: EDA & Dataset
- **Tập tin:** `data/`, `notebooks/01_eda.ipynb`
- **Nhiệm vụ:** Thu thập hình ảnh biển số thật, gán nhãn YOLO format cho detection và gán nhãn cấp ký tự để train bộ phân loại chữ/số.

### Member 2: Tiền xử lý (Preprocessing)
- **Tập tin:** `src/preprocessing.py`
- **Nhiệm vụ:** Tiền xử lý ảnh hiện trường (scene image) trước khi đưa vào YOLO detector nhằm nâng cao độ tương phản, khử nhiễu và căn chỉnh độ nghiêng (skew correction).

### Member 3: Các thành phần cốt lõi của Pipeline (Detection → Character Classification)
- **Tập tin:**
  - `src/detection.py` (Bước 3 — YOLOv8 Detection & Contour Fallback)
  - `src/plate_classifier.py` (Bước 4 — Aspect Ratio Classifier)
  - `src/segmentation.py` (Bước 5 — Connected Components Segmentation)
  - `src/features.py` (Bước 6 — ResNet18 Feature Extractor)
  - `src/classifier.py` (Bước 7 — SVM Classifier & Data Synthesizer)
- **Nhiệm vụ:** Xây dựng các bước xử lý chính từ lúc có ảnh biển số crop cho đến khi phân loại ký tự. Hiện tại code sử dụng dataset ký tự synthetic được tự sinh tự động để có thể chạy end-to-end độc lập.

### Member 4: Tích hợp & Đánh giá (Integration & Experiments)
- **Tập tin:** `src/pipeline.py`, `notebooks/03_experiments.ipynb`
- **Nhiệm vụ:** Tích hợp các module riêng lẻ thành một pipeline hoàn chỉnh (`LPRPipeline`). Tiến hành so sánh hiệu năng của các classifier khác nhau (SVM, Logistic Regression, KNN, MLP) và các feature extractors khác nhau (ResNet18, HOG, Raw Pixel) để đưa vào báo cáo nhóm.

## 🚀 Cài đặt môi trường & Chạy Demo

1. Cài đặt các thư viện cần thiết:
   ```bash
   pip install -r requirements.txt
   ```

2. Train model OCR ký tự bằng Machine Learning:
   ```bash
   python scripts/train_ocr_model.py --no-emnist
   ```

   Script train model **HOG + SVM** từ synthetic characters, trong đó có bộ
   synthetic kiểu biển số thật hơn. Theo `LPR_Report.pdf`, ký tự được chuẩn hoá
   về `32×32`, trích HOG với `pixels_per_cell=(4,4)`, `cells_per_block=(2,2)`,
   `orientations=9`, tạo vector `1764` chiều. Model được lưu tại:
   ```text
   models/ocr_hog_svm/
   ```

   Nếu có một ảnh debug đã segment đúng ký tự, có thể thêm nhãn thật để fine-tune
   OCR bằng các crop đó:
   ```bash
   python scripts/train_ocr_model.py \
     --no-emnist \
     --debug-char-dir lpr_demo/debug_outputs \
     --debug-label 79A18768
   ```

   Đây là nhánh trọng tâm của môn Machine Learning:
   ```text
   plate crop -> deskew/segment chars -> 32×32 char -> HOG 1764-d -> SVM -> character
   ```

3. Nhận dạng thử một ảnh đã crop sẵn biển số:
   ```bash
   python scripts/recognize_plate.py path/to/plate_crop.png --plate-crop
   ```

4. Nhận dạng thử một ảnh ngoài đường bằng YOLO detector + OCR ML:
   ```bash
   python scripts/recognize_plate.py path/to/street_image.png \
     --yolo-model path/to/best.pt
   ```

   Nếu chưa có YOLO weights, có thể train detector phụ bằng dataset trong `data/plates/licenseplates`:
   ```bash
   python scripts/train_yolo_detector.py
   ```

   YOLO chỉ đóng vai trò tìm/crop biển số. Sau đó pipeline tự deskew/xoay ngang
   biển số, crop lại thân biển, chọn nhị phân đúng polarity, segment ký tự bằng
   OpenCV/projection/connected-components, thử xuôi/ngược 180 độ, rồi OCR ký tự
   bằng model ML đã train ở bước 2.

5. Chạy thử notebook demo để kiểm tra workflow end-to-end:
   - Mở file `notebooks/02_demo.ipynb` bằng Jupyter Notebook/VS Code hoặc upload lên Google Colab.
   - Run tất cả các cells để kiểm chứng workflow từ lúc detect biển số cho đến khi nhận dạng chuỗi ký tự.


python scripts/recognize_plate.py \
  lpr_demo/input_images/image.png \
  --models-dir models/ocr_hog_svm \
  --yolo-model models/yolo_runs/license_plate_yolov8_bbox/weights/best.pt \
  --save-debug lpr_demo/debug_outputs
