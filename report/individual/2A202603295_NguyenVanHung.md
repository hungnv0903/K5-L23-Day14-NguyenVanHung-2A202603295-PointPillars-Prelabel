# Báo cáo Day 14 — Nguyễn Văn Hùng — 2A202603295

> Sao chép file này thành `report/individual/<MSSV>_<HoTen>.md` (không dấu), ví dụ `2A20260000_NguyenVanAn.md`.

- Mã học viên dùng với `--student`: 2A202603295
- `seed_tag` trong `frames_A.txt`: 82ac3100fd

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng `score_thr` (ví dụ lên 0.3 hoặc 0.4) kết hợp tăng nhẹ `min_points` (ví dụ lên 5).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Khi quan sát ảnh BEV 50 m của 3 frame tập A (s02f04, s03f46, s04f07) và đối chiếu với số liệu đo chi phí gốc (dự đoán 92 box nhưng chỉ khớp 38 box, có tới 54 box thừa cần xóa chiếm gần 70% tổng chi phí 23.2), ta thấy mô hình mặc định với score_thr=0.1 sinh ra rất nhiều box thừa (False Positive) ở các khu vực rìa đường, hàng cây và các cụm điểm thưa. Việc tăng ngưỡng tin cậy `score_thr` lên 0.3 - 0.4 và yêu cầu `min_points=5` sẽ loại bỏ phần lớn số box rác này, qua đó giảm mạnh chi phí xóa mà không làm mất quá nhiều vật thể thật ở cự ly gần.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 54 | 6 | 2 | 23.2 |
| `best_config.json` | 13 | 12 | 1 | 16.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng từ `0.1` lên `0.5`, `min_points` giữ `0`.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```
  s02f04: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 3.6 (tốt nhất có thể 3.6)
  s03f46: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 7.3 (tốt nhất có thể 6.7)
  s04f07: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 7.0 (tốt nhất có thể 5.5)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Cấu hình khá ổn định trên từng frame. Trên frame s02f04 và s03f46, mô hình khi tối ưu trên 2 frame còn lại đều hội tụ về score_thr=0.5 với chi phí đạt mức tối ưu (s02f04 đạt 3.6 bằng oracle; s03f46 đạt 7.3 sát oracle 6.7). Với s04f07, cấu hình tối ưu cục bộ chọn score_thr=0.4 (chi phí 7.0 so với oracle 5.5), tuy nhiên mức chênh lệch nhỏ và không làm suy giảm chất lượng chung. Tôi chọn cấu hình `score_thr=0.5` vì nó đạt chi phí trung bình thấp nhất toàn tập A và giảm tải tối đa số box thừa phải xóa.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603295/compare/s02f04.jpg)

- `scripts/pp_compare.py` báo giảm 29% công sửa trên tập A (từ 23.2 xuống 16.4).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán ở mục 1 là ĐÚNG về xu hướng. Việc nâng `score_thr` lên 0.5 đã giúp giảm triệt để số box thừa từ 54 xuống còn 13 (giảm 41 box cần xóa). Mặc dù số box phải vẽ thêm tăng từ 6 lên 12 (do ngưỡng điểm cao làm sót một vài vật thể thật ở xa hoặc thưa điểm), nhưng mức giảm áp đảo ở khâu xóa (tiết kiệm 41 * 0.3 = 12.3 điểm) đã bù đắp hoàn toàn cho số box cần thêm mới (tăng 6 * 1.0 = 6.0 điểm), giúp tổng chi phí sửa chữa giảm ròng 29.3%.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603295/frames_B.txt --config d14_2A202603295/best_config.json --gt d14_2A202603295/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 45 | 16 | 7 | 33.0 |

- Loại box tốn công sửa nhất ở tập B: Các đối tượng người đi bộ (`Pedestrian`), người điều khiển xe máy/xe đạp (`Cyclist`) và các xe tải/bán tải (`Truck`). Do mô hình PointPillars học trên KITTI với cấu hình LiDAR quét mặt trước nên khi sang dữ liệu VF 360°, các cụm điểm người đi bộ và người đi xe máy ở cự ly xa hoặc các hướng hai bên sườn xe bị thưa điểm và dễ bị bỏ sót, đòi hỏi phải tạo mới hoàn toàn bằng Shape (tốn chi phí 1.0 cho mỗi box thêm). Ngoài ra, các dòng xe bán tải (pickup) hoặc xe chở hàng cỡ nhỏ thường bị mô hình phát hiện là `Car` thay vì `Truck`, đòi hỏi phải đối chiếu camera để đổi lại lớp (tốn công sửa 0.5).

## 5. Giới hạn

- Giới hạn 1 (Kích thước tập tinh chỉnh quá nhỏ): Việc tinh chỉnh siêu tham số chỉ thực hiện trên 3 frame của tập A nên rất dễ xảy ra hiện tượng quá khớp (overfitting). Mặc dù cấu hình `score_thr=0.5` hoạt động tốt trên tập A, nhưng trên các sequence có đặc thù giao thông đông đúc hoặc nhiều đối tượng nhỏ ở tập B, ngưỡng tin cậy cao này vẫn làm tăng nhẹ số lượng đối tượng bị bỏ sót (16 box phải thêm mới).
- Giới hạn 2 (Domain gap và hạn chế của mô hình KITTI): Mô hình PointPillars nguyên bản chỉ được huấn luyện trên 3 lớp cơ bản (Car, Pedestrian, Cyclist) trong góc nhìn hẹp 90°. Việc mở rộng ra 360° bằng 4 lượt xoay và phân lớp Truck/Bus bằng luật kích thước hình học chỉ là giải pháp tình thế, không thể đạt độ chính xác tương đương một mô hình được huấn luyện trực tiếp trên toàn cảnh 360° và 5 lớp của dữ liệu VinFast.
- Giới hạn 3 (Tính gần đúng của hàm mục tiêu chi phí): Hàm tính công sửa `0.3·xóa + 1.0·thêm + 0.5·sửa` là một công thức đại diện heuristic. Trong thực tế thao tác trên giao diện CVAT 3D, thời gian chỉnh một chiếc xe tải phức tạp (căn chỉnh 3 mặt cắt Top/Side/Front, xoay góc yaw chính xác) có thể tốn công sức nhiều hơn đáng kể so với việc vẽ nhanh một box người đi bộ, do đó chi phí tính toán chưa thể tương đương hoàn toàn với thời gian thao tác gán nhãn thực tế của annotator.
