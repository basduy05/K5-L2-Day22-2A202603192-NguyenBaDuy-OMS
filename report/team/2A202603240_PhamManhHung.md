# Báo cáo cá nhân · Phạm Mạnh Hùng

MSSV: `2A202603240` — đã khớp tên tệp `2A202603240_PhamManhHung.md` và [TEAM.md](../../TEAM.md).

## Phần việc phụ trách

- Gán mới từ JPEG trống 5 ảnh OMS chính `d22_wa06.jpg`–`d22_wa10.jpg` (9 box, `0 ERROR`) và gán độc lập lượt hai 4 ảnh OMS `d22_wa11.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg`, `d22_wa17.jpg` (11 box, `0 ERROR`).
- Chuyển bản độc lập sau khi chốt mốc `before` để Duy kiểm `w11`, `w13`, `w15` và Cường kiểm `w17`.

## Đóng góp và kiểm chéo

- Review OMS `w01`–`w05`, review Pose `w08`, `w09`, `w13`, `w20` và phân xử 3 ảnh Pose gán đôi (`w08`, `w13`, `w20`) giữa Cường và Duy; chốt QC mục 1 (`person`) và mục 4 (`age`, `can_review`).
- Ca thực tế đã xử lý: trên `d22_wa04.jpg` (`7fceb871ac636a18-b2`), xác nhận trẻ ngồi `child_seat` ở `S3` cần bật `can_review=true` để xóa cảnh báo `R_CHILD_REVIEW_FLAG` (đã sửa ở `after`). Trên 3 ảnh Pose gán đôi `w08`, `w13`, `w20`, đối chiếu cho thấy hai lượt Cường và Duy đồng thuận 100% số người và ghế (`S3`, `S5`), chỉ khác nhẹ trạng thái 1–3 điểm bị che khuất (`outside` so với `occluded`), xác nhận giữ bản chính đã kiểm.

## Bằng chứng

- JPEG, seat hoặc UID theo lượt — `d22_wa04.jpg` (`7fceb871ac636a18-b2`, `S3`), `d22_wa08.jpg` (`2e0451039b057f52-b2`, Pose `S3`/`S5`), `d22_wa20.jpg` (`693a2f20979fcd5f-b2`, Pose `S5`).
- Hồ sơ được dẫn — QC mục 1 và 4 trong [qc_form.csv](../../qc/qc_form.csv), các dòng `d22_wa04.jpg`, `d22_wa20.jpg` trong [review_log.csv](../../qc/review_log.csv) và [group_report.md](group_report.md).
