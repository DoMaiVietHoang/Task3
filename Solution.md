# Hướng Dẫn Sử Dụng Đầy Đủ - Bài Toán Định Vị 3D

## 📋 Tổng Quan

Bài toán yêu cầu xác định **bưu kiện trên cùng** trên băng tải bằng cách sử dụng:
- ✅ **RGB images** - Phân đoạn bưu kiện
- ✅ **Depth images** - Thông tin độ sâu
- ✅ **Point Cloud (.ply)** - Dữ liệu 3D chính xác

## 🎯 Mục Tiêu

Xác định cho mỗi ảnh:
1. **Tọa độ trung tâm 3D**: (x, y, z) - đơn vị mét
2. **Vector pháp tuyến**: (Rx, Ry, Rz) - góc Euler (độ)

## 📁 Cấu Trúc Dữ Liệu

```
data/
├── rgb/              # Ảnh màu RGB (PNG/JPEG)
│   ├── image_001.png
│   ├── image_002.png
│   └── ...
├── depth/            # Ảnh độ sâu (PNG)
│   ├── image_001.png
│   ├── image_002.png
│   └── ...
└── ply/              # Point cloud (PLY)
    ├── image_001.ply
    ├── image_002.ply
    └── ...
```

## 🔧 Cài Đặt

```bash
# Cài đặt thư viện cần thiết
pip install numpy opencv-python open3d scikit-learn scipy matplotlib --break-system-packages
```

## 🚀 Cách Sử Dụng

### 1. File Chính: `task3.py`

Đây là file chính để tạo submission:

```bash
python task3.py
```

**Output**: `/mnt/user-data/outputs/Submission_3D.csv`

### 2. File Demo: `demo_data_usage.py`

Xem chi tiết cách xử lý từng loại dữ liệu:

```bash
python demo_data_usage.py
```

### 3. File Visualization: `visualize_results.py`

Tạo hình ảnh minh họa kết quả:

```bash
python visualize_results.py
```

## 📊 Chi Tiết Kỹ Thuật

### A. Xử Lý RGB Image

**Mục đích**: Phân đoạn bưu kiện khỏi băng tải xanh

```python
# Chuyển sang HSV
hsv = cv2.cvtColor(rgb, cv2.COLOR_RGB2HSV)

# Tạo mask băng tải xanh
lower_green = np.array([35, 40, 40])
upper_green = np.array([85, 255, 255])
green_mask = cv2.inRange(hsv, lower_green, upper_green)

# Mask bưu kiện = inverse của băng tải
parcel_mask = cv2.bitwise_not(green_mask)

# Làm sạch noise
kernel = np.ones((5,5), np.uint8)
parcel_mask = cv2.morphologyEx(parcel_mask, cv2.MORPH_CLOSE, kernel)
parcel_mask = cv2.morphologyEx(parcel_mask, cv2.MORPH_OPEN, kernel)
```

**Vai trò trong pipeline**:
- Xác định vùng chứa bưu kiện
- Lọc bỏ điểm 3D thuộc băng tải
- Giảm nhiễu trong point cloud

### B. Xử Lý Depth Image

**Mục đích**: Cung cấp thông tin độ sâu pixel-wise

```python
# Load depth
depth = cv2.imread(depth_path, cv2.IMREAD_UNCHANGED)

# Giá trị depth = khoảng cách từ camera (mm)
# Depth nhỏ = gần camera = cao hơn
```

**Vai trò trong pipeline**:
- Validate kết quả từ point cloud
- Hỗ trợ tạo point cloud nếu cần
- Cross-check độ cao các vật thể

### C. Xử Lý Point Cloud (.ply)

**Mục đích**: Nguồn dữ liệu 3D chính

```python
# Load point cloud
pcd = o3d.io.read_point_cloud(ply_path)
points = np.asarray(pcd.points)  # Shape: (N, 3)

# points[:, 0] = X coordinate (m)
# points[:, 1] = Y coordinate (m)
# points[:, 2] = Z coordinate (m)
```

**Vai trò trong pipeline**:
- Cung cấp tọa độ 3D chính xác
- Tính toán tọa độ trung tâm
- Tính vector pháp tuyến

## 🔄 Pipeline Xử Lý Hoàn Chỉnh

