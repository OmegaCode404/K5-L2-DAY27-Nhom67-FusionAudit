# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: Nhóm 67 (lớp 2A, level L2), repo `K5-L2-DAY27-Nhom67-FusionAudit`
- Nhánh thực hiện: A (chỉnh ngưỡng, dùng nguyên 6 luật có sẵn)
- Phân công: xem chi tiết tại [TEAM.md](../../TEAM.md). P1 Trần Quang Vinh (`seq01`), P2 Vũ Minh Châu (`seq02`), P3 Chu Việt Hùng (`seq03`), P4 Bùi Công Đạt (`seq04`), P5 Phạm Công Bằng (`seq05`).

## 2. Tóm tắt ngưỡng và kết quả kiểm định

Bảng ngưỡng nhóm đã chốt và khóa tại tag `lock-d27` (chi tiết lý do xem trong `ket-qua/thresholds.yaml`):

| Ngưỡng | Giá trị | Căn cứ chính (từ `track_health_01..04.csv`) |
| --- | --- | --- |
| `calib_deg` | 0.5 | Tiêu chí lô, giữ nguyên |
| `calib_min_frames` | 3 | Ngoài seq01 cam03 f8-19, 228/228 camera x frame có trung vị <= 0,38 deg |
| `size_cv` | 0.05 | 38/41 track bằng 0; seq01 track 3 bằng 0,111; mức 0,02 gây 2 cờ sai ở seq03 |
| `yaw_jump_deg` | 90 | 40/41 track bằng 0 deg, chỉ seq03 track 2 nhảy 180 deg |
| `moving_px` | 6.0 | Nền chênh xe chạy - xe đỗ tối đa 4,5 px; seq03 cam05 f0-9 là 6,3-13,8 px |
| `v_max_car_ms` | 30 | Bước nhảy thật tối đa 14,1 m/s; đổi ID seq03 track 4/6 nhảy 84 m/s |
| `no_support_frames` | 3 | 40 track >= 336 điểm/frame; seq04 track 90 có 0 điểm suốt 8 frame |

Trên 4 sequence luyện tập (`seq01-04`), bộ kiểm tra báo 8 cờ: `seq01` có 2 cờ (`calib_step` cam03 f8-19, `size_drift` track 3 f10-19), `seq02` sạch (0 cờ, trung vị tối đa 0,24 deg), `seq03` có 4 cờ (`moving_only` cam05 f0-9, `yaw_flip` track 2 f6-9, `implied_speed` track 4 và 6 f11-12), `seq04` có 2 cờ (`size_plausible` track 5, `no_support` track 90 f4-11).

Bảng đối chiếu từng luật xem tại `ket-qua/check_report.md`. Hai dấu hiệu phân biệt lỗi rõ nhất: calibration trên `seq01` cam03 f8-19 làm xe đỗ lệch 18,7 px và xe chạy lệch 20,5 px; đồng bộ thời gian trên `seq03` cam05 f0-9 giữ xe đỗ ở mức 1,9 px còn xe chạy lệch 12,5 px. Ngoài 8 cờ từ script, P4 kiểm tra trên CVAT phát hiện thêm lỗi 2 box trùng nhau trên cùng một xe (track 8 và 10 ở `seq04`). Tổng lượt mở ảnh đã dùng là 14/30 lượt (`ket-qua/audit_log.csv`).

## 3. Kết quả sequence kiểm tra (sequence 05)

Nhóm đã gắn tag `lock-d27` tại commit `b198003`. Vì chưa có gói dữ liệu `day27_holdout_seq05.zip` (`data/sequence_05`), `sequence_05` được ghi nhận trạng thái Hold (`chua_kiem`), tệp `ket-qua/flags_holdout.csv` để trống phần cờ và nhóm còn giữ lại 16/30 lượt mở ảnh để chạy đúng một lần khi nhận được dữ liệu.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

| Sequence | Đơn vị | Quyết định | Con số | Điều kiện mở lại |
| --- | --- | --- | --- | --- |
| 01 | cam03 từ frame 8 | Rework (`SNS`) | 1,10 deg (19,0 px), đỗ 18,7 / chạy 20,5 px | Hiệu chỉnh extrinsic cam03 f8-19, chạy lại hết `calib_step` |
| 01 | track 3, frame 10-19 | Rework (`LBL`) | l 4,35 lên 5,44 m (+25%), LiDAR vẫn 4,35 m | Sửa l = 4,35 m, hết cờ `size_drift` |
| 01 | phần còn lại (cam01, cam05, cam03 f0-7) | Release | trung vị 2,2-2,4 px | Không |
| 02 | cả 3 camera, 10 track | Release | 0 cờ, trung vị <= 0,24 deg | Không |
| 03 | cam05 f0-9; track 2 f6-9; track 4/6 từ f12; các phần còn lại | Rework (`SNS`/`PRC` + `LBL`) / Release | đồng bộ 12,5 vs 1,9 px; yaw lật 180 deg; nhảy 84 m/s | Khớp timestamp cam05 f0-9; sửa yaw track 2; trả lại ID 4 và 6 |
| 04 | track 5, frame 0-19 | Rework (`LBL`) | l = 9,50 m (ngoài 3-6 m) | Sửa chiều dài l, hết cờ `size_plausible` |
| 04 | track 90, frame 4-11 | Rework (`LBL`/`MDL`) | 0 điểm LiDAR suốt 8 frame | Xóa box ma |
| 04 | track 8 và 10 | Rework (`LBL`) | 2 box trên 1 xe, tâm cách 1,74 m ở f0 | Giữ 1 ID, xóa box trùng |
| 05 | cả 3 camera (hold-out) | Hold (`chua_kiem`) | Chưa có `day27_holdout_seq05.zip`; còn 16/30 lượt | Chạy `fusion_checks_l2.py` 1 lần trên `sequence_05` với ngưỡng khóa và xác minh cờ |

## 5. Tổng hợp đóng góp và kiểm tra lại số liệu

- Đóng góp cụ thể và 3 câu Exit ticket của từng thành viên nằm trong các tệp `report/team/<MSSV>_<HoTen>.md`.
- Nhóm không làm phần cộng điểm Xưởng tính năng CVAT.
- Mọi ngưỡng và số liệu tổng hợp từ script đều được đối chiếu lại bằng cách chạy lại `fusion_checks_l2.py` và `labkit --health` trên 4 sequence.
