# Báo cáo cá nhân · Nguyễn Đức Cường

MSSV: `2A202603040` — đã khớp tên tệp `2A202603040_NguyenDucCuong.md` và [TEAM.md](../../TEAM.md).

## Phần việc phụ trách

- Sửa prelabel 5 ảnh OMS chính `d22_wa11.jpg`–`d22_wa15.jpg` (11 box, xóa box trùng ở `w14`, sửa ghế sai `S1` ở `w11`, bổ sung trẻ ở `w13` và `w15`) và gán mới 4 ảnh Pose chính `d22_wa08.jpg`, `d22_wa09.jpg`, `d22_wa13.jpg`, `d22_wa20.jpg` (5 skeleton 17 điểm).
- Cập nhật các sửa lỗi review từ Duy cho `w12` (`item` `seat=S5`), `w13` và `w15` (`can_review=true`) trong bản `after`.

## Đóng góp và kiểm chéo

- Review OMS `w16`–`w20`, phân xử ca gán đôi OMS `d22_wa17.jpg` (bản chính Duy so với bản độc lập Hùng), review Pose `w01`, `w03`, `w04`, `w05` và chốt QC mục 3 (`seat`), mục 6 (`item`) và mục 7 (`box`/`occluded`).
- Ca thực tế đã xử lý: trên `d22_wa03.jpg` (Pose), xác nhận người đủ scope ngồi bên phải ảnh thuộc ghế `S5` khớp OMS và kiểm lại sau khi sửa từ `S3` sang `S5`. Trên `d22_wa17.jpg` (`1de5b86e08166adf-b3`), đối chiếu hai lượt Duy và Hùng đồng thuận 100% số box, lớp, ghế, tuổi và belt; xác nhận giữ cờ `occluded` trên `child_seat` bị che một phần và giữ `can_review=true` cho trẻ ở `S3`.

## Bằng chứng

- JPEG, seat hoặc UID theo lượt — `d22_wa03.jpg` (Pose `S3`→`S5`), `d22_wa17.jpg` (`1de5b86e08166adf-b3`, `S3`/`S5`), `d22_wa18.jpg` (`a9386ad6dd959ee4-b3`, `S3`).
- Hồ sơ được dẫn — QC mục 3, 6 và 7 trong [qc_form.csv](../../qc/qc_form.csv), các dòng `d22_wa03.jpg`, `d22_wa17.jpg`, `d22_wa18.jpg` trong [review_log.csv](../../qc/review_log.csv) và [group_report.md](group_report.md).
