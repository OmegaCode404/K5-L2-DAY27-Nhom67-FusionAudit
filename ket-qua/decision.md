# Quyết định bàn giao · Day 27

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | cam03, frame 8–19 | Rework (`SNS`) | `calib_step` 1,10° (trung vị 19,0 px) liền 12 frame; xe đỗ 18,7 px và xe chạy 20,5 px (chênh 1,8 px < `moving_px` 6, xe 6,8 m/s và 13,4 m/s lệch như nhau) nên là calibration, không phải đồng bộ; f0–7 chỉ 2,2 px; `calib_log` cam03 xoay 0,90° từ f8 | Hiệu chỉnh lại extrinsic cam03 cho f8–19, chạy lại `fusion_checks_l2.py`: không còn cờ `calib_step`, trung vị cam03 f8–19 ≤ 9 px (0,5°) |
| sequence_01 | cam03, frame 0–7 | Release | Trung vị 2,2 px (0,13°), xe đỗ 1,4 / xe chạy 2,9 px | — |
| sequence_01 | track 3 (xe đỗ), frame 10–19 | Rework (`LBL`) | `size_drift` +25% (l 4,35 → 5,44 m, w/h không đổi); chiều dài điểm LiDAR trong box vẫn 4,35 m ở cả 20 frame; hình chiếu cam01 rộng 201 px so với detection 2D 179 px (f0–9 khớp: ≈ 180 px cả hai) | Sửa l = 4,35 m cho f10–19; chạy lại: `size_drift` track 3 không còn cờ, `size_cv` = 0 |
| sequence_01 | cam01 và cam05, các track còn lại, frame 0–19 | Release | Trung vị 2,3 px (cam01) và 2,4 px (cam05); xe đỗ − xe chạy chênh ≤ 0,4 px; mọi track ≥ 345 điểm LiDAR; tốc độ ngầm lớn nhất 14,1 m/s; không có yaw lật | — |
| sequence_04 | track 5, frame 0–19 | Rework (`LBL`) | `size_plausible`: `l=9,50 m` (`w=1,77`, `h=1,50`), mở CVAT frame 0 thấy box dài hơn vật thật (`median_residual_px=8,5`, 357–386 điểm LiDAR) | Sửa chiều dài cuboid track 5 f0–19 khớp thân xe thật trong `[3,0; 6,0] m`; chạy lại `fusion_checks_l2.py` không còn cờ `size_plausible` |
| sequence_04 | track 90 (CVAT #11), frame 4–11 | Rework (`LBL` / `MDL`) | `no_support`: 0 điểm LiDAR trên cả 8 frame (`4,5×1,8×1,5 m`), mở CVAT frame 4 thấy vẽ box ở khoảng trống không có vật | Xóa box ma track 90 ở f4–11; chạy lại `fusion_checks_l2.py` không còn cờ `no_support` |
| sequence_04 | track 8 và track 10, frame 0–19 | Rework (`LBL`) | Mở CVAT frame 0 thấy 2 box đè lên cùng 1 xe và không khít (tâm f0 cách 1,74 m, f4 cách 0,96 m; 6 luật mặc định không bắt) | Giữ 1 track ID khớp cụm điểm LiDAR, xóa/tách box trùng và căn chỉnh cuboid khít thân xe |
| sequence_04 | cam01, cam03, cam05 (các track còn lại), frame 0–19 | Release | Trung vị 2,45 px (`cam01`), 2,24 px (`cam03`), 2,77 px (`cam05`); xe đỗ vs xe chạy chênh ≤ 1,13 px (< `moving_px` 6,0); không có `calib_step` hay `moving_only` | — |
| sequence_02 | cam01, cam03, cam05, toàn bộ track 1–10, frame 0–19 | Release | 0 cờ từ 6 luật; trung vị 1,9 px (cam01), 2,2 px (cam03), 2,3 px (cam05), max theo frame ≤ 0,24° (< 0,5°); xe đỗ − xe chạy chênh ≤ 1,5 px (max theo frame 4,5 px < 6 px); `calib_log` không đổi; cả 10 track `size_cv` = 0, `max_yaw_jump_deg` = 0°, 336–618 điểm LiDAR, tốc độ max 13,6 m/s | — |

| sequence_03 | cam05, frame 0–9 | Rework (`SNS` / `PRC`) | `moving_only`: chênh xe chạy − xe đỗ trung vị 9,7 px (6,3–13,8 px) liền 10 frame; xe đỗ track 1 chỉ 1,9 px còn xe chạy track 10 (12,88 m/s) lệch 12,5 px → lệch đồng bộ thời gian | Khớp lại timestamp/trigger cam05 cho f0–9, chạy lại `fusion_checks_l2.py`: không còn cờ `moving_only`, chênh xe chạy − xe đỗ ≤ 6,0 px |
| sequence_03 | track 2, frame 6–9 | Rework (`LBL`) | `yaw_flip`: nhảy góc 180° tại f6 và quay lại f10 (`max_yaw_jump_deg = 180°`), mở cam01 xác nhận mũi cuboid ngược đầu xe | Xoay lại yaw 180° cho track 2 f6–9; chạy lại không còn cờ `yaw_flip` |
| sequence_03 | track 4 và track 6, frame 11–12 | Rework (`LBL`) | `implied_speed`: 84 m/s (nhảy 8,4 m giữa f11→f12), `size_cv=0,021` (tráo chiều rộng 1,935 ↔ 1,854 m), mở cam01 xác nhận tráo ID `4↔6` | Đổi lại đúng `track_id` cho cặp track 4 và 6 từ f12 trở đi; chạy lại `implied_speed` ≤ 30 m/s |
| sequence_03 | cam01, cam03 (f0–19) và cam05 (f10–19), các track còn lại | Release | Không có `calib_step` hay `moving_only` ở các đoạn còn lại; 7/10 track còn lại `size_cv = 0`, `max_yaw_jump_deg = 0°` | — |

Mã nguyên nhân: `LBL` (người gán nhãn; box ma chấp nhận cả `MDL`), `MDL` (mô hình tiền gán nhãn / box ma), `SNS` (cảm biến/calib; đồng bộ chấp nhận cả `PRC`), `PRC` (quy trình/xử lý dữ liệu; đồng bộ chấp nhận cả `SNS`).
Hold: ghi rõ cần kiểm gì thêm.
