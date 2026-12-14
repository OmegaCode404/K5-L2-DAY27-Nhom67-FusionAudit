# Báo cáo cá nhân — Bùi Công Đạt - 2A202603068

## 1. Thông tin thành viên

- Họ tên: Bùi Công Đạt
- MSSV: 2A202603068
- Email: 26ai.datbc@vinuni.edu.vn
- Bí danh & vai trò trong nhóm: P4 — Trưởng QC (`qc6.csv`, `decision.md`, phụ trách kiểm định `sequence_04`)

## 2. Phần việc phụ trách và đóng góp cụ thể

- Ngưỡng đã đề xuất và con số làm căn cứ: Rà soát số liệu `ket-qua/track_health_04.csv` để kiểm định ngưỡng: `track 5` có `l_mean=9,50 m` (10/11 track còn lại 4,25–4,79 m) nằm ngoài `car_size_range [3,0; 6,0]`; `track 90` có `0` điểm LiDAR trong 8 frame liên tiếp (vượt `no_support_frames=3`); độ lệch trung vị theo camera là `2,45 px` (`cam01`), `2,24 px` (`cam03`), `2,77 px` (`cam05`) và chênh lệch xe chạy − xe đỗ ≤ `1,13 px` (< `moving_px=6,0`).
- Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao): `sequence_04`, frame 0 `track_id=5` (cờ `size_plausible` đúng, lỗi `LBL` vì box dài hơn xe thật); frame 4 `track_id=90` (hiển thị là `track_id=11` trên CVAT, cờ `no_support` đúng, lỗi box ma `LBL`/`MDL` vì vẽ ở chỗ không có vật).
- Một lần đổi ý khi thấy số liệu mới: Trước khi mở CVAT, thấy `track_id=5` trong `sequence_04` có `357–386` điểm LiDAR mỗi frame nên nghi đây là xe dài thật (cờ giả); sau khi mở CVAT frame 0 thấy box bị kéo dài hơn xe thật nên xác nhận cờ đúng (`LBL`), đồng thời phát hiện thêm `track 8` và `track 10` gán trùng lên cùng 1 xe mà 6 luật mặc định không bắt được.
- Dấu hiệu tin nhất để phân biệt calibration và đồng bộ: Lệch calibration làm cả xe đỗ và xe chạy lệch một khoảng pixel gần như nhau (không phụ thuộc vận tốc, thường nhảy bước từ một frame rồi giữ nguyên); lệch đồng bộ khiến xe đỗ vẫn khớp còn xe chạy bị lệch tăng dần theo vận tốc.

## 3. Bằng chứng

- Các dòng đã ghi / phụ trách trong `ket-qua/` (`thresholds.yaml`, `audit_log.csv`, `flags_0N.csv`, `qc6.csv`, `decision.md`, `present.pdf`):
  - Chuẩn hóa toàn bộ bảng quyết định `ket-qua/qc6.csv` (15 dòng camera × sequence) và `ket-qua/decision.md` (quyết định theo đơn vị nhỏ nhất kèm điều kiện mở lại).
  - Thực hiện kiểm định các lượt xem của `sequence_04` (reviewer `P4` trong `ket-qua/audit_log.csv` và xác nhận `checked`/`correct` cho `ket-qua/flags_04.csv`).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Lỗi nhiều khả năng nằm ở **đồng bộ thời gian** giữa ảnh camera và dữ liệu LiDAR/nhãn (xe đỗ đứng yên nên vẫn khớp, xe đang chạy di chuyển trong khoảng lệch thời gian nên hộp bị trượt khỏi thân xe). Mã nguyên nhân gốc: **`SNS`** (cảm biến) hoặc **`PRC`** (quy trình/xử lý dữ liệu).
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Để giữ `sequence_05` làm tập kiểm tra độc lập (hold-out), tránh việc nhìn kết quả trên `sequence_05` rồi chỉnh ngược lại ngưỡng (overfitting / rò rỉ dữ liệu kiểm tra), đảm bảo đánh giá khách quan bộ ngưỡng của nhóm.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân có thể là **(1) Nhầm track ID (ID swap)** khiến cùng một ID nhảy từ xe này sang xe khác ở xa giữa hai frame liên tiếp, hoặc **(2) Tâm cuboid bị gán sai/nhảy vị trí bất thường** (hoặc trôi kích thước mạnh) ở một frame. Với 1 lượt mở ảnh trên CVAT tại 2 frame liên tiếp, quan sát xem `track_id` đó có đang gắn trên cùng một chiếc xe vật lý hay đã nhảy sang một chiếc xe khác ở vị trí khác.
