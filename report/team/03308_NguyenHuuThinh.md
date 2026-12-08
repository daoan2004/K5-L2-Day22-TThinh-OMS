# Báo cáo cá nhân Day 22 OMS — Nguyễn Hữu Thịnh (03308)

## Phần việc phụ trách

- **OMS (10 ảnh sửa prelabel):** Rà soát và sửa các lỗi trong `work_noisy.xml` cho `d22_wb11.jpg`–`d22_wb20.jpg`.
- **Pose 17 (4 ảnh):** Gán skeleton 17 điểm trên `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg` và `d22_wb20.jpg`.
- **Kiểm chéo:** Rà soát bằng mắt 10 ảnh OMS `d22_wb01.jpg`–`d22_wb10.jpg` do thành viên 03279 phụ trách.

## Đóng góp và kiểm chéo

- Xử lý toàn bộ lỗi từ `work_noisy.xml`: sửa lỗi `E_SEAT_LAYOUT` (`S1→S3`) tại `d22_wb11.jpg`, xóa box trùng `R_DUP_SEAT` tại `d22_wb14.jpg`, bổ sung thuộc tính `belt=not_fastened` bị thiếu tại `d22_wb12.jpg` và `d22_wb19.jpg`, chuyển 3 vật thể bị gán nhầm lớp `person` (`belt=fastened`) về đúng lớp `item` (thùng carton `wb12`, túi đồ `wb16`, ba lô đỏ `wb19`).
- Khi kiểm chéo bộ `wb01`–`wb10`, cùng Reviewer kiểm tra lại vùng tối trên `d22_wb10.jpg` để bổ sung box `item` cho ba lô tối màu ở `S5` và rà soát lại pose trẻ quay ngược chiều trên `d22_wb13.jpg`.

## Bằng chứng

- Bản gán và bản sửa cuối: [exports/before/oms.xml](../../exports/before/oms.xml), [exports/after/oms.xml](../../exports/after/oms.xml), [exports/after/pose.xml](../../exports/after/pose.xml).
- Nhật ký QC & báo cáo nhóm: [qc/review_log.csv](../../qc/review_log.csv) (các mục `d22_wb11.jpg` mã `faf3e914a3845084-b1`, `d22_wb12.jpg` mã `801fe140ddf0bf3d-b2`, `d22_wb13.jpg`, `d22_wb14.jpg` mã `1bb3518b4f0903b3-b1|b2`, `d22_wb15.jpg`, `d22_wb16.jpg`, `d22_wb19.jpg` mã `f8fdc113c81e915b-b2`) và [report/team/group_report.md](group_report.md).
