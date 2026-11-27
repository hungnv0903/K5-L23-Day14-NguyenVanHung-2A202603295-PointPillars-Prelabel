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
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603295/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603295/frames_B.txt --config d14_2A202603295/best_config.json --gt d14_2A202603295/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