```
┌─────────────────────────────────────────────────────────────┐
│ Step 1: Load dữ liệu                                        │
│   - RGB, Depth, Point Cloud                                 │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│ Step 2: Trích xuất ROI (560, 150, 300, 330)                │
│   - Chỉ xét bưu kiện có tâm trong ROI                       │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│ Step 3: Segmentation từ RGB                                 │
│   - Tạo parcel_mask (loại bỏ băng tải xanh)                │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│ Step 4: Project 3D → 2D                                     │
│   - Chiếu point cloud lên ảnh RGB                           │
│   - Dùng camera intrinsics                                  │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│ Step 5: Lọc điểm 3D                                         │
│   - Chỉ giữ điểm trong ROI                                  │
│   - Chỉ giữ điểm thuộc bưu kiện (dùng parcel_mask)          │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│ Step 6: Clustering (DBSCAN)                                 │
│   - Phân cụm thành các bưu kiện riêng biệt                  │
│   - eps=0.02m, min_samples=50                               │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│ Step 7: Tìm bưu kiện trên cùng                              │
│   - Cluster có Z trung bình lớn nhất                        │
│   - Nếu nhiều cluster cao ngang nhau (< 5mm):               │
│     → Ưu tiên vật xa robot hơn (Y lớn)                      │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│ Step 8: Tính tọa độ trung tâm                               │
│   - center = mean(cluster_points)                           │
│   - (x, y, z) = center                                      │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│ Step 9: Tính vector pháp tuyến (PCA)                        │
│   - Covariance matrix của cluster                           │
│   - Normal = eigenvector của eigenvalue nhỏ nhất            │
│   - Đảm bảo normal[2] > 0 (hướng lên)                       │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│ Step 10: Chuyển đổi sang góc Euler                          │
│   - Rx = arcsin(normal[1]) * 180/π                          │
│   - Ry = arcsin(-normal[0]) * 180/π                         │
│   - Rz = 0 (hoặc tính từ rotation matrix)                   │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│ Output: (x, y, z, Rx, Ry, Rz)                               │
└─────────────────────────────────────────────────────────────┘
```

## 📐 Camera Parameters

### Color Camera Intrinsics
```python
width = 1280
height = 720
fx = 643.90087890625      # Focal length X
fy = 643.1365356445312    # Focal length Y
cx = 650.2113037109375    # Principal point X
cy = 355.79559326171875   # Principal point Y
```

### Depth Camera Intrinsics
```python
width = 1280
height = 720
fx = 650.0616455078125
fy = 650.0616455078125
cx = 649.5928955078125
cy = 360.9415588378906
```

### 3D to 2D Projection Formula
```python
u = (x * fx / z) + cx
v = (y * fy / z) + cy
```

## 🎯 ROI Băng Tải 2

```python
ROI = {
    'x': 560,      # Left
    'y': 150,      # Top
    'w': 300,      # Width
    'h': 330       # Height
}
```

Chỉ tính điểm cho bưu kiện có **tâm nằm trong ROI**.

## 📏 Tiêu Chí Đánh Giá

### 1. Mean Center Error (MCE) - 70%

```python
# Sai số khoảng cách Euclid
e_i = sqrt((x_i - x_pred)^2 + (y_i - y_pred)^2 + (z_i - z_pred)^2)

# Chuẩn hóa (valid nếu e_i ≤ 0.05m)
MCE_i = min(e_i / 0.05, 1.0)

# Trung bình
MCE = (1/N) * Σ MCE_i
```

### 2. Orientation Error (OE) - 30%

```python
# Góc lệch giữa 2 vector pháp tuyến
θ_OE = arccos(|n · n_pred|)

# Chuẩn hóa (valid nếu θ_OE ≤ 20°)
OE_i = min(θ_OE / 20°, 1.0)

# Trung bình
OE = (1/N) * Σ OE_i
```

### 3. Final Score

```python
AC = ((1 - MCE) × 70% + (1 - OE) × 30%)^4
```

### 4. Tiebreaker: Processing Speed (PS)

```python
PS = T / N  (giây/ảnh)
```

Điểm càng cao càng tốt. PS thấp hơn = xếp hạng cao hơn khi điểm bằng nhau.

## ⚠️ Lưu Ý Quan Trọng

1. **Chỉ detect 1 bưu kiện**: Bưu kiện trên cùng duy nhất
2. **ROI**: Chỉ tính bưu kiện có tâm trong ROI
3. **Ưu tiên vật xa**: Khi nhiều vật cao ngang nhau (< 5mm)
4. **Normal vector**: Luôn hướng lên (Z > 0)
5. **Format output**: Phải khớp với format mẫu

## 📤 Format Submission

File `submissions.zip` chứa:
```
submissions.zip
├── Submission_3D.csv
└── task3.py
```

### Submission_3D.csv
```csv
image_filename,x,y,z,Rx,Ry,Rz
image_001.png,120.5,240.2,15.0,0.0,0.0,90.0
image_002.png,320.7,180.4,12.0,0.0,-15.0,45.0
...
```

## 🐛 Troubleshooting

### Không tìm thấy bưu kiện
- Kiểm tra threshold segmentation
- Kiểm tra ROI đúng chưa
- Xem visualization để debug

### Sai số cao
- Tune tham số DBSCAN
- Cải thiện segmentation
- Kiểm tra camera calibration

### Code chạy chậm
- Giảm số điểm point cloud
- Tối ưu vòng lặp
- Dùng vectorization thay vì loop

## 📚 Tài Liệu Tham Khảo

- [Open3D Documentation](http://www.open3d.org/docs/)
- [OpenCV Documentation](https://docs.opencv.org/)
- [DBSCAN Clustering](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.DBSCAN.html)
- [PCA for Surface Normal](https://en.wikipedia.org/wiki/Principal_component_analysis)

## 💡 Tips & Tricks

1. **Visualize mỗi bước**: Để hiểu pipeline đang làm gì
2. **Test trên nhiều ảnh**: Đảm bảo robust
3. **Tune parameters**: eps, min_samples của DBSCAN
4. **Check edge cases**: Bưu kiện nhỏ, chồng lên nhiều, góc nghiêng
5. **Optimize sau**: Chính xác trước, tốc độ sau

---

**Chúc bạn thành công! 🎉**
