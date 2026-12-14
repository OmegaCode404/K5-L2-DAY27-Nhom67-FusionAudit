# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | cam03 f8-19 (1,10 deg, 19,0 px), calib_log xoay 0,90 deg từ f8 (SNS) |
| moving_only | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | cam05 f0-9 (chênh xe chạy - xe đỗ trung vị 9,7 px; 12,5 vs 1,9 px) (SNS/PRC) |
| size_plausible | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 5 f0-19 (l=9,50 m dài hơn xe thật) (LBL) |
| size_drift | sequence_01 | 1 | 1 | 1 | 0 | 1/1 | track 3 f10-19 (l từ 4,35 lên 5,44 m, +25%) (LBL) |
| implied_speed | sequence_03 | 2 | 2 | 2 | 0 | 2/2 | track 4 và 6 f11-12 (nhảy 84 m/s, tráo ID 4 và 6) (LBL) |
| no_support | sequence_04 | 1 | 1 | 1 | 0 | 1/1 | track 90 f4-11 (0 điểm LiDAR, box ma) (LBL/MDL) |
| yaw_flip | sequence_03 | 1 | 1 | 1 | 0 | 1/1 | track 2 f6-9 (lật đầu 180 deg ở f6 và quay lại ở f10) (LBL) |
| Tổng (seq01-04) | seq01-04 | 8 | 8 | 8 | 0 | 8/8 | P4 soi thêm ở seq04 phát hiện lỗi trùng track 8 và 10 (6 luật không bắt) |

`sequence_02` là sequence sạch: cả 6 luật đều không báo cờ. Residual trung vị lần lượt là 1,9 px ở cam01, 2,2 px ở cam03 và 2,3 px ở cam05; chênh lệch xe chạy trừ xe đỗ lớn nhất theo frame là 4,5 px, vẫn dưới `moving_px = 6,0`. Nhóm tăng `size_cv` từ 0,02 lên 0,05 để tránh báo nhầm `size_drift` cho cặp track 4 và 6 bị đổi ID ở `seq03` (chiều rộng chênh 4,2%). Ngưỡng `v_max_car_ms` được giảm từ 50 xuống 30 m/s; trên `seq01-04`, các ngưỡng này vẫn giữ số cờ sai bằng 0.

Phân biệt đồng bộ và calibration: với calibration, xe đỗ track 5 lệch 18,7 px và xe chạy track 7 (13,05 m/s) lệch 20,5 px trên cam03 frame 8-19 của `sequence_01` (cùng lệch khoảng 19 px, không phụ thuộc tốc độ, nhảy bậc từ frame 8). Với đồng bộ thời gian, xe đỗ track 1 lệch 1,9 px còn xe chạy track 10 (12,88 m/s) lệch 12,5 px trên cam05 frame 0-9 của `sequence_03` (chênh trung vị 9,7 px).

Nhật ký mở ảnh (`ket-qua/audit_log.csv`): đã dùng 14/30 lượt trên `seq01-04` (`seq01`: 4, `seq02`: 0, `seq03`: 6, `seq04`: 4), còn 16 lượt cho `sequence_05`.
