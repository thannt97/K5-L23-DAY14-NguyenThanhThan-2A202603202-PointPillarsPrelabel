# Báo cáo Day 14 — Nguyễn Thanh Thân — 2A202603202

- Mã học viên dùng với `--student`: `2A202603202`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?):  Ở frame s01f34 tôi phải xóa nhiều box Car, và các box này thường có `score` thấp. Tăng `score_thr` sẽ lọc bớt các box thừa đó.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 64 | 3 | 5 | 24.7 |
| `best_config.json` | 18 | 7 | 4 | 14.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.4 (`min_points` giữ 0).
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s01f34: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 5.4 (tốt nhất có thể 5.1)
  s02f34: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.7 (tốt nhất có thể 6.0)
  s04f15: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 3.0 (tốt nhất có thể 2.6)
  ```

- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Chỉ ổn định một phần. Leave-one-out chọn `score_thr = 0.4` ở 2 lượt (giữ lại s01f34 và s04f15). Lượt giữ lại s02f34 thì chọn `0.5`. Vậy cấu hình chọn được có đổi theo frame dùng để chọn, nhưng luôn nằm trong vùng 0.4–0.5, còn `min_points` (0/5/10) gần như không đổi kết quả. Khoảng cách tới oracle khá nhỏ: s01f34 lệch +0.3 (5.4 so với 5.1), s02f34 lệch +0.7 (6.7 so với 6.0), s04f15 lệch +0.4 (3.0 so với 2.6). Tổng chi phí leave-one-out là 15.1, vẫn thấp hơn nhiều so với cấu hình gốc (24.7). Như vậy tăng `score_thr` lên vùng 0.4–0.5 là cải thiện thật, không phải do overfit 3 frame.

  Tôi vẫn chọn `0.4` dù `0.5` cho cùng tổng chi phí 14.4 trên tập A. Lý do là `0.4` bỏ sót ít hơn: chỉ phải thêm 7 hộp, so với 9 hộp ở `0.5`. Đổi lại `0.4` phải xóa nhiều hơn (18 so với 13). Thêm một hộp tốn 1.0, còn xóa chỉ tốn 0.3. Vật bị sót cũng dễ bị người gán nhãn bỏ qua, còn hộp thừa thì nhìn là thấy. Trên tập B có nhiều frame hơn, chọn ngưỡng thấp hơn một chút sẽ an toàn hơn cho chất lượng nhãn. Tuy vậy, chỉ có 3 frame để tune nên tôi sẽ kiểm tra lại cấu hình này bằng số đo trên tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603202/compare/s01f34.jpg)

- `scripts/pp_compare.py` báo **giảm 42%** công sửa trên tập A (chi phí 24.7 → 14.4; s01f34 10.8 → 5.4, s02f34 9.3 → 6.0, s04f15 4.6 → 3.0).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Đúng.** Tăng `score_thr` 0.1 → 0.4 làm số hộp phải xóa giảm từ 64 xuống 18 (−46 hộp, tiết kiệm 13.8), số hộp phải sửa giảm từ 5 xuống 4 (−0.5). Đổi lại số vật bị sót tăng từ 3 lên 7 (+4 hộp, tốn thêm 4.0). Ảnh s01f34 cho thấy rõ điều này: bên trái (gốc) có 31 hộp đỏ thừa, phần lớn là hộp Car score thấp dọc hai bên đường; bên phải chỉ còn 3 hộp thừa, nhưng 3 vật nhỏ ở góc trên bên phải và 1 vật bên phải (trước đó là hộp xanh lá đúng) chuyển thành xanh dương (bị sót) vì score dưới 0.4. Như vậy kết quả khớp dự đoán, nhưng cái giá là bỏ sót thêm các vật nhỏ, và đây là lý do tôi không tăng lên 0.5.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603202/frames_B.txt --config d14_2A202603202/best_config.json --gt d14_2A202603202/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 44 | 32 | 7 | 48.7 |

(12 frame, trong 50 m: GT 225 hộp, dự đoán 237, khớp 193.)

- Loại box tốn công sửa nhất ở tập B: **vật bị sót (thêm)**. 32 hộp phải thêm chiếm 32.0/48.7 chi phí (~66%), trong đó Car 9, Pedestrian 7, Bus 6, Cyclist 6, Truck 4. Riêng 10 hộp Bus/Truck là lỗi hệ thống vì model KITTI không có hai lớp này. Hộp thừa (44 xóa, chủ yếu Car 26 và Cyclist 16) nhiều về số lượng nhưng chỉ tốn 13.2. Frame tốn nhất là s05f26 (6.5), s05f44 (5.8) và s04f03 (5.6).

## 5. Giới hạn

- **Chỉ tune trên 3 frame tập A.** Leave-one-out cho thấy cấu hình tốt nhất dao động giữa `score_thr` 0.4 và 0.5. Tập B có tỉ lệ thêm/xóa khác tập A (thêm 32 so với 7), nên `0.4` chưa chắc là tối ưu cho tập B.
- **Model học trên KITTI** (LiDAR 64 tia, chỉ phía trước, 3 lớp Car/Pedestrian/Cyclist). Nó không thể dự đoán Bus/Truck (10 hộp phải thêm tay ở tập B) và bỏ sót nhiều Pedestrian (7 hộp phải thêm). Một ngưỡng `score_thr` chung cũng không cân bằng được giữa các lớp; ngưỡng theo lớp (`thr_ped`, `thr_cyc`) có thể giúp nhưng chưa được thử.
- **Chi phí là công thức** `0.3·xóa + 1.0·thêm + 0.5·sửa` với ngưỡng ghép BEV IoU ≥ 0.3, chưa phải thời gian sửa thật trên CVAT. Nhãn tham chiếu cũng do chính tôi sửa, nên sai sót hoặc bỏ qua của tôi (ví dụ chấp nhận hộp gần đúng) làm số "sửa" thấp hơn thực tế.
