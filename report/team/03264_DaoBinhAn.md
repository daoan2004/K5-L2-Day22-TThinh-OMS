# Báo cáo cá nhân Day 22 OMS — Đào Bình An (03264)

## Phần việc phụ trách

- **Trưởng nhóm & Kỹ thuật:** Thiết lập môi trường `.venv`, cài gói dữ liệu `class-b-student`, tạo cấu hình và chạy kiểm tra `oms_lab`.
- **Gán độc lập lần 2:** Thực hiện gán độc lập không xem trước bản lượt 1 trên 5 ảnh OMS (`d22_wb08.jpg`, `d22_wb11.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`, `d22_wb17.jpg`) và 3 ảnh Pose (`d22_wb08.jpg`, `d22_wb13.jpg`, `d22_wb20.jpg`).
- **Reviewer / QC & Bàn giao:** Đối chiếu hai lượt gán, điền phiếu QC 4, review log, báo cáo nhóm, loại bỏ metadata và kiểm tra hồ sơ trước khi gắn tag nộp bài.

## Đóng góp và kiểm chéo

- Đối chiếu bản lượt 1 với bản độc lập để phát hiện và chốt bổ sung các ca bỏ sót người/trẻ em (`wb11` `S5`, `wb13` `S3`, `wb17` `S3`, `wb20` `S5`), sửa nhãn tuổi `adult→child` và thêm `child_seat` tại `d22_wb15.jpg` (`S5`), hiệu chỉnh các điểm pose lệch/đảo chiều tại `wb08`, `wb13` (ID `6↔7`, `14↔15`) và `wb20`, đồng thời bật `can_review=true` cho cả 8 trẻ (`0 R_CHILD_REVIEW_FLAG`).
- Chạy `normalize`, `check`, `compare` và `strip-metadata` để đưa `exports/after` về **0 ERROR** (chỉ còn 8 `R_PENDING` hợp lệ của trẻ em), hoàn thiện phiếu QC 4, review log và chốt đề xuất **Release**.

## Bằng chứng

- Manifest và hồ sơ QC: [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl), [qc/qc_form.csv](../../qc/qc_form.csv), [qc/review_log.csv](../../qc/review_log.csv).
- Kết quả đối chiếu và bản cuối: `reports/compare/`, [exports/after/oms.xml](../../exports/after/oms.xml), [exports/after/pose.xml](../../exports/after/pose.xml), [TEAM.md](../../TEAM.md) và [report/team/group_report.md](group_report.md).
