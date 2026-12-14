# Báo cáo cá nhân - Phạm Công Bằng - 2A202603134

## 1. Thông tin thành viên

- Họ tên: Phạm Công Bằng
- MSSV: 2A202603134
- Email: pcbang6161@gmail.com
- Bí danh & vai trò trong nhóm: P5 - Điều phối và hold-out (giữ mốc giờ, đề xuất 3 ngưỡng `moving_px`, `v_max_car_ms`, `no_support_frames`, tổng hợp `report/team/group_report.md` và phụ trách kiểm định `sequence_05`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: tôi đọc phân bố từ `track_health_03.csv` và `track_health_04.csv` để chọn 3 ngưỡng sau. Với `v_max_car_ms: 30`, xe chạy nhanh nhất ở hai tập này có tốc độ trung vị 13,14 m/s và bước nhảy giữa hai frame liên tiếp trên `seq01-04` tối đa chỉ 14,1 m/s, còn cặp đổi ID ở `seq03` track 4 và 6 (frame 11 sang 12) nhảy tới 84 m/s. Tôi hạ ngưỡng từ 50 xuống 30 m/s (khoảng gấp đôi tốc độ xe chạy thật) để giữ an toàn mà vẫn bắt được trường hợp đổi ID ở cự ly gần khoảng 3 m. Với `moving_px: 6.0`, chênh lệch xe chạy trừ xe đỗ trên các camera bình thường không quá 4,5 px, còn `seq03` cam05 frame 0-9 nằm từ 6,3 đến 13,8 px. Với `no_support_frames: 3`, 40 track thật đều có ít nhất 336 điểm LiDAR mỗi frame, chỉ riêng track 90 của `seq04` mất hoàn toàn điểm suốt 8 frame (f4-11).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): ở `sequence_03`, frame 2 trên `cam05`, tôi đối chiếu track 10 (xe chạy 12,88 m/s) lệch 12,5 px với track 1 (xe đỗ 0,54 m/s) lệch 1,9 px; chênh lệch 9,7 px xác nhận cờ `moving_only` đúng, do lệch đồng bộ thời gian (`SNS` hoặc `PRC`). Ngoài ra ở `sequence_04`, frame 4 track 90 có 0 điểm LiDAR suốt 8 frame là box ma (`no_support` đúng, mã `LBL`/`MDL`). Tập `sequence_05` hiện để Hold (`chua_kiem`) vì chưa có gói `day27_holdout_seq05.zip`.
- Một lần đổi ý khi thấy số liệu mới: lúc đầu nhóm giữ mặc định `v_max_car_ms = 50`. Sau khi thử chạy dải từ 10 đến 85 m/s, tôi thấy mức 10 m/s bắt nhầm cả xe chạy bình thường (12-14 m/s), còn từ 15 đến 80 đều cho cùng 2 cờ đổi ID ở `seq03`, nên tôi chốt mức 30 m/s.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: đặt hai nhóm xe đỗ và xe chạy cạnh nhau trên cùng camera. Nếu hai nhóm lệch xấp xỉ nhau như `seq01` cam03 f8-19 (đỗ 18,7 px, chạy 20,5 px) là lỗi calibration; nếu xe đỗ đứng yên vẫn khớp mà xe chạy trượt đi theo tốc độ như `seq03` cam05 f0-9 (đỗ 1,9 px, chạy 12,5 px) là lệch đồng bộ.

## 3. Bằng chứng

- `ket-qua/thresholds.yaml`: 3 dòng ngưỡng `moving_px`, `v_max_car_ms`, `no_support_frames` kèm lý do từ số liệu `track_health_03..04.csv`.
- `ket-qua/flags_holdout.csv`: tệp hold-out giữ đúng định dạng chờ dữ liệu `sequence_05`.
- `report/team/group_report.md`: tổng hợp đầy đủ ngưỡng khóa ở `lock-d27`, kết quả kiểm định 4 sequence luyện tập, quỹ lượt mở ảnh và quyết định từng phần.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Lỗi nằm ở lệch đồng bộ thời gian giữa camera và cảm biến LiDAR. Xe đứng yên không đổi vị trí trong khoảng thời gian trễ nên hộp vẫn khớp, còn xe đang chạy tiếp tục đi thêm quãng đường tỷ lệ với tốc độ nên khung chiếu bị trượt khỏi thân xe. Mã nguyên nhân dùng `SNS` (sai thời gian kích hoạt/đồng bộ cảm biến) hoặc `PRC` (sai khâu xử lý gán timestamp).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Khóa ngưỡng tại `lock-d27` giúp `sequence_05` giữ đúng vai trò tập kiểm tra độc lập. Nếu chạy `sequence_05` trước rồi chỉnh ngưỡng cho khớp số cờ mong muốn thì kết quả đo sẽ mất khách quan và không phản ánh đúng hiệu quả khi gặp dữ liệu mới.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Nguyên nhân thứ nhất là gán nhầm ID giữa hai xe chạy gần nhau qua hai frame liên tiếp (ID swap). Nguyên nhân thứ hai là người gán đặt sai tọa độ hộp ở một frame hoặc nối nhầm track qua đoạn mất dấu. Để phân biệt, mở một lượt ảnh ở frame ngay sau khi nhảy tốc độ: nếu thấy hai chiếc xe vẫn nằm trong hộp nhưng bị đổi `track_id` cho nhau thì là lỗi tráo ID; nếu chỉ có một xe mà hộp bị văng ra khỏi thân xe hoặc sang khoảng trống thì là đặt sai vị trí hộp.
