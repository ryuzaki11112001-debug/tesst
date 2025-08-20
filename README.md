# Dự án Python Cơ Bản

Đây là cấu trúc cơ bản cho một dự án Python. Bạn có thể sử dụng mẫu này làm điểm khởi đầu cho các dự án của mình.

## Cấu trúc thư mục

```
tesst/
├── src/                # Mã nguồn chính của dự án
│   └── __init__.py
├── tests/              # Các bài kiểm thử (unit tests)
│   └── __init__.py
├── .gitignore
├── README.md
├── requirements.txt    # Các package/phụ thuộc cần thiết
├── setup.py            # File thiết lập cho project (nếu muốn đóng gói)
```

## Hướng dẫn sử dụng

1. Đặt các file mã nguồn vào thư mục `src/`.
2. Đặt các file kiểm thử vào thư mục `tests/`.
3. Cài đặt các phụ thuộc bằng lệnh:
   ```
   pip install -r requirements.txt
   ```
4. Chạy kiểm thử với:
   ```
   python -m unittest discover tests
   ```

---
