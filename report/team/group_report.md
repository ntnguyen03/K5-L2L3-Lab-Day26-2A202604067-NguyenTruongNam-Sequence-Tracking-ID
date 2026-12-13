# Báo cáo tổng kết — bài làm cá nhân Day 26

## Hình thức thực hiện

Bài được Nguyễn Trường Nam (2A202604067) thực hiện một mình trên task CVAT 42, job 46. Không có thành viên nhóm, buổi đồng thuận hoặc người kiểm chéo độc lập. Vì vậy các chỉ số bất đồng giữa thành viên và đóng góp nhóm không phát sinh, không thể thống kê.

## Kết quả annotation

- Chuỗi dữ liệu gồm 25 frame, từ frame 0 đến frame 24.
- Phase 1: 191 cuboid trong annotation xuất từ CVAT.
- Phase 2: 61 Track, gồm 31 Car, 18 Cyclist, 6 Truck, 4 Van và 2 Pedestrian.
- Kiểm tra cấu trúc file `d26_final`: đủ 61 `gid`, các giá trị là số nguyên dương duy nhất từ 1 đến 61.
- Sổ ID nằm tại `SO_ID.csv`.

## Các file tổng hợp

Vì chỉ có một người gán toàn bộ chuỗi, `nop_bai/p1/nhom.json` và `nop_bai/p2/nhom.json` lần lượt là bản sao annotation cá nhân toàn chuỗi, không phải kết quả ghép nhiều thành viên.

## Tự đánh giá và giới hạn

Tôi đã tạo cuboid, nối Track và điền `gid`. Tôi chưa có người thứ hai kiểm tra độc lập độ chính xác hình học, các mối nối Track hoặc tính đúng của từng ID khi vật bị che/khuất rồi xuất hiện lại. Số liệu kiểm tra cấu trúc xác nhận file có đủ Track và ID, không thay thế được đánh giá chất lượng nhãn bằng quan sát point cloud và ảnh.

## Hiện vật

- Phase 1: `nop_bai/p1/1.json`, `nop_bai/p1/goc/1.json`, `nop_bai/p1/nhom.json`.
- Phase 2: `nop_bai/p2/1.json`, `nop_bai/p2/goc/1.json`, `nop_bai/p2/nhom.json`.
- Hồ sơ cá nhân: `report/team/2A202604067_NguyenTruongNam.md`.
