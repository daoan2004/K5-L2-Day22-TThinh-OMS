# Báo cáo cá nhân Day 22 OMS — Nguyễn Minh Triết (03279)

## Phần việc phụ trách

- **OMS (10 ảnh trống):** Vẽ mới box và điền đầy đủ thuộc tính (`seat`, `age`, `belt`, `can_review`, `occluded`) cho `d22_wb01.jpg`–`d22_wb10.jpg`.
- **Pose 17 (4 ảnh):** Gán skeleton 17 điểm trên `d22_wb01.jpg`, `d22_wb03.jpg`, `d22_wb04.jpg` và `d22_wb05.jpg`.
- **Kiểm chéo:** Rà soát bằng mắt 10 ảnh OMS `d22_wb11.jpg`–`d22_wb20.jpg` do thành viên 03308 phụ trách.

## Đóng góp và kiểm chéo

- Hoàn thiện box OMS và thuộc tính cho 10 ảnh đầu (`wb01`–`wb10`), đảm bảo ghế tuân thủ `zoe_rear_v1` (`S3` trái ảnh, `S5` phải ảnh), các ghế trẻ em trống (`wb06`, `wb07`, `wb09`) đều có box `child_seat` và các skeleton 17 điểm đặt đúng quy ước ID chẵn bên phải ảnh, ID lẻ bên trái ảnh, cổ chân ngoài khung đặt `outside=1`.
- Khi kiểm chéo bộ ảnh `wb11`–`wb20`, phối hợp phát hiện và xác nhận bổ sung các ca bỏ sót trẻ sơ sinh/trẻ em trong ghế trẻ tại `d22_wb13.jpg`, `d22_wb17.jpg`; đồng thời xử lý ca khó tại `d22_wb05.jpg` (tay cầm nôi che một phần mũi trẻ — đánh dấu điểm mũi ID 1 là `occluded` và giữ cả hai cổ chân `visible`).

## Bằng chứng

- Bản gán và bản sửa cuối: [exports/before/oms.xml](../../exports/before/oms.xml), [exports/after/oms.xml](../../exports/after/oms.xml), [exports/after/pose.xml](../../exports/after/pose.xml).
- Nhật ký QC & báo cáo nhóm: [qc/review_log.csv](../../qc/review_log.csv) (các mục `d22_wb04.jpg` mã `92258c17549c4aac-b2`, `d22_wb05.jpg` mã `34a27eb5dca8b327-b2`, `d22_wb10.jpg`) và [report/team/group_report.md](group_report.md).
