# Báo cáo cá nhân — Trần Quang Vinh - 2A202603054

## 1. Thông tin thành viên

- Họ tên: Trần Quang Vinh
- MSSV: 2A202603054
- Email: (không điền)
- Bí danh & vai trò trong nhóm: P1 · Trưởng guideline (chốt 3 ngưỡng `calib_min_frames`, `size_cv`, `yaw_jump_deg` trong `thresholds.yaml`), phụ trách kiểm định `sequence_01` (T1–T3) và phần seq01 trong `qc6.csv`, `decision.md`

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ (đọc phân bố trên cả 41 track của `track_health_01..04.csv`):
  - `size_cv: 0.05`: 38/41 track có size_cv = 0. seq01 track 3 = 0,111 (l 4,35 → 5,44 m, +25% từ f10) là đuôi thật. seq03 track 4/6 = 0,021 là hệ quả của đổi ID ở f12 (w chênh 4,2%). Luật `size_drift` cờ khi lệch > 2 × 0,05 = 10%, nằm giữa 4,2% và 25%.
  - `calib_min_frames: 3`: ngoài bậc thang seq01 cam03 f8–19 (12 frame liền, 1,10°), 228/228 camera×frame còn lại có trung vị ≤ 0,38° (6,6 px), không có gai lẻ nào vượt 0,5°. Thử 1–5 đều ra cùng cờ; chọn 3 (0,3 s) đúng tiêu chí lô, vẫn bắt được bậc bắt đầu muộn tới f17.
  - `yaw_jump_deg: 90`: 40/41 track có max_yaw_jump_deg = 0°, chỉ seq03 track 2 = 180° (lật ở f6 và f10). 90° nằm giữa khoảng trống 0–180°.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): sequence_01 / frame 8 / track 5 (xe đỗ) và track 7 (xe chạy 13 m/s) / cam03, cờ `calib_step` f8–19 **đúng**. Script đo xe đỗ lệch 28,3 px và xe chạy lệch 23,6 px ở cùng frame, cùng hướng. Frame 7 cùng xe chỉ lệch 2,9 px. Như vậy lệch bắt đầu đúng từ f8 và không phụ thuộc tốc độ, nên đây là calibration của cam03 (`SNS`), không phải nhãn hay đồng bộ. `calib_log.json` cũng cho thấy extrinsic cam03 xoay 0,90° từ f8.
- Một lần đổi ý khi thấy số liệu mới: lúc đầu định đặt `size_cv = 0,02` vì gần như mọi track bằng 0. Chạy thử thì seq03 track 4 và 6 (size_cv 0,021) bị gắn 2 cờ `size_drift`, trong khi bảng tọa độ cho thấy đó là đổi ID ở f12 (nhảy 8,4 m, 84 m/s), lỗi mà `implied_speed` đã bắt. Vì vậy tôi nâng lên 0,05 để mỗi lỗi chỉ bị đúng một luật bắt, không sinh cờ sai họ.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so xe đỗ với xe chạy trên cùng camera, cùng đoạn frame. seq01 cam03 f8–19: xe đỗ 18,7 px, xe chạy 20,5 px. Hai nhóm lệch như nhau, bậc thang ở f8 rồi giữ, xe 6,8 m/s và 13,4 m/s cũng lệch như nhau → calibration. Ngược lại, seq03 cam05 f0–9: xe đỗ 1,9 px, xe chạy 12,5 px → đồng bộ.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`:
  - `thresholds.yaml`: 3 dòng `calib_min_frames`, `size_cv`, `yaw_jump_deg` (đánh dấu `(P1)` trong lý do).
  - `track_health_01..04.csv`: chạy `python -m labkit --health sequence_0N` cho cả 4 sequence.
  - `qc6.csv`: 3 dòng `sequence_01` (cam01 và cam05 Rework `LBL` chỉ cho track 3 f10–19; cam03 Rework `SNS` từ frame 8).
  - `decision.md`: 4 dòng `sequence_01` (cam03 f8–19 Rework `SNS`; cam03 f0–7 Release; track 3 f10–19 Rework `LBL`; cam01/cam05 các track còn lại Release).
  - Bằng chứng số cho seq01: LiDAR của track 3 dài đúng 4,35 m ở cả 20 frame trong khi nhãn là 5,44 m từ f10; hình chiếu cam01 rộng 201 px so với box 2D ≈ 180 px. Mọi track seq01 có ≥ 345 điểm LiDAR, tốc độ ngầm ≤ 14,1 m/s, nên không có box ma hay đổi ID.
- Dùng AI trên số liệu và mã (không đưa ảnh vào). Mọi con số được kiểm lại bằng cách chạy lại `fusion_checks_l2.py` với `ket-qua/thresholds.yaml` và so với `flags_01..04.csv`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian giữa ảnh camera và LiDAR/nhãn. Xe đỗ không di chuyển nên vẫn khớp, còn xe chạy đã đi thêm v·Δt trong khoảng trễ nên hộp trượt theo hướng chạy, xe càng nhanh lệch càng nhiều. Mã `SNS` (cảm biến/trigger), hoặc `PRC` nếu do khâu xử lý gán timestamp. Đây không phải calibration, vì calibration làm xe đỗ lệch như xe chạy.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để seq05 là phép thử độc lập. Nếu xem kết quả seq05 rồi mới chỉnh ngưỡng cho vừa, độ chính xác đo được sẽ bị "khớp riêng" tập kiểm tra và không còn nói lên bộ kiểm hoạt động thế nào trên lô dữ liệu mới. Tag `lock-d27` chứng minh ngưỡng chỉ được chọn từ seq01–04, và coach chấm hold-out tại commit đó.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (a) Đổi ID: hai xe bị tráo `track_id` giữa hai frame, như seq03 track 4/6 nhảy 8,4 m ở f11→12 (`LBL`). (b) Nối track qua khoảng mất dữ liệu, hoặc một box đặt sai chỗ ở một frame (`PRC` nếu do thiếu frame/timestamp, `LBL` nếu do người vẽ). Lượt mở ảnh: mở frame ngay sau bước nhảy trên camera thấy xe. Nếu cuboid mang ID đó nằm trên một chiếc xe khác, còn xe cũ vẫn đứng ở chỗ cũ với ID khác, thì là đổi ID. Nếu cuboid nằm lệch khỏi mọi xe thì là box đặt sai hoặc nối track lỗi.
