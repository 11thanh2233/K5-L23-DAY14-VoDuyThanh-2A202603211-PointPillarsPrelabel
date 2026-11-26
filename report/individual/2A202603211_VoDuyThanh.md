# Báo cáo Day 14 — Võ Duy Thành — 2A202603211

- Mã học viên dùng với `--student`: `2A202603211`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr`** (tăng từ 0.1 lên khoảng 0.3–0.4). `min_points` (5–10) giúp thêm một ít nhưng ít hơn `score_thr`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa chiếm áp đảo. Cấu hình gốc đo trên `ref_A.json` cho kết quả **xóa 84, thêm 5, sửa 2, chi phí 31.2**, trong khi chi phí do box thừa là 0.3 × 84 = 25.2, tức khoảng 80% tổng chi phí. Trên ảnh BEV và camera của `png_A/`, phần lớn box thừa là "Car" và "Cyclist" có score thấp (0.2–0.45) nằm trên dải cây, bụi cây và hàng rào hai bên đường. Ngoài ra còn box `Car` trùng với chính xe đo (tâm ≈ 0 m) và vài box gần như không có điểm LiDAR. Xe thật ở gần thường có score > 0.7. Vì vậy tôi đoán tăng `score_thr` sẽ bỏ được nhiều box thừa nhất. Rủi ro là một số xe thật ở xa có score chỉ 0.25–0.4 (ví dụ xe ở khoảng 26 m và 36 m trước mặt trong `s03f53`), nên ngưỡng quá cao (0.5) có thể làm tăng số box phải thêm (mỗi box 1.0 điểm). `min_points` chỉ lọc được box gần như rỗng, còn box trên bụi cây thường có nhiều điểm nên không bị lọc.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
