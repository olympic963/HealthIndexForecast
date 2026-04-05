## Dự án: Sugeno NN 
Dự án này huấn luyện và dự đoán chỉ số sức khỏe (health index) bằng một mạng nơ-ron nhỏ kết hợp suy luận mờ kiểu Sugeno. 

### 1) Yêu cầu môi trường
- Python 3.9+
- Các thư viện Python:
- numpy


Ghi chú:
- File `fuzzy_rules.py` định nghĩa danh sách thuộc tính đầu vào `FEATURE_COLUMNS` và tập luật mờ.
- Dữ liệu huấn luyện đọc trực tiếp từ CSV; không cần MySQL.

### 2) Cấu trúc thư mục
- `train_sugeno_nn_manual.py`: Huấn luyện mô hình từ CSV và lưu trọng số ra `sugeno_nn_manual.npz`.
- `sugeno_predictor_manual.py`: Dự đoán health index bằng mô hình đã huấn luyện.
- `fuzzy_rules.py`: Định nghĩa cột đặc trưng (`FEATURE_COLUMNS`) và luật Sugeno.
- `human_vital_signs_dataset_2024.csv`: dữ liệu mẫu.
- `calculate_*.py` / `check_missing_values.py` / `import_to_mysql.py`: Tiện ích tham khảo (MySQL không còn cần thiết để train).

### 4) Huấn luyện mô hình


Các tham số (tùy chọn):
- `--hidden_units`: số neuron lớp ẩn (mặc định 32)
- `--learning_rate`: tốc độ học (mặc định 5e-4)
- `--batch_size`: kích thước batch (mặc định 512)
- `--max_epochs`: số epoch tối đa (mặc định 100)
- `--train_ratio`: tỉ lệ train/val (mặc định 0.7)
- `--patience`: early stopping (mặc định 5)
- `--seed`: random seed (mặc định 42)
- `--weight_decay`: hệ số L2 (mặc định 1e-4)

Sau khi chạy xong, trọng số sẽ được lưu tại file `sugeno_nn_manual.npz` ngay trong thư mục dự án.

### 5) Dự đoán health index
Sau khi đã có `sugeno_nn_manual.npz`, chương trình sẽ nhắc bạn nhập lần lượt các thuộc tính theo `FEATURE_COLUMNS`.

### 6) Tùy chỉnh thuộc tính và luật mờ
- Mở `fuzzy_rules.py` để thay đổi:
  - `FEATURE_COLUMNS`: tên và thứ tự các thuộc tính đầu vào
  - `FUZZY_RULES`: các luật mờ (dùng các mức `low/medium/high` theo từng thuộc tính)

