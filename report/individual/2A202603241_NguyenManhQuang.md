# Báo cáo Day 14 — Nguyễn Mạnh Quang — 2A202603241

- Mã học viên dùng với `--student`: `241`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

**Lưu ý:** Báo cáo này chưa có commit trước sweep, nên không thể xác minh dự đoán được ghi đúng thời điểm. Nhận định dưới đây là hồi cứu, không thay thế bằng chứng commit của bước 5b.

Nhìn BEV tập A, đặc biệt `s03f31`, có nhiều box dự đoán thừa quanh các điểm LiDAR và một số vật thể thật bị bỏ sót. Tôi sẽ thử tăng `score_thr` (dự kiến lên khoảng `0.5`) để loại bớt box điểm tin cậy thấp; đánh đổi là có thể bỏ sót thêm vật thể. Kết quả sweep về sau cho thấy số box xóa giảm nhưng số box cần thêm tăng.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 48 | 1 | 1 | 15.9 |
| `best_config.json` | 9 | 8 | 0 | 10.7 |

- Tham số thay đổi: `score_thr` từ `0.1` lên `0.5`. Sweep thử `min_points` bằng `0`, `5`, `10`; ở `score_thr=0.5`, cả ba cho cùng chi phí và cấu hình tốt nhất giữ `min_points=0`.
- Leave-one-out (chọn cấu hình trên hai frame còn lại, chấm trên frame giữ lại):
  - `s03f31`: `score_thr=0.5, min_points=0` → `7.2` (tốt nhất có thể: `6.0`).
  - `s04f41`: `score_thr=0.3, min_points=5` → `0.6` (tốt nhất có thể: `0.3`).
  - `s05f23`: `score_thr=0.3, min_points=5` → `4.2` (tốt nhất có thể: `3.2`).
- Cấu hình chưa ổn định hoàn toàn: leave-one-out chọn `score_thr=0.3` ở 2/3 lượt, còn cấu hình thắng trên toàn bộ tập A chỉ thấp hơn cấu hình `0.3, 5` đúng `0.1` chi phí. Tôi vẫn chọn `0.5, 0` vì có tổng chi phí thấp nhất khi đánh giá cả ba frame.

## 3. Trước/sau (bước 8)

![So sánh s03f31](../../d14_241/compare/s03f31.jpg)

- `scripts/pp_compare.py` đo chi phí giảm từ `15.9` xuống `10.7` trên tập A, tương đương giảm khoảng `33%` (làm tròn).
- Nhận định hồi cứu ở mục 1 đúng một phần: tăng ngưỡng giúp giảm box thừa (xóa từ `48` xuống `9`), nhưng số box bị sót cần thêm tăng từ `1` lên `8`. Vì vậy chi phí tổng giảm, nhưng không phải mọi thao tác đều giảm.

## 4. Tập B

Kết quả đo với `scripts/pp_prelabel.py --frames d14_241/frames_B.txt --config d14_241/best_config.json --gt d14_241/ref_B.json` (12 frame):

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 52 | 7 | 2 | 23.6 |

- Box thừa tốn nhiều thao tác xóa nhất là Car (`33`), tiếp theo là Cyclist (`17`). Trong các box cần thêm, Bus chiếm nhiều nhất (`5/7`).

## 5. Giới hạn

- Tập tune A chỉ có 3 frame; kết quả leave-one-out cho thấy cấu hình tốt nhất thay đổi theo frame và chênh lệch tổng chi phí giữa hai cấu hình đầu rất nhỏ.
- Model được huấn luyện trên KITTI, không có lớp Truck/Bus và có thể bỏ sót Pedestrian/Cyclist trên dữ liệu VF.
- Chi phí là công thức ước lượng (`0.3·xóa + thêm + 0.5·sửa`), không phải thời gian thao tác thực tế; phép đo cũng chỉ tính box trong phạm vi 50 m.
