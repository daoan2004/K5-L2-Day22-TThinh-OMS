# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

- **Lớp và ca:** K5 L2, ca chiều (`class-b`).
- **Bộ ảnh bài làm:** 20 ảnh `d22_wb01.jpg`–`d22_wb20.jpg` (kích thước `960×640`), manifest đối chiếu SHA-256 tại [qc/pack_manifest.jsonl](../../qc/pack_manifest.jsonl). Trong đó 10 ảnh đầu (`wb01`–`wb10`) gán mới, 10 ảnh sau (`wb11`–`wb20`) sửa từ `data/prelabels/work_noisy.xml`, và 8 ảnh yêu cầu Pose 17 (`d22_wb01`, `d22_wb03`, `d22_wb04`, `d22_wb05`, `d22_wb08`, `d22_wb09`, `d22_wb13`, `d22_wb20`).
- **Seat map áp dụng:** [config/seat_maps/zoe_rear.json](../../config/seat_maps/zoe_rear.json) (`zoe_rear_v1` — camera hàng ghế sau Renault Zoe): `S1` và `S2` là `not_present` (không quan sát được); băng ghế sau gồm `S3` (trái ảnh), `S4` (giữa, trống trong bộ ảnh này) và `S5` (phải ảnh) là `observable`.
- **Nguồn và giấy phép:** Ảnh render tổng hợp SVIRO (`capture_kind=synthetic`, không có người/trẻ thật), giấy phép **CC BY-NC-SA 4.0** (SVIRO / DFKI, chi tiết tại [data/licenses/SVIRO.md](../../data/licenses/SVIRO.md) và [docs/DATA_USAGE.md](../../docs/DATA_USAGE.md)). Dữ liệu ảnh bài làm và prelabel chỉ lưu cục bộ, không commit lên fork.

## Before/after và ca khó

- **So sánh `before` → `after` (`oms_lab compare`):**
  - **Trước review (`exports/before`):** 20 ảnh, **37 box**, **10 skeleton**, **3 ERROR** (`E_SEAT_LAYOUT` tại `d22_wb11.jpg`, `E_SCHEMA` thiếu `belt` tại `d22_wb12.jpg` và `d22_wb19.jpg`) và **6 REVIEW** (`R_CHILD_REVIEW_FLAG` tại `d22_wb04.jpg`, `d22_wb08.jpg`; `R_DUP_SEAT` tại `d22_wb14.jpg`; `R_PENDING` tại `d22_wb05.jpg`, `d22_wb18.jpg`, `d22_wb20.jpg`).
  - **Sau review (`exports/after`):** 20 ảnh, **41 box** (**20 `person`** gồm 12 `adult` + 8 `child`, **15 `child_seat`** gồm 7 ghế trống, **6 `item`** với cạnh ngắn nhỏ nhất `151 px`), **10 skeleton**, **0 ERROR** và **8 REVIEW** (toàn bộ là `R_PENDING` do chủ động bật `can_review=true` cho cả 8 trẻ tại `wb04`, `wb05`, `wb08`, `wb13`, `wb15`, `wb17`, `wb18`, `wb20`).
- **Bất đồng từ lượt gán độc lập lần 2 và kiểm chéo:**
  - **Bỏ sót người và trẻ em:** Lượt 1 bỏ sót người lớn tại `d22_wb11.jpg` (S5) và bỏ sót trẻ em trong ghế trẻ/nôi tại `d22_wb13.jpg` (S3), `d22_wb17.jpg` (S3), `d22_wb18.jpg` (S3), `d22_wb20.jpg` (S5), cùng ghế trẻ tại `d22_wb15.jpg` (S5). Tất cả đã được bổ sung và bật `can_review=true` cho trẻ.
  - **Nhầm lẫn lớp `item` và `person`:** Prelabel ở `d22_wb12.jpg` (S5 — thùng carton), `d22_wb16.jpg` (S3 — túi đồ) và `d22_wb19.jpg` (S3 — ba lô đỏ) bị gán nhầm thành `person` với `belt=fastened`; đồng thời `d22_wb10.jpg` (S5 — ba lô tối màu) bị sót ở lượt 1. Đã chuyển về đúng lớp `item` và bổ sung box thiếu.
  - **Nhãn tuổi, dây an toàn và cờ `can_review`:** Tại `d22_wb15.jpg` (S5), trẻ ngồi ghế nâng bị gán nhầm `age=adult` ở lượt 1; tại `d22_wb04.jpg` và `d22_wb08.jpg`, box `child` thiếu `can_review=true`. Kiểm tra vùng vai–hông và dây đai đỏ treo dọc trụ C cho thấy toàn bộ 20 `person` đều không đeo dây (`belt=not_fastened`).
  - **Ca Pose khó và scope:** Tất cả 10/10 skeleton trên 8 ảnh Pose đều đạt `IN_SCOPE` (tối thiểu 11/17 điểm `visible` và có mốc đầu 1–5). Các trường hợp cổ chân ra ngoài khung (`d22_wb01.jpg`, `d22_wb03.jpg` S3 & S5, `d22_wb08.jpg` S5, `d22_wb09.jpg` S5) được gắn `outside=1`; tại `d22_wb05.jpg`, mũi trẻ (ID 1) bị tay cầm nôi che khuất một phần nên đánh dấu `occluded`; tại `d22_wb13.jpg` (nôi trẻ quay ngược chiều), lượt 1 bị đảo trái/phải ảnh (ID `6↔7`, `14↔15`) và đã được chuẩn hóa lại đúng quy ước ID chẵn bên phải ảnh, ID lẻ bên trái ảnh.

## QC và quyết định bàn giao

- **Tài liệu QC:** [qc/qc_form.csv](../../qc/qc_form.csv) (8/8 mục `yes` kèm bằng chứng) và [qc/review_log.csv](../../qc/review_log.csv) (14 dòng ghi nhận toàn bộ lỗi đã sửa và cờ `can_review` đã xác nhận).
- **Quyết định đề xuất:** **Release**.
  - **Căn cứ:** `reports/after` đạt **0 ERROR**; toàn bộ 20 `person`, 15 `child_seat` (kể cả 7 ghế trống) và 6 `item` đều đã được đối chiếu mắt thường trên từng ảnh; 8/8 ca trẻ em đã bật `can_review=true`; 10/10 skeleton Pose đạt `IN_SCOPE` và khớp thuộc tính `seat` với box `person` trong bản OMS cuối.

## Phân công và lệnh chạy lại

- **Phân công nhóm (3 thành viên, đã được Lab Coach ca chiều đồng ý):** xem chi tiết tại [TEAM.md](../../TEAM.md) và các báo cáo cá nhân trong `report/team/<MSSV>_<HoTen>.md`.
- **Lệnh chạy lại kiểm tra (PowerShell tại gốc repo):**

```powershell
.\.venv\Scripts\python.exe -m oms_lab preflight --config config/lab.yaml
.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
.\.venv\Scripts\python.exe -m oms_lab check --input work/before --out reports/before --config config/lab.yaml
.\.venv\Scripts\python.exe -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
.\.venv\Scripts\python.exe -m oms_lab check --input work/after --out reports/after --config config/lab.yaml
.\.venv\Scripts\python.exe -m oms_lab compare --before reports/before --after reports/after --out reports/compare
.\.venv\Scripts\python.exe -m oms_lab strip-metadata
.\.venv\Scripts\python.exe -m oms_lab verify-submission
```
