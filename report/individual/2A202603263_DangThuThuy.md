# Báo cáo Day 14 — Đặng Thu Thúy — 2A202603263

- Mã học viên dùng với `--student`: `2A202603263`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- **Dự đoán:** Với tập A hiện tại, giữ ngưỡng số điểm tối thiểu ở giá trị gốc `min_points` bằng 0 và giữ `score_thr` bằng 0,1 có thể cho chi phí sửa thấp hơn phương án tăng `min_points` lên 5.
- **Lý do:** Tập A có 10 hộp thừa và 1 vật bị sót. Trên ảnh BEV của `s02f33`, hai hộp thừa `pp_id` 21 và 26 chứa lần lượt 0 và 1 điểm LiDAR. Tuy vậy, hộp `pp_id` 19 của `s02f33` và hộp `pp_id` 12 của `s04f56` vẫn có trong nhãn tham chiếu dù chỉ chứa 3 và 1 điểm. Lọc được hai hộp thừa chỉ giảm 0,6 điểm chi phí, trong khi bỏ sót thêm một vật làm tăng 1,0 điểm. Vì vậy ngưỡng 5 điểm có thể làm tăng tổng công sửa trên tập A.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 10 | 1 | 0 | 4,0 |
| `best_config.json` | 10 | 1 | 0 | 4,0 |

- Cấu hình được chọn dùng `score_thr=0.1` và `min_points=0`.
- Kết quả leave-one-out
  - `s02f33` chọn `score_thr=0.1` và `min_points=0`, chi phí 1,2 (thấp nhất trên frame là 0,9).
  - `s04f56` chọn `score_thr=0.2` và `min_points=0`, chi phí 4,3 (thấp nhất trên frame là 1,6).
  - `s05f32` chọn `score_thr=0.1` và `min_points=0`, chi phí 1,2 (thấp nhất trên frame là 1,2).
- Hai trong ba lượt chọn `score_thr=0.1`. Khi chừa `s04f56`, hai frame còn lại chọn `score_thr=0.2` và chi phí trên frame chừa ra tăng lên 4,3. Cấu hình trong bảng có tổng chi phí thấp nhất trên cả ba frame của tập A.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã chọn trên s04f56](../../d14_2A202603263/compare/s04f56.jpg)

- Tổng chi phí trên tập A là 4,0 cho cả hai cấu hình, tương ứng chênh lệch 0%. Mỗi cấu hình cần xóa 10 hộp, thêm 1 hộp và sửa 0 hộp.
- Khi giữ `score_thr=0.1` và tăng `min_points` từ 0 lên 5, số hộp cần xóa giảm từ 10 xuống 8, còn số hộp cần thêm tăng từ 1 lên 4. Chi phí tăng từ 4,0 lên 6,4, phù hợp với dự đoán ở mục 1.

## 4. Tập B

Đo trên 12 frame bằng `scripts/pp_prelabel.py` với `best_config.json` và nhãn đã lưu trong `ref_B.json`.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 230 | 4 | 5 | 75,5 |

- Tập B có 398 hộp dự đoán và 172 hộp tham chiếu. Script ghép được 168 cặp.
- Nhóm Car có chi phí cao nhất với 38,2 điểm, gồm 124 hộp dự đoán cần xóa và một hộp tham chiếu cần thêm. Nhiều hộp thừa nằm ở dải cây hoặc sát hàng rào.

## 5. Giới hạn

- Tập A chỉ có ba frame. Kết quả leave-one-out cho thấy cấu hình chọn có thể thay đổi theo frame dùng để tune.
- Chi phí được tính bằng điểm theo trọng số xóa, thêm và sửa. Lab chưa đo thời gian thao tác thực tế.
- Mô hình huấn luyện trên KITTI. Các lớp Truck và Bus được suy ra theo quy tắc kích thước, nên cần đối chiếu ảnh camera và điểm LiDAR.

- Khi rà soát tập A, ảnh camera và điểm LiDAR được đối chiếu với các hộp dự đoán. Trên CVAT đã xóa 10 hộp và thêm một hộp Cyclist.
