# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 (100%) | cam03 f8–19 (1,10°, 19,0 px), `calib_log` xoay 0,90° từ f8 (`SNS`) |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 (100%) | cam05 f0–9 (chênh xe chạy − xe đỗ 9,7 px trung vị; 12,5 vs 1,9 px) (`SNS`/`PRC`) |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 (100%) | track 5 f0–19 (`l=9,50 m` dài hơn thân xe thật) (`LBL`) |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 (100%) | track 3 f10–19 (`l` 4,35 → 5,44 m, +25%) (`LBL`) |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 (100%) | track 4 & 6 f11→12 (nhảy 84 m/s, tráo ID `4↔6`) (`LBL`) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 (100%) | track 90 f4–11 (0 điểm LiDAR, box ma) (`LBL`/`MDL`) |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 (100%) | track 2 f6–9 (lật đầu 180° ở f6 và quay lại f10) (`LBL`) |
| **Tổng (seq01–04)** | **seq01–04** | **8** | **8** | **8** | **0** | **8/8 (100%)** | Ngoài 8 cờ, P4 soi CVAT phát hiện thêm 1 lỗi trùng track `8 & 10` ở `sequence_04` |

**Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó:**
- `sequence_02` là sequence sạch (0 cờ trên cả 6 luật; residual trung vị 1,9 / 2,2 / 2,3 px; chênh xe chạy − xe đỗ tối đa theo frame 4,5 px < `moving_px` 6,0).
- Điều chỉnh ngưỡng tránh cờ sai họ: nâng `size_cv` từ `0,02` lên `0,05` để không sinh 2 cờ `size_drift` sai họ trên `sequence_03` track 4/6 (vốn là đổi ID `implied_speed`, chênh rộng 4,2%); hạ `v_max_car_ms` từ `50` xuống `30 m/s` (≈ 2× tốc độ thật lớn nhất 14,1 m/s) vẫn giữ nguyên 0 cờ giả trên `sequence_02` và `seq01–04` nhưng nhạy hơn với ID swap ở khoảng cách ≥ 3 m.

**Phân biệt đồng bộ và calibration:**
- **Calibration (`SNS`):** trên `sequence_01` cam03 f8–19, xe đỗ (track 5) lệch trung vị **18,7 px** (28,3 px ở f8), xe chạy (track 7, 13,05 m/s) lệch **20,5 px** (23,6 px ở f8) — chênh chỉ `1,8 px < 6,0 px`, không phụ thuộc vận tốc và `calib_log` đổi góc 0,90° từ f8.
- **Đồng bộ thời gian (`SNS`/`PRC`):** trên `sequence_03` cam05 f0–9, xe đỗ (track 1, 0,54 m/s) lệch trung vị **1,9 px**, trong khi xe chạy (track 10, 12,88 m/s) lệch **12,5 px** (chênh 9,7 px trung vị theo frame) — xe đỗ khớp, xe chạy trượt theo vận tốc.

**Quỹ lượt mở ảnh (`ket-qua/audit_log.csv`):** Đã dùng **14 / 30** lượt cho `seq01–04` (`seq01`: 4, `seq02`: 0, `seq03`: 6, `seq04`: 4; tối đa 2 lượt/track), còn dự phòng **16 lượt** cho hold-out `sequence_05`.
