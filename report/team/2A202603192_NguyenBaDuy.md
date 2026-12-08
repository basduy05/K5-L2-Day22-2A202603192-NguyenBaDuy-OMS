# Báo cáo cá nhân · Nguyễn Bá Duy

MSSV: `2A202603192` — đã khớp tên tệp `2A202603192_NguyenBaDuy.md` và [TEAM.md](../../TEAM.md).

## Phần việc phụ trách

- Điều phối cài gói `class-a-student.zip`, khởi tạo đủ 5 task trên CVAT, nạp prelabel `work_noisy.xml` vào task OMS chính và ghép/xuất 4 file XML `before`/`after`.
- Trực tiếp sửa 5 ảnh OMS có prelabel `w16`–`w20` (11 box, bổ sung box trẻ ở `w17`, `w18`, `w20` với `age=child`, `can_review=true`), gán độc lập OMS `w08` (3 box) và gán độc lập Pose 17 trên 3 ảnh `w08`, `w13`, `w20` (4 skeleton).

## Đóng góp và kiểm chéo

- Review 5 ảnh OMS của Cường (`w11`–`w15`) và phân xử 3 ảnh gán đôi `w11`, `w13`, `w15` cùng bản độc lập của Hùng; chốt QC mục 8 và tổng hợp báo cáo nộp.
- Ca thực tế đã xử lý: trên `d22_wa12.jpg`, phát hiện `item` nằm hoàn toàn bên phải ảnh (`x=552..800`) bị gán nhầm `seat=S3` sau khi đổi lớp từ `person`; đồng thời trên `d22_wa13.jpg` (`a227a59d85cedf62-b3`) và `d22_wa15.jpg` (`74ee075b719f8332-b1`), phát hiện hai box `person` `age=child` thiếu `can_review=true` khi đối chiếu bản độc lập Hùng và `reports/before/issues.csv`. Đã sửa `seat=S5` cho `w12`, bật `can_review=true` cho `w13`/`w15`, xuất lại `exports/after/oms.xml` và kiểm lại đạt `0 ERROR`, hết `R_CHILD_REVIEW_FLAG`.

## Bằng chứng

- JPEG, seat hoặc UID theo lượt — `d22_wa12.jpg` (`item` `S3`→`S5`), `d22_wa13.jpg` (`a227a59d85cedf62-b3`, `S3`), `d22_wa15.jpg` (`74ee075b719f8332-b1`, `S5`), `d22_wa17.jpg` (`1de5b86e08166adf-b3`), `d22_wa18.jpg` (`a9386ad6dd959ee4-b3`), `d22_wa20.jpg` (`693a2f20979fcd5f-b2`).
- Hồ sơ được dẫn — QC mục 8 trong [qc_form.csv](../../qc/qc_form.csv), các dòng `d22_wa12.jpg`, `d22_wa13.jpg`, `d22_wa15.jpg` trong [review_log.csv](../../qc/review_log.csv) và kết quả checker `after` (`0 ERROR`, `7 R_PENDING`) trong [group_report.md](group_report.md).
