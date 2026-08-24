Bài toán sử dụng bộ dữ liệu Skin Cancer: Malignant vs Benign được cung cấp trên Kaggle:
https://www.kaggle.com/datasets/fanconic/skin-cancer-malignant-vs-benign
Bộ dữ liệu gồm hai lớp:
Benign: Tổn thương da lành tính.
Malignant: Tổn thương da ác tính.
Dữ liệu được chia sẵn thành hai tập:
Training set
Testing set
Cấu trúc thư mục:
Skin-Cancer/
├── train/
│   ├── benign/
│   └── malignant/
└── test/
    ├── benign/
    └── malignant/

Trong quá trình huấn luyện, ảnh được:
Resize về kích thước 224 × 224.
Chuẩn hóa giá trị pixel về khoảng [0,1].
Áp dụng Data Augmentation:
Rotation
Width Shift
Height Shift
Zoom
Horizontal Flip
Mục đích của Data Augmentation là tăng tính đa dạng của dữ liệu và giảm hiện tượng overfitting.
