# Báo cáo cá nhân — Vũ Minh Châu (P2)

## 1. Thông tin thành viên

- Họ tên: Vũ Minh Châu
- MSSV: 2A202603102
- Email: 26ai.chauvm@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P2 — Người chạy lệnh; phụ trách chạy `labkit` và `fusion_checks_l2.py`, giữ đúng tên tệp, soi cờ và đánh giá `sequence_02`.

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và căn cứ:** P2 không đề xuất ngưỡng; P1 phụ trách chốt ngưỡng. P2 dùng `ket-qua/thresholds.yaml` của nhóm để chạy kiểm tra.
- **Cờ đã xem trên CVAT:** Không có cờ nào trong `sequence_02` để mở kiểm tra. Sau khi chạy đủ sáu luật đang bật, `flags_02.csv` chỉ có dòng tiêu đề (0 cờ). Vì vậy P2 chưa đánh dấu `checked/correct` cho sequence này.
- **Cập nhật đánh giá sau khi đối chiếu `qc6.csv`:** Bản ghi QC hiện tại kết luận Release cho cả cam01, cam03 và cam05, với `sync_signature=khong`. Căn cứ được ghi là 0 cờ từ sáu luật, 10/10 track đạt chuẩn, calibration giữ ổn định f0–19; residual trung vị lần lượt 1,9 / 2,2 / 2,3 px và chênh lệch xe chạy–xe đỗ 0,6 / 1,5 / 0,4 px. Như vậy, đánh giá Hold ban đầu vì thiếu xác minh đã được thay bằng kết luận Release theo QC nhóm.
- **Dấu hiệu phân biệt calibration và đồng bộ:** So sánh residual của xe đỗ với xe chạy trên cùng camera. Cả hai nhóm lệch tương tự gợi ý calibration; xe đỗ khớp nhưng xe chạy lệch nhiều hơn, nhất là khi tốc độ tăng, gợi ý đồng bộ thời gian.

## 3. Bằng chứng

- Chạy `fusion_checks_l2.py` trên `data/sequence_02` với ngưỡng nhóm; kết quả 0 cờ, ghi tại `ket-qua/flags_02.csv`.
- Ba dòng đánh giá `sequence_02` theo camera trong `ket-qua/qc6.csv`: Release / `khong`, 0 cờ xác nhận và 0 cờ sai; điều kiện ghi bằng chứng residual, calibration và số track đạt chuẩn.
- Các số đo tốc độ và residual theo track nằm trong `ket-qua/track_health_02.csv`.
- Phần T1 được điền trong `TEAM.md` từ số liệu frame 0; ghi chú yêu cầu xác nhận trực quan trên CVAT.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng là lệch đồng bộ thời gian vì sai lệch xuất hiện rõ ở xe chạy nhưng không có ở xe đỗ. Nguyên nhân gốc có thể ghi `SNS` (cảm biến) hoặc `PRC` (quy trình đồng bộ), tùy bằng chứng truy nguyên.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để đánh giá hold-out bằng cùng bộ ngưỡng đã chọn trên sequence 01–04, tránh điều chỉnh ngưỡng sau khi biết kết quả sequence 05 và giữ phép kiểm tra độc lập.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Có thể bị đổi nhầm `track_id` giữa hai xe hoặc cuboid/vị trí của cùng một xe bị đặt sai. Mở CVAT tại các frame trước và sau bước nhảy, đối chiếu xe trong ảnh với cuboid và điểm LiDAR: nếu track nhảy sang xe khác thì nghi đổi ID; nếu vẫn cùng xe nhưng cuboid lệch khỏi điểm thì nghi lỗi nhãn.
