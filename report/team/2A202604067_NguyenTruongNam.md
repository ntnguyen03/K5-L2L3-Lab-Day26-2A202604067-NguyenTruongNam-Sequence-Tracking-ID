# Báo cáo cá nhân — Nguyễn Trường Nam

## 1. Thông tin

- Họ tên: Nguyễn Trường Nam
- MSSV: 2A202604067
- Hình thức thực hiện: cá nhân
- Task CVAT: task 42, job 46 (`d26v2-nhom-25`)
- Phạm vi dữ liệu: 25 frame, từ frame 0 đến frame 24

## 2. Công việc đã thực hiện

- Hoàn thiện annotation cuboid trong CVAT và xuất bản backup của task.
- Bản Phase 1 xuất ra có 191 cuboid (`shapes`) trên đủ 25 frame.
- Đưa annotation vào `nop_bai/p1/1.json` và lưu bản gốc tại `nop_bai/p1/goc/1.json`.
- Đọc guideline về 5 lớp `Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`, phạm vi gán và thuộc tính cuboid.

## 3. Trạng thái các phase

| Phần | Trạng thái | Ghi chú |
|---|---|---|
| Phase 1 — cuboid | Đã xuất annotation | 191 cuboid, frame 0–24; chưa có file ghép nhóm `nhom.json`. |
| Phase 2 — tracking | Đã gán Track và `gid` | Backup mới có 61 Track (31 Car, 18 Cyclist, 6 Truck, 4 Van, 2 Pedestrian). Cả 61 Track có `gid` số nguyên dương duy nhất từ 1 đến 61. |
| Kiểm chéo | Không áp dụng | Bài được thực hiện cá nhân, không có thành viên kiểm chéo độc lập. |
| Sổ quyết định và sổ ID | Đã lập sổ ID | `SO_ID.csv` ghi 61 `gid`, lớp, số Track CVAT và khoảng frame của mỗi Track. |

## 4. Tự đánh giá

Việc tự thực hiện giúp tôi nắm được quy trình tạo cuboid, nối Track và cấp `gid` trong CVAT. Tôi đã hoàn thiện 61 Track và cấp `gid` riêng, liên tiếp từ 1 đến 61; kiểm tra file xuất xác nhận không thiếu hoặc trùng `gid`. Do làm cá nhân, không có thành viên thứ hai để kiểm tra chéo nên tính đúng của từng nối Track cần được tôi tự rà lại trên CVAT.

## 5. Bằng chứng

- Annotation Phase 1: `nop_bai/p1/1.json`
- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`
- Annotation Phase 2 hiện tại: `nop_bai/p2/1.json`
- Bản gốc Phase 2: `nop_bai/p2/goc/1.json`
- Sổ ID: `SO_ID.csv`
- Quy định, guideline và rubric: `GUIDELINE.md`, `RULES.md`, `RUBRIC.md`
