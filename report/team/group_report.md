# Báo cáo nhóm · Day 27

> ⏳ **Bản nháp của P5.** Có 3 chỗ đánh dấu ⏳ phải cập nhật trước khi chạy `labkit --checkpoint submit`: quỹ lượt mở ảnh (P3 chốt `audit_log.csv`), kết quả `sequence_05` (sau tag `lock-d27`) và quyết định `sequence_03` (P3 điền `qc6.csv`). Xóa dòng ghi chú này khi xong.

## 1. Thông tin nhóm

- Tên nhóm: Nhóm 67 (lớp 2A, level L2), repo `K5-L2-DAY27-Nhom67-FusionAudit`
- Nhánh thực hiện: A (chỉ chỉnh ngưỡng, không sửa luật)
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md). P1 Trần Quang Vinh (guideline, seq01), P2 Vũ Minh Châu (chạy lệnh, seq02), P3 Chu Việt Hùng (nhật ký, seq03), P4 Bùi Công Đạt (QC, seq04), P5 Phạm Công Bằng (điều phối, hold-out seq05, báo cáo)

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27`: xem `ket-qua/thresholds.yaml`

| Ngưỡng | Giá trị | Căn cứ chính (từ `track_health_01..04.csv`) |
| --- | --- | --- |
| `calib_deg` | 0.5 | Tiêu chí lô, không đổi |
| `calib_min_frames` | 3 | Ngoài seq01 cam03 f8–19, 228/228 camera×frame ≤ 0,38° |
| `size_cv` | 0.05 | 38/41 track = 0; seq01 track 3 = 0,111; 0,02 sinh 2 cờ sai họ ở seq03 |
| `yaw_jump_deg` | 90 | 40/41 track = 0°, chỉ seq03 track 2 = 180° |
| `moving_px` | 6.0 | Nền chênh xe chạy − xe đỗ ≤ 4,5 px; seq03 cam05 f0–9 là 6,3–13,8 px |
| `v_max_car_ms` | 30 | Bước nhảy thật ≤ 14,1 m/s; đổi ID seq03 track 4/6 là 84 m/s |
| `no_support_frames` | 3 | 40 track ≥ 336 điểm/frame; seq04 track 90 có 0 điểm suốt 8 frame |

- Bộ kiểm tra báo **8 cờ** trên seq01–04: seq01 = 2 (`calib_step` cam03 f8–19, `size_drift` track 3 f10–19), seq02 = 0 (sequence sạch, giữ ngưỡng vì trung vị tối đa chỉ 0,24°), seq03 = 4 (`moving_only` cam05 f0–9, `yaw_flip` track 2 f6–9, `implied_speed` track 4 và 6 f11–12), seq04 = 2 (`size_plausible` track 5, `no_support` track 90 f4–11).
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md`. Calibration: seq01 cam03 f8–19 xe đỗ 18,7 px, xe chạy 20,5 px (lệch như nhau, có bậc ở f8). Đồng bộ: seq03 cam05 f0–9 xe đỗ 1,9 px, xe chạy 12,5 px.
- Lỗi luật không bắt: seq04 track 8 và 10 là hai box trên cùng một xe (P4 phát hiện khi mở CVAT). Recall ước lượng là 7/8 lỗi nhóm đã xác định (mẫu số là số lỗi nhóm tự tìm, không phải đáp án).
- Quỹ lượt mở ảnh đã dùng: ⏳ `__ / 30` lượt (chi tiết trong `ket-qua/audit_log.csv`)

## 3. Kết quả sequence kiểm tra (sequence 05)

Tóm tắt cờ phát hiện trong `ket-qua/flags_holdout.csv` sau tag `lock-d27`:

⏳ Chưa chạy. Chạy đúng một lần sau khi coach phát `day27_holdout_seq05.zip`, không chỉnh ngưỡng. Ghi lại: tổng số cờ, mỗi cờ (luật, camera/track, khoảng frame, giá trị), số cờ đã xem/đúng, và chữ ký xe đỗ/xe chạy cho từng camera.

## 4. Quyết định bàn giao và điều kiện

Tổng hợp quyết định theo đơn vị nhỏ nhất (chi tiết trong `ket-qua/qc6.csv` và `ket-qua/decision.md`):

| Sequence | Đơn vị | Quyết định | Con số | Điều kiện mở lại |
| --- | --- | --- | --- | --- |
| 01 | cam03 từ frame 8 | Rework `SNS` | 1,10° (19,0 px), đỗ 18,7 / chạy 20,5 px | Hiệu chỉnh extrinsic cam03 f8–19, chạy lại không còn `calib_step` |
| 01 | track 3, frame 10–19 | Rework `LBL` | l 4,35 → 5,44 m (+25%), LiDAR vẫn 4,35 m | Sửa l = 4,35 m, `size_drift` hết cờ |
| 01 | phần còn lại (cam01, cam05, cam03 f0–7) | Release | trung vị 2,2–2,4 px | — |
| 02 | cả 3 camera, 10 track | Release | 0 cờ, trung vị ≤ 0,24° | — |
| 03 | ⏳ cam05 f0–9, track 2 f6–9, track 4/6 từ f12 | ⏳ chờ P3 | đồng bộ 12,5 vs 1,9 px; yaw lật 180°; nhảy 84 m/s | ⏳ |
| 04 | track 5, frame 0–19 | Rework `LBL` | l = 9,50 m (ngoài 3–6 m) | Sửa l, hết cờ `size_plausible` |
| 04 | track 90, frame 4–11 | Rework `LBL`/`MDL` | 0 điểm LiDAR suốt 8 frame | Xóa box ma |
| 04 | track 8 và 10 | Rework `LBL` | 2 box trên 1 xe, tâm cách 1,74 m ở f0 | Giữ 1 ID, xóa box trùng |
| 05 | ⏳ | ⏳ | ⏳ | ⏳ |

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Nhóm không làm phần cộng điểm Xưởng tính năng CVAT.
- AI chỉ được dùng trên số liệu và mã (không đưa ảnh vào). Mọi con số trong báo cáo được kiểm lại bằng cách chạy lại `fusion_checks_l2.py` và `labkit --health`.
