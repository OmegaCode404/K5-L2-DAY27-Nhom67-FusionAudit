# Báo cáo cá nhân — Chu Việt Hùng - 2A202603203

## 1. Thông tin thành viên

- Họ tên: Chu Việt Hùng
- MSSV: 2A202603203
- Email: 2A202603203@student.vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P3 — Trưởng nhật ký (`ket-qua/audit_log.csv`, giữ quỹ ≤ 30 lượt, tổng hợp `ket-qua/check_report.md`, phụ trách kiểm định `sequence_03` T1–T3 và phần seq03 trong `qc6.csv`, `decision.md`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Phối hợp P1 và P5 đối chiếu phân bố trên `track_health_03.csv`: `track 10` (12,88 m/s) có `median_residual_px = 6,6` cao nhất sequence còn xe đỗ chỉ `1,7–4,8 px` (củng cố `moving_px = 6,0`); `track 2` có `max_yaw_jump_deg = 180°` (củng cố `yaw_jump_deg = 90°`); cặp `track 4 & 6` nhảy `84 m/s` ở f11→12 với `size_cv = 0,021` (củng cố `size_cv = 0,05` và `v_max_car_ms = 30`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_03`, frame 2, `track 10` (xe chạy 12,88 m/s) và `track 1` (xe đỗ 0,54 m/s) trên `cam05` — cờ `moving_only` **đúng** (`SNS`/`PRC`), vì xe đỗ khớp thân xe (`1,9 px`) trong khi xe chạy trượt rõ rệt (`12,5 px`). Ngoài ra xác nhận đúng cờ `yaw_flip` `track 2` f6–9 (lật 180°) và cặp `implied_speed` `track 4 & 6` f11→12 (tráo ID 84 m/s).
- Một lần đổi ý khi thấy số liệu mới: Ban đầu thấy `track 4` và `track 6` cùng có `size_cv = 0,021` nên nghi trôi kích thước nhẹ (`size_drift`); sau khi kiểm tra bước nhảy 8,4 m (`84 m/s`) và mở ảnh f12 cam01 mới thấy thực chất là hai xe bị tráo `track_id` (`LBL`), không phải lỗi kích thước.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Đặt xe đỗ và xe chạy trên cùng camera, cùng đoạn frame: ở `sequence_01` cam03 f8–19 cả hai đều lệch ~19–20 px (`calib`), còn ở `sequence_03` cam05 f0–9 xe đỗ chỉ `1,9 px` trong khi xe chạy `12,5 px` (`sync`).

## 3. Bằng chứng

- Các tệp đã ghi / phụ trách trong `ket-qua/`:
  - `ket-qua/audit_log.csv`: 14 lượt mở ảnh hợp lệ cho `seq01–04` (`≤ 30` tổng, `≤ 10/seq`, `≤ 3/track`, đủ `reason` & `finding`), còn dư 16 lượt cho `sequence_05`.
  - `ket-qua/check_report.md`: bảng precision đạt `8/8 (100%)` trên 7 luật có cờ ở `seq01–04`, ghi nhận `sequence_02` sạch và bảng phân biệt calib vs sync.
  - `ket-qua/qc6.csv` & `ket-qua/decision.md`: bổ sung đầy đủ 3 dòng `sequence_03` (`cam05` f0–9 Rework `SNS`/`PRC`, `track 2` f6–9 Rework `LBL`, `track 4 & 6` f11–12 Rework `LBL`, các đoạn còn lại Release).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nằm ở **đồng bộ thời gian** giữa camera và LiDAR/nhãn. Xe đỗ không di chuyển nên hình chiếu vẫn khớp, còn xe chạy đã dịch chuyển một quãng `v · Δt` trong thời gian trễ nên hộp lệch khỏi thân xe. Mã nguyên nhân: **`SNS`** (cảm biến/trigger) hoặc **`PRC`** (quy trình đồng bộ timestamp).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ `sequence_05` làm tập kiểm tra độc lập (hold-out), ngăn việc chỉnh ngưỡng theo đáp án tập test làm sai lệch đánh giá thực tế. Tag `lock-d27` cố định bộ ngưỡng đã chọn từ `seq01–04` trước khi chạy `seq05`.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (1) **Đổi ID (ID swap)** giữa hai xe gần nhau qua 2 frame liên tiếp (`LBL`, như `seq03` track 4↔6 nhảy 8,4 m), hoặc (2) **Gán sai vị trí / nối nhầm track qua đoạn mất frame** (`LBL`/`PRC`). Mở 1 lượt ảnh tại frame ngay sau bước nhảy: nếu ID đó đang nằm trên một chiếc xe khác trong khi xe cũ mang ID khác thì là ID swap; nếu box trôi ra khoảng trống hoặc không khớp xe nào thì là lỗi đặt vị trí/nối track.
