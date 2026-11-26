# Báo cáo Day 14 — Võ Duy Thành — 2A202603211

- Mã học viên dùng với `--student`: `2A202603211`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay để lưu bằng chứng thời điểm viết. Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: **`score_thr`** (tăng từ 0.1 lên khoảng 0.3–0.4). `min_points` (5–10) giúp thêm một ít nhưng ít hơn `score_thr`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Box thừa chiếm áp đảo. Cấu hình gốc đo trên `ref_A.json` cho kết quả **xóa 84, thêm 5, sửa 2, chi phí 31.2**, trong khi chi phí do box thừa là 0.3 × 84 = 25.2, tức khoảng 80% tổng chi phí. Trên ảnh BEV và camera của `png_A/`, phần lớn box thừa là "Car" và "Cyclist" có score thấp (0.2–0.45) nằm trên dải cây, bụi cây và hàng rào hai bên đường. Ngoài ra còn box `Car` trùng với chính xe đo (tâm ≈ 0 m) và vài box gần như không có điểm LiDAR. Xe thật ở gần thường có score > 0.7. Vì vậy tôi đoán tăng `score_thr` sẽ bỏ được nhiều box thừa nhất. Rủi ro là một số xe thật ở xa có score chỉ 0.25–0.4 (ví dụ xe ở khoảng 26 m và 36 m trước mặt trong `s03f53`), nên ngưỡng quá cao (0.5) có thể làm tăng số box phải thêm (mỗi box 1.0 điểm). `min_points` chỉ lọc được box gần như rỗng, còn box trên bụi cây thường có nhiều điểm nên không bị lọc.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 84 | 5 | 2 | 31,2 |
| `best_config.json` | 10 | 9 | 1 | 12,5 |

- Tham số đã đổi trong `best_config.json`: `score_thr` từ 0,1 lên 0,5; `min_points` giữ 0. Ba mức `min_points` = 0, 5, 10 đều đạt chi phí 12,5 khi `score_thr` = 0,5, nên tôi chọn mức 0 không lọc thêm điểm.
- Kết quả leave-one-out (chọn cấu hình trên hai frame còn lại, đo trên frame bỏ ra): `s03f53` chọn `score_thr=0.5, min_points=0` → 8,2 (tốt nhất có thể 8,2); `s04f13` chọn cùng cấu hình → 1,3 (tốt nhất 1,3); `s05f37` chọn cùng cấu hình → 3,0 (tốt nhất 3,0).
- Cấu hình chọn ổn định trong phép thử leave-one-out của 3 frame. Tôi vẫn chỉ xem đây là dấu hiệu trên tập A nhỏ, không phải bằng chứng tổng quát cho các cảnh khác. Tăng ngưỡng giúp bớt 74 box phải xóa nhưng tăng 4 box phải thêm; chi phí vẫn giảm 18,7 điểm theo công thức của bài.

## 3. Trước/sau (bước 8)

![So sánh pre-label gốc và sau tune trên s03f53](../../d14_2A202603211/compare/s03f53.jpg)

- `scripts/pp_compare.py` đo tổng chi phí giảm từ 31,2 xuống 12,5 trên 3 frame tập A: giảm khoảng **60%** chi phí theo công thức, không phải giảm 60% thời gian gán nhãn thực tế. Theo frame: `s03f53` 13,1 → 8,2; `s04f13` 6,7 → 1,3; `s05f37` 11,4 → 3,0.
- Dự đoán ở mục 1 đúng về hướng tăng `score_thr` và mức ảnh hưởng của nó; ngưỡng tốt nhất trên grid là 0,5, cao hơn mức 0,3–0,4 tôi dự kiến. Số box xóa giảm 84 → 10, số box thêm tăng 5 → 9 và số box sửa giảm 2 → 1. Trên ảnh, nhiều khung đỏ ở cấu hình gốc biến mất; vẫn có khung xanh dương cần thêm tay, đúng với rủi ro bỏ sót xe score thấp đã dự đoán.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603211/frames_B.txt --config d14_2A202603211/best_config.json --gt d14_2A202603211/ref_B.json` (12 frame; 161 box dự đoán, 128 box tham chiếu đã xuất lại từ CVAT):

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 44 | 11 | 0 | 24,2 |

- Box cần thêm tốn nhất theo công thức: 11 box × 1,0 = 11 điểm; 44 box cần xóa × 0,3 = 13,2 điểm, nên tổng tiền công do xóa vẫn nhỉnh hơn. Tôi rà box theo điểm LiDAR, độ cao so với mặt đường và vùng ảnh camera: loại các dự đoán ở cây/hàng rào, cụm ít điểm hoặc vùng xe đo; bổ sung các ứng viên score thấp có dấu hiệu vật thể. Có 11/12 frame thay đổi so với pre-label; `s04f31` giữ nguyên vì chưa có căn cứ rõ để sửa. Không lấy chi phí bằng 0 của riêng frame đó làm bằng chứng đã kiểm hết mọi vật thể.

## 5. Giới hạn

- Chỉ có 3 frame để chọn ngưỡng; leave-one-out không chứng minh cấu hình sẽ tốt cho tất cả 12 frame B hoặc dữ liệu khác.
- PointPillars học trên KITTI (3 lớp, LiDAR phía trước) rồi chạy nhiều lượt xoay trên VF: có thể bỏ sót Pedestrian/Cyclist, không dự đoán trực tiếp Truck/Bus, và dễ nhầm vật ven đường. Các ứng viên score thấp hoặc bị che khuất vẫn có nguy cơ sai lớp/kích thước; cần tiếp tục rà bằng các view Top/Side/Front và ảnh gốc trên CVAT khi có điều kiện.
- Chi phí 0,3 × xóa + 1,0 × thêm + 0,5 × sửa chỉ là thước đo quy ước cho box trong phạm vi 50 m, không đo thao tác hoặc giờ công thực tế. Phần rà tập B dùng đặc trưng LiDAR và camera để hỗ trợ quyết định, không chứng minh mọi cuboid đã đạt sai số hình học của guideline.
