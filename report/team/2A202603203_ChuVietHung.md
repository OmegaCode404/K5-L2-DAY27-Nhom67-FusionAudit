# Báo cáo cá nhân - Chu Việt Hùng - 2A202603203

## 1. Thông tin thành viên

- Họ tên: Chu Việt Hùng
- MSSV: 2A202603203
- Email: viethung1982003@gmail.com
- Bí danh & vai trò trong nhóm: P3 - Trưởng nhật ký (quản lý `ket-qua/audit_log.csv` trong quỹ 30 lượt, tổng hợp `ket-qua/check_report.md`, kiểm định `sequence_03` và điền phần `seq03` trong `qc6.csv`, `decision.md`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: đối chiếu số liệu trên `track_health_03.csv` cùng P1 và P5. Trong `seq03`, track 10 chạy 12,88 m/s có `median_residual_px` đạt 6,6 px trong khi các xe đỗ chỉ từ 1,7 đến 4,8 px (khớp với `moving_px = 6,0`). Track 2 có `max_yaw_jump_deg = 180` độ (nằm trên ngưỡng `yaw_jump_deg = 90`). Cặp track 4 và 6 nhảy 84 m/s ở frame 11 sang 12 với `size_cv = 0,021`, phù hợp để đặt `size_cv = 0,05` và `v_max_car_ms = 30`.
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): ở `sequence_03` frame 2 trên `cam05`, kiểm tra track 10 (xe chạy 12,88 m/s) thấy lệch 12,5 px còn track 1 (xe đỗ 0,54 m/s) chỉ lệch 1,9 px, nên cờ `moving_only` là đúng (lỗi đồng bộ thời gian `SNS`/`PRC`). Ngoài ra, cờ `yaw_flip` ở track 2 (f6-9) và cờ `implied_speed` ở cặp track 4, 6 (f11-12) trên `cam01` đều đúng.
- Một lần đổi ý khi thấy số liệu mới: ban đầu thấy `size_cv = 0,021` ở track 4 và 6 của `seq03` nên tưởng bị trôi kích thước nhẹ. Khi xem kỹ lại tọa độ giữa frame 11 và 12 thấy hai xe nhảy vị trí 8,4 m (84 m/s) và đổi chiều rộng `1,935 m` với `1,854 m`, mới xác định đây là lỗi tráo ID (`LBL`) chứ không phải lỗi kích thước.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: so trực tiếp pixel lệch của xe đỗ và xe chạy trên cùng camera. Ở `seq01` cam03 f8-19 cả xe đỗ (18,7 px) lẫn xe chạy (20,5 px) đều lệch gần bằng nhau là calibration; ở `seq03` cam05 f0-9 xe đỗ lệch 1,9 px còn xe chạy lệch 12,5 px là đồng bộ.

## 3. Bằng chứng

- `ket-qua/audit_log.csv`: ghi nhận 14 lượt mở ảnh cho `seq01-04` (tối đa 6 lượt một sequence, tối đa 2 lượt một track), để lại 16 lượt dự phòng cho `sequence_05`.
- `ket-qua/check_report.md`: tổng hợp bảng đúng/sai 8 trên 8 cờ của 7 luật có cảnh báo ở `seq01-04`, giải thích `sequence_02` sạch và số đo phân biệt calib với đồng bộ.
- `ket-qua/qc6.csv` và `ket-qua/decision.md`: điền 3 dòng `sequence_03` theo camera trong `qc6.csv` và tách 4 quyết định theo đơn vị nhỏ nhất trong `decision.md`.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Đó là dấu hiệu lệch đồng bộ thời gian giữa thời điểm chụp ảnh camera và quét LiDAR. Vì xe đỗ không thay đổi tọa độ nên hình chiếu 3D vẫn khớp, còn xe chạy đã di chuyển được một đoạn trong thời gian chênh lệch. Mã nguyên nhân gốc là `SNS` hoặc `PRC`.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Khóa ngưỡng trước để không bị tình trạng chạy thử `sequence_05` thấy sót hoặc dư cờ rồi quay lại chỉnh ngưỡng cho đẹp số liệu. Tag `lock-d27` dùng để cố định bộ ngưỡng chọn từ 4 sequence đầu trước khi đánh giá tập hold-out.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Có hai khả năng: một là hai xe bị tráo `track_id` cho nhau ở hai frame liên tiếp, hai là một box bị vẽ sai vị trí hoặc nối nhầm qua frame bị thiếu dữ liệu. Chỉ cần mở 1 ảnh ngay frame xảy ra bước nhảy: nếu ID đang gắn lên một xe hoàn toàn khác bên cạnh thì là tráo ID, còn nếu box bị trôi ra chỗ trống không có xe nào thì là lỗi vẽ/nối box.
