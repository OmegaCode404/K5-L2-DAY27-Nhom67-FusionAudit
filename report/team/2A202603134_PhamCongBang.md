# Báo cáo cá nhân — Phạm Công Bằng - 2A202603134

## 1. Thông tin thành viên

- Họ tên: Phạm Công Bằng
- MSSV: 2A202603134
- Email: (điền nếu muốn)
- Bí danh & vai trò trong nhóm: P5 · Điều phối và hold-out (giữ giờ, 3 ngưỡng sau, soi `sequence_05`, `group_report.md`, `present.pdf`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: `v_max_car_ms: 30`. Bước nhảy thật giữa 2 frame tối đa 14,1 m/s (xe nhanh nhất trong `track_health_03..04` có trung vị 13,14 m/s), còn vụ đổi ID seq03 track 4/6 ở f11→12 là 84 m/s. Mọi giá trị 15–80 cho cùng 2 cờ; chọn 30 (≈ 2× tốc độ thật) để bắt cả đổi ID giữa hai xe chỉ cách nhau ≥ 3 m. Ngoài ra `moving_px: 6` (nền ≤ 4,5 px, đồng bộ seq03 cam05 là 6,3–13,8 px) và `no_support_frames: 3` (40 track ≥ 336 điểm/frame, track 90 có 0 điểm suốt 8 frame).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): ⏳ điền sau khi soi hold-out `sequence_05` (seq / frame / track / camera, đúng hay sai, con số).
- Một lần đổi ý khi thấy số liệu mới: bản đầu nhóm để `v_max_car_ms = 50` theo gợi ý của đề. Khi quét 10–85 m/s thì thấy 15–80 đều ra đúng 2 cờ seq03, còn 10 m/s gắn cờ cả xe chạy thật (12–14 m/s). Vì vậy hạ xuống 30 m/s: nhạy hơn với đổi ID ở seq05 mà không thêm cờ sai nào trên seq01–04.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: chênh xe chạy − xe đỗ trên cùng camera. seq03 cam05 f0–9: đỗ 1,9 px, chạy 12,5 px → đồng bộ. seq01 cam03 f8–19: đỗ 18,7 px, chạy 20,5 px → calibration.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/`: `thresholds.yaml` (dòng `moving_px`, `v_max_car_ms`, `no_support_frames`); `flags_holdout.csv` (soi cờ hold-out); `present.pdf` (5 slide); `report/team/group_report.md`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lệch đồng bộ thời gian giữa ảnh camera và LiDAR/nhãn. Xe đỗ không di chuyển nên vẫn khớp, còn xe chạy đi thêm v·Δt trong khoảng trễ nên hộp trượt theo hướng chạy, xe càng nhanh lệch càng nhiều. Mã `SNS` (cảm biến/trigger) hoặc `PRC` (gán timestamp khi xử lý). Calibration sẽ làm xe đỗ lệch như xe chạy, nên loại.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để seq05 là phép thử độc lập. Nếu nhìn cờ seq05 rồi mới chỉnh ngưỡng, ngưỡng sẽ khớp riêng tập kiểm tra và kết quả không còn nói lên bộ kiểm hoạt động thế nào trên lô dữ liệu mới. Tag `lock-d27` là bằng chứng ngưỡng chỉ được chọn từ seq01–04, và coach chấm hold-out tại commit đó.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (a) Đổi ID: hai xe bị tráo `track_id` giữa hai frame, như seq03 track 4/6 nhảy 8,4 m ở f11→12 (`LBL`). (b) Nối track qua khoảng mất dữ liệu, hoặc một box đặt sai chỗ ở một frame (`PRC` nếu do thiếu frame/timestamp, `LBL` nếu do người vẽ). Lượt mở ảnh: mở frame ngay sau bước nhảy trên camera thấy xe. Nếu cuboid mang ID đó nằm trên một xe khác, còn xe cũ vẫn đứng ở chỗ cũ với ID khác, thì là đổi ID. Nếu cuboid nằm lệch khỏi mọi xe thì là box đặt sai.
