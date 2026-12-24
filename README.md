# Gợi ý cây trồng

Dự đoán loại cây từ thông số đất và khí hậu bằng **Gaussian Naive Bayes, Random Forest và SVM-RBF**. Dự án gồm [notebook huấn luyện](https://www.kaggle.com/code/nguyenduchuy05/ltpython-nn) trên Kaggle và ứng dụng EXE chạy trên Windows.

## Tải ứng dụng Windows

Bạn có thể chọn một trong hai cách:

- **[Mở trang Release v1.0.1](https://github.com/duchuyy05/crop-recommendation-system-/releases/tag/v1.0.1)**, vào **Assets** và chọn `GoiYCayTrong_Windows.zip`.
- **[Bấm vào đây để tải ZIP trực tiếp](https://github.com/duchuyy05/crop-recommendation-system-/releases/download/v1.0.1/GoiYCayTrong_Windows.zip)**.

Giải nén ZIP và mở `GoiYCayTrong.exe`. Model đã được gói sẵn, không cần cài Python hay GPU.

## Dữ liệu và đầu vào

[Crop Recommendation Dataset — Kaggle](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset): **2.200 mẫu, 22 loại cây**.

- Đất: `N`, `P`, `K` và `ph`.
- Khí hậu: `temperature` (°C), `humidity` (%) và `rainfall` (mm).

Chia dữ liệu thành **1.760 mẫu train và 440 mẫu test**, phân tầng theo loại cây, seed = 42. Ứng dụng nạp các pipeline đã huấn luyện trên dữ liệu sạch.

## Độ chính xác

Accuracy trên **440 mẫu test**, với các mô hình train bằng dữ liệu sạch:

| Mô hình | Test gốc | Nhiễu 5% | Nhiễu 10% | Nhiễu 20% |
|---|---:|---:|---:|---:|
| Gaussian Naive Bayes | 99,55% | 99,18% | 97,77% | 87,78% |
| Random Forest | 99,55% | 98,85% | 96,56% | 87,16% |
| SVM-RBF | 99,09% | 98,74% | 98,19% | 94,55% |

Nhiễu Gaussian có độ lệch chuẩn bằng 5%, 10% hoặc 20% độ lệch chuẩn từng đặc trưng trên tập train. Kết quả test nhiễu là trung bình **30 lượt**, lấy từ output của notebook.

**Nhận xét:** Naive Bayes và Random Forest nhỉnh hơn trên test gốc. SVM ổn định hơn khi nhiễu tăng: ở mức 20%, accuracy giảm **4,54 điểm phần trăm**, so với **11,77** của Naive Bayes và **12,39** của Random Forest trong phép thử này.

## Demo ứng dụng EXE

**1. Khám phá dữ liệu:** chọn CSV, xem histogram/KDE, boxplot, thống kê và lọc theo loại cây.

![Khám phá dữ liệu từ CSV](docs/images/01-kham-pha-du-lieu.png)

**2. Dự đoán một mẫu:** nhập bảy thông số, chọn mô hình và xem loại cây được đề xuất.

![Nhập thông số và dự đoán bằng Gaussian Naive Bayes](docs/images/02-du-doan-mot-mau.png)

**3. So sánh mô hình:** chọn hai hoặc ba thuật toán để đối chiếu kết quả trên cùng một mẫu.

![So sánh kết quả của ba mô hình](docs/images/03-so-sanh-mo-hinh.png)

Ứng dụng còn hỗ trợ dự đoán CSV để điền cột `label`, theo dõi log và lưu lịch sử các lượt demo.

## Chạy lại notebook

Mở `btlpythonnn.ipynb` trên Kaggle, thêm dataset ở link phía trên bằng **Add Input**, rồi chọn **Run All**. Notebook đã cấu hình đường dẫn dữ liệu Kaggle.
