# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): Nhóm 67
- Lớp / Level: 2A
- Nhánh thực hiện: A / B / C
- Repo nhóm: `https://github.com/OmegaCode404/K5-L2-DAY27-Nhom67-FusionAudit.git`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên          | MSSV        | Email | Bí danh | Vai trò                                                                |
| --: | --------------- | ----------- | ----- | ------- | ---------------------------------------------------------------------- |
|   1 | Trần Quang Vinh | 2A202603054 |       | P1      | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Vũ Minh Châu    | 2A202603102 |       | P2      | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp)         |
|   3 | Chu Việt Hùng   | 2A202603203 |       | P3      | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt)                      |
|   4 | Bùi Công Đạt    | 2A202603068 |       | P4      | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số)                |
|   5 | Phạm Công Bằng  | 2A202603134 |       | P5      | Điều phối (giữ giờ, 5 slide)                                           |

_(Nếu nhóm 5 người, thêm dòng `5` với bí danh `P5`, vai trò `Điều phối (giữ giờ, 5 slide)`.)_

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: `1` (tốc độ trung vị 0,58 m/s theo `track_health_01.csv`).
- Xe chạy track: `7` (tốc độ trung vị 13,05 m/s theo `track_health_01.csv`).
- Nhân chứng đang bất đồng (nếu có): Chưa thấy bất đồng rõ ở frame 0 theo residual hình chiếu–detection: track 1 lệch 1,0 px trên cam01 và 1,4 px trên cam05; track 7 lệch 0,8 px, 3,0 px và 2,3 px lần lượt trên cam01, cam03, cam05. Cần đối chiếu trực quan trên CVAT để xác nhận ghi nhận T1.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
